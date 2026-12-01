# Week 6 — Linux Platform Drivers: Binding, MMIO, Sysfs and Data Transfer

## Detailed exam lecture notes — theory, implementation, debugging and revision

**Source basis:** `ELFPGA6.pdf` (IIT Madras lecture transcript, Lectures 1–5) and `06-platform-driver.pdf` (19-slide deck, *Platform Drivers – Binding and Basics*). The SmartTimer and FFT examples, terminology, register layout, and workflow below follow those materials. Additional implementation guidance is labelled **Practical note**.

**Central idea:** Device Tree describes an on-SoC peripheral and its resources; a Linux platform driver declares which compatible devices it supports, binds to the device, safely maps its MMIO registers, and exposes a controlled user-space interface.

---

## 1. Learning objectives

After studying this chapter, you should be able to:

1. Explain why platform devices are described using Device Tree (DT) or ACPI rather than discovered like PCI/USB devices.
2. Trace DT `compatible` matching through the OF match table, module alias, uevent, `modprobe`, and `probe()`.
3. Explain the purpose and lifetime of `probe()` and `remove()`.
4. Explain `platform_get_resource()`, `devm_kzalloc()`, `devm_ioremap_resource()`, `platform_set_drvdata()`, and `dev_get_drvdata()`.
5. Explain why MMIO must be accessed with `readl()` and `writel()` rather than ordinary pointer dereferences.
6. Create a small sysfs interface using `DEVICE_ATTR_RW`, `sysfs_create_group()`, `sysfs_remove_group()`, `scnprintf()`, and `kstrtoul()`.
7. Explain how a driver can transfer blocks of data using a FIFO, an MMIO array, or DMA.
8. Understand the FFT demonstration's register map and its real/imaginary sample representation.
9. Distinguish manual module insertion from automatic module loading and identify the initramfs components needed for autoload.
10. Compare platform drivers with PCI/USB, UIO, misc devices, subsystem drivers, Windows WDF, Zephyr/RTOS, and bare-metal approaches.

## 2. What is a platform device?

A **platform device** is typically an on-SoC or board-integrated peripheral whose existence and resources are known from the platform description. Examples include custom FPGA IP blocks, timers, memory controllers and SoC peripherals.

Unlike a PCI or USB device, a platform device generally does not identify itself through a standard enumeration protocol. Linux therefore needs a hardware description supplied by firmware.

### 2.1 Platform bus versus PCI/USB

| Property | Platform device | PCI / USB device |
|---|---|---|
| Typical use | On-SoC / board-integrated IP | Expandable or externally attached devices |
| Discovery | Device Tree or ACPI | Bus enumeration / hardware IDs |
| Matching | `compatible` / OF table (or ACPI IDs) | PCI or USB vendor/product IDs |
| Resource information | Firmware description | Bus configuration and enumeration |
| Example | Custom AXI timer in an FPGA | USB flash drive, PCI network card |

The lecture emphasises that PCI and USB support self-enumeration: when a device is connected, the bus provides identifying information and the OS can select a driver. Platform hardware is often fixed as part of the SoC design, so DT describes its known location and identity.

### 2.2 Other driver approaches

- **UIO (Userspace I/O):** useful when a device can safely be controlled from user space with a small kernel component. It does not automatically provide all the policy, validation and subsystem integration expected from a full kernel driver.
- **misc device:** a simple character-device registration mechanism. It is useful for small custom interfaces, but it is not a replacement for a proper subsystem driver when one exists.
- **Kernel subsystems:** use established frameworks such as GPIO, IIO, PWM, SPI or I²C when the hardware fits one of those device classes. A subsystem provides common semantics to applications and other kernel components.
- **Platform driver:** appropriate for custom memory-mapped SoC/FPGA hardware that needs kernel-managed resources and a dedicated driver.

**Exam point:** choose the Linux abstraction based on the hardware function and required kernel services; do not create a custom platform interface when an existing subsystem already models the device.

---

## 3. Device Tree binding: connecting hardware to a driver

The binding process connects a DT node to a driver that advertises support for the same compatible string.

### 3.1 Device Tree node

The lecture's SmartTimer node is:

```dts
smart-timer@70000000 {
    compatible = "acme,smart-timer-v1";
    reg = <0x70000000 0x1000>;
};
```

- `smart-timer@70000000` is the node name. The unit address after `@` corresponds to the first address in `reg`.
- `compatible` identifies the programming interface / hardware type.
- `reg` describes the MMIO resource: base address `0x70000000`, size `0x1000` bytes (4 KiB), in the lecture's example.

The driver contains a matching table:

```c
static const struct of_device_id st_of[] = {
    { .compatible = "acme,smart-timer-v1" },
    { }
};

MODULE_DEVICE_TABLE(of, st_of);
```

The compatible string must agree between the DT node and driver match table. If they do not match, this driver will not bind through that entry.

### 3.2 What does `of_` mean?

`of` means **Open Firmware**, the Linux Device Tree infrastructure. `struct of_device_id` is the match-table entry type used for DT compatible strings.

Comparable matching mechanisms include:

- `struct acpi_device_id` for ACPI-described devices.
- `struct pci_device_id` for PCI devices.
- USB ID tables for USB devices.

The OF mechanism is used on DT-based architectures such as ARM and RISC-V, and also on PowerPC and MIPS systems.

### 3.3 What does `MODULE_DEVICE_TABLE(of, ...)` do?

It exports the driver's device-match information into module metadata. The module build tools can use that information to generate aliases. At runtime, a DT-created device can produce a modalias such as an `of:` alias; user-space device management can match that alias and ask `modprobe` to load the appropriate module.

Important distinction:

- The OF table supports **device-to-driver matching** in the kernel.
- `MODULE_DEVICE_TABLE` makes the match information available to **module autoloading**.
- The actual `probe()` function is called when the device and driver are successfully bound.

### 3.4 Binding and autoload flow

```text
DTS source
   |
   | compile
   v
DTB passed by bootloader
   |
   v
Linux parses DT and creates platform device
   |
   v
Device has compatible = "acme,smart-timer-v1"
   |
   +---- Kernel compares against registered driver's OF table
   |
   +---- Device emits uevent / OF modalias for user space
                 |
                 v
           udev or mdev
                 |
                 v
              modprobe
                 |
                 v
           module is loaded
                 |
                 v
       platform driver binds to device
                 |
                 v
              probe()
```

A driver may already be built into the kernel or loaded when the device is registered. In that case, the kernel's driver core can match it directly; module autoload is not a prerequisite for every bind.

**Exam distinction:** `compatible` matching is not the same thing as `insmod`. Matching identifies a suitable driver; module loading makes a module available when it is not already present.

---

## 4. The platform driver lifecycle

A platform driver is registered with the Linux platform bus. Its callbacks describe what to do when a matching device appears and disappears.

### 4.1 `probe()`

`probe()` is called when the kernel has matched a platform device with the driver. Its job is to initialise the device safely.

The lecture stresses **non-destructive probing**. Do not immediately write arbitrary values to a guessed physical address. A wrong address may refer to another peripheral or unrelated memory. First obtain the resource assigned to this device, validate it, map it, and only then access documented registers.

Typical probe sequence:

1. Allocate per-device software state.
2. Obtain the memory resource from the platform device.
3. Request and map the MMIO region.
4. Store the state pointer using `platform_set_drvdata()`.
5. Initialise hardware only when the register specification permits it.
6. Create the user-visible interface (for example, a sysfs group).
7. Return `0` on success or a negative error code on failure.

### 4.2 `remove()`

`remove()` is called when the device/driver is detached. It should undo resources that are not automatically managed, such as a sysfs group created by the driver.

The lecture's key point: `devm_*` resources are automatically released when the device is detached, but manually created interfaces still need to be removed.

### 4.3 `module_platform_driver()`

This macro registers and unregisters the `struct platform_driver` with the platform bus using the module's load/unload lifecycle. It avoids writing the standard module init/exit registration boilerplate manually.

### 4.4 Driver structure

```c
static struct platform_driver st_drv = {
    .probe  = st_probe,
    .remove = st_remove,
    .driver = {
        .name = "smarttimer",
        .of_match_table = st_of,
    },
};

module_platform_driver(st_drv);
```

The callback names (`st_probe`, `st_remove`) are chosen by the developer. What matters is assigning the correct function pointers in the structure.

---

## 5. Per-device state and resource-management APIs

A robust driver should avoid global variables for device state. A platform driver may bind to more than one instance of the same peripheral, each with a different address and independent state.

Example state structure:

```c
struct st_dev {
    void __iomem *base;
};
```

### 5.1 `devm_kzalloc()`

```c
st = devm_kzalloc(&pdev->dev, sizeof(*st), GFP_KERNEL);
if (!st)
    return -ENOMEM;
```

- Allocates kernel memory for the state structure.
- `kzalloc` zero-initialises the allocated memory.
- `devm_` means the allocation is device-managed.
- `GFP_KERNEL` is the normal allocation flag for code running in a context where sleeping is allowed.
- If allocation fails, return `-ENOMEM`.

### 5.2 `platform_get_resource()`

```c
res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
```

Obtains the first memory resource (`IORESOURCE_MEM`) associated with the platform device. The resource originates from firmware/platform data, such as the DT `reg` property.

The driver is therefore data-driven: it does not need to hard-code `0x70000000`.

### 5.3 `devm_ioremap_resource()`

```c
st->base = devm_ioremap_resource(&pdev->dev, res);
if (IS_ERR(st->base))
    return PTR_ERR(st->base);
```

This helper requests the MMIO region and maps it into the kernel's I/O address space. It returns an I/O-memory pointer (`void __iomem *`) or an encoded error pointer.

Why use it instead of a plain `ioremap()`?

- It requests the resource region, helping prevent conflicting drivers from claiming the same range.
- It validates the resource.
- The `devm_` form automatically releases the mapping and region when the device is detached or probe fails.
- It reduces error-path cleanup code.

Error helpers:

- `IS_ERR(ptr)` tests whether a returned pointer encodes an error.
- `PTR_ERR(ptr)` extracts the negative error code.

### 5.4 `platform_set_drvdata()` and `dev_get_drvdata()`

```c
platform_set_drvdata(pdev, st);
```

Stores the state pointer against this particular device. In a sysfs callback, use:

```c
struct st_dev *st = dev_get_drvdata(dev);
```

This supports multiple instances and avoids relying on one global `st` pointer.

### 5.5 Why kernel helpers instead of ordinary C functions?

Kernel code runs under kernel rules, not as a normal user-space program:

- Kernel drivers do not use the C standard library (`libc`).
- MMIO resources must be requested and mapped through kernel APIs.
- Device-managed helpers provide predictable lifetime handling.
- Resource APIs help prevent conflicts and invalid accesses.
- Per-device state avoids global-state problems and supports concurrency / multiple devices.

---

## 6. MMIO: how the CPU communicates with hardware registers

**Memory-mapped I/O (MMIO)** makes peripheral registers appear in a CPU address space. A register address is not ordinary RAM: reading or writing it can cause hardware actions.

Example: a write to a control register may enable a peripheral or start an operation; a read from a status register may report completion.

### 6.1 Why `readl()` and `writel()`?

Use Linux I/O accessors for MMIO:

```c
u32 value = readl(st->base + CTRL_OFFSET);
writel(value, st->base + CTRL_OFFSET);
```

- `readl()` reads a 32-bit value from an I/O register.
- `writel()` writes a 32-bit value to an I/O register.
- The base pointer is annotated `__iomem` to distinguish I/O memory from normal RAM.
- These accessors provide the architecture-aware semantics expected for device I/O.

Do not treat the mapped register window as a normal C array and casually dereference it. Do not use `memcpy()` on an MMIO register range unless the relevant kernel API and device semantics explicitly allow it.

### 6.2 Register offsets

A peripheral usually exposes registers at offsets from the mapped base:

```c
#define OFF_CTRL   0x00
#define OFF_STATUS 0x04
#define OFF_LEN    0x08
#define OFF_DATA   0x100
```

If `base` maps the peripheral's first register, the address of `STATUS` is `base + 0x04`.

### 6.3 Practical register-access sequence

```text
Device Tree reg
      |
      v
platform resource (physical address + size)
      |
      v
devm_ioremap_resource()
      |
      v
void __iomem *base
      |
      +---- readl(base + offset)  --> read register
      |
      +---- writel(value, base + offset) --> write register
```

**Practical note:** the hardware specification must define register width, offset, bit meanings, read/write side effects, reset values and access ordering. The driver must obey those definitions. A correct mapping does not make an incorrect register operation safe.

---

## 7. A small sysfs interface

The lecture uses sysfs as a compact demonstration interface. Sysfs exposes device attributes as files in the kernel's virtual filesystem, allowing a user to inspect or change selected device parameters.

It is suitable for small control/status values, not as a general high-throughput data-transfer mechanism.

### 7.1 `show` callback: read from hardware

```c
static ssize_t ctrl_show(struct device *dev,
                         struct device_attribute *attr,
                         char *buf)
{
    struct st_dev *st = dev_get_drvdata(dev);
    u32 value = readl(st->base + OFF_CTRL) & 0x3;

    return scnprintf(buf, PAGE_SIZE, "0x%08x\n", value);
}
```

Step by step:

1. The kernel passes the device and an output buffer.
2. `dev_get_drvdata()` retrieves this device's private state.
3. `readl()` reads the control register.
4. `& 0x3` keeps only bits 0 and 1.
5. `scnprintf()` formats the result into the sysfs buffer.
6. The callback returns the number of characters written.

### 7.2 `store` callback: write to hardware

```c
static ssize_t ctrl_store(struct device *dev,
                          struct device_attribute *attr,
                          const char *buf, size_t count)
{
    struct st_dev *st = dev_get_drvdata(dev);
    unsigned long value;
    int ret;

    ret = kstrtoul(buf, 0, &value);
    if (ret)
        return ret;

    writel((u32)value & 0x3, st->base + OFF_CTRL);
    return count;
}
```

Step by step:

1. User space writes text to the sysfs file.
2. `kstrtoul()` converts the text into an unsigned integer. Base `0` allows standard prefix-based base detection (for example, decimal or `0x` hexadecimal).
3. Invalid input is rejected.
4. `& 0x3` restricts the write to the two control bits used in the lecture example.
5. `writel()` writes the value to the hardware register.
6. Returning `count` tells sysfs that the supplied input was consumed.

### 7.3 Attribute declaration and group

```c
static DEVICE_ATTR_RW(ctrl);

static struct attribute *st_attrs[] = {
    &dev_attr_ctrl.attr,
    NULL,
};

static const struct attribute_group st_attr_group = {
    .attrs = st_attrs,
};
```

`DEVICE_ATTR_RW(ctrl)` creates the read/write attribute plumbing for callbacks named `ctrl_show` and `ctrl_store`.

Create the group during probe:

```c
ret = sysfs_create_group(&pdev->dev.kobj, &st_attr_group);
if (ret)
    return ret;
```

Remove it during detach:

```c
sysfs_remove_group(&pdev->dev.kobj, &st_attr_group);
```

The slide's example uses `sysfs_create_group()` and `sysfs_remove_group()` to manage the lifetime of the user-visible interface.

### 7.4 Example user-space interaction

```bash
# Read the current control value
cat /sys/bus/platform/devices/<device>/ctrl

# Write a value (example: enable bit 0)
echo 1 | sudo tee /sys/bus/platform/devices/<device>/ctrl
```

The actual sysfs path depends on the device name and kernel enumeration. Find the device rather than assuming a fixed path.

### 7.5 Sysfs design rules

- Keep attributes small and meaningful: one value or a small status/control operation.
- Use clear units and documented valid ranges.
- Validate all user input.
- Return negative error codes for invalid input or hardware failures.
- Remove attributes when the device is removed.
- Avoid exposing arbitrary register access to untrusted user space.
- Do not use sysfs for large streaming buffers; use a suitable binary interface or DMA-capable design.

**Exam point:** sysfs `show` is kernel-to-user text output; `store` is user-to-kernel text input. `scnprintf()` formats output; `kstrtoul()` parses input.

---

## 8. Safe minimal platform-driver skeleton

The following consolidates the lecture's APIs into one illustrative driver. Register offsets and compatible strings must match the actual hardware.

```c
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/of.h>
#include <linux/io.h>
#include <linux/ioport.h>
#include <linux/slab.h>
#include <linux/sysfs.h>
#include <linux/kernel.h>

#define OFF_CTRL 0x00

struct st_dev {
    void __iomem *base;
};

static ssize_t ctrl_show(struct device *dev,
                         struct device_attribute *attr, char *buf)
{
    struct st_dev *st = dev_get_drvdata(dev);
    u32 value = readl(st->base + OFF_CTRL) & 0x3;

    return scnprintf(buf, PAGE_SIZE, "0x%08x\n", value);
}

static ssize_t ctrl_store(struct device *dev,
                          struct device_attribute *attr,
                          const char *buf, size_t count)
{
    struct st_dev *st = dev_get_drvdata(dev);
    unsigned long value;
    int ret = kstrtoul(buf, 0, &value);

    if (ret)
        return ret;

    writel((u32)value & 0x3, st->base + OFF_CTRL);
    return count;
}

static DEVICE_ATTR_RW(ctrl);

static struct attribute *st_attrs[] = {
    &dev_attr_ctrl.attr,
    NULL,
};

static const struct attribute_group st_attr_group = {
    .attrs = st_attrs,
};

static int st_probe(struct platform_device *pdev)
{
    struct st_dev *st;
    struct resource *res;
    int ret;

    st = devm_kzalloc(&pdev->dev, sizeof(*st), GFP_KERNEL);
    if (!st)
        return -ENOMEM;

    res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    if (!res)
        return -ENODEV;

    st->base = devm_ioremap_resource(&pdev->dev, res);
    if (IS_ERR(st->base))
        return PTR_ERR(st->base);

    platform_set_drvdata(pdev, st);

    ret = sysfs_create_group(&pdev->dev.kobj, &st_attr_group);
    if (ret)
        return ret;

    dev_info(&pdev->dev, "SmartTimer probed\n");
    return 0;
}

static int st_remove(struct platform_device *pdev)
{
    sysfs_remove_group(&pdev->dev.kobj, &st_attr_group);
    dev_info(&pdev->dev, "SmartTimer removed\n");
    return 0;
}

static const struct of_device_id st_of[] = {
    { .compatible = "acme,smart-timer-v1" },
    { }
};
MODULE_DEVICE_TABLE(of, st_of);

static struct platform_driver st_drv = {
    .probe = st_probe,
    .remove = st_remove,
    .driver = {
        .name = "smarttimer",
        .of_match_table = st_of,
    },
};

module_platform_driver(st_drv);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("Example SmartTimer platform driver");
```

**Practical note:** kernel API details can vary across kernel versions (including callback signatures). Build against the exact target kernel headers. This is an educational skeleton, not a substitute for the target peripheral's register specification. For production code, also consider locking, hardware reset/clock handling, interrupt handling, runtime power management and the relevant subsystem framework.

---

## 9. Multiple devices and per-device state

A major benefit of resource-based platform drivers is that the same driver can support multiple instances.

For example, two SmartTimer blocks may have different DT `reg` ranges:

```dts
timer0: smart-timer@70000000 {
    compatible = "acme,smart-timer-v1";
    reg = <0x70000000 0x1000>;
};

timer1: smart-timer@70001000 {
    compatible = "acme,smart-timer-v1";
    reg = <0x70001000 0x1000>;
};
```

Both nodes use the same compatible string. The kernel can create two platform devices and call `probe()` for each. Each probe obtains that instance's resource and allocates its own `struct st_dev`.

**Why avoid globals?** A single global base pointer cannot safely represent two independent devices. Per-device driver data gives each instance its own MMIO mapping and state.

---

## 10. Transferring blocks of data to hardware

The lecture moves beyond individual control registers and considers sending a block of samples to an accelerator such as an FFT unit.

### 10.1 Why an FFT accelerator?

An FFT performs mathematical operations on complex-number samples. It is a useful FPGA accelerator example because many operations can be performed in parallel in hardware. A software FFT executes many instructions sequentially or with limited parallelism; a hardware implementation can instantiate parallel arithmetic resources and reduce the number of clock cycles required, subject to the actual design.

A 32-point FFT accepts 32 complex input samples and produces a transformed set of complex output samples. Each complex sample has a real and imaginary component.

### 10.2 Three transfer approaches

| Method | How it works | Advantages | Limitations / suitable use |
|---|---|---|---|
| Register FIFO | CPU writes each word/sample to one data register; hardware consumes entries | Simple hardware interface | Many MMIO writes; higher CPU overhead |
| MMIO array / SRAM window | CPU writes consecutive words into a mapped data window, then writes length and START | Convenient for small blocks; simple accelerator interface | CPU still performs each write; not ideal for large/high-rate data |
| DMA | DMA engine transfers a memory buffer to/from the device; completion may signal by interrupt | Efficient for large or frequent transfers; CPU is less involved in copying | More complex: DMA mapping, ownership, alignment, cache/coherency and completion handling |

The slide gives the general guidance: FIFO is simple but may cost more CPU; a small MMIO array is practical for small blocks; DMA is preferred for large or frequent buffers.

### 10.3 FIFO operation

```text
CPU                         Accelerator
 |                               |
 |---- write sample 0 ---------->|
 |---- write sample 1 ---------->|
 |---- write sample 2 ---------->|
 |             ...               |
 |---- write sample N ---------->|
 |                               | consume/process FIFO entries
```

A FIFO is a first-in, first-out queue. The CPU repeatedly writes to the same FIFO data-register address; the peripheral advances its internal write pointer.

### 10.4 MMIO array operation

```text
CPU                         Accelerator
 |                               |
 |-- write DATA[0] ------------->|
 |-- write DATA[1] ------------->|  Input buffer / SRAM window
 |-- write DATA[2] ------------->|
 |       ...                     |
 |-- write DATA[N-1] ----------->|
 |-- write LEN ----------------->|
 |-- set START ----------------->|
 |                               | process block
 |<--------- DONE ---------------|
```

Here, each sample is placed at a different offset in the mapped data window. The CPU then tells the accelerator how many complex samples are valid and starts the operation.

### 10.5 DMA operation

```text
CPU prepares buffer in RAM
        |
        v
DMA mapping / address setup
        |
        v
Program device/DMA address and transfer length
        |
        v
Start DMA transfer
        |
        v
DMA engine moves data
        |
        v
Completion interrupt / status
        |
        v
CPU consumes result after ownership/synchronisation
```

**Practical note:** do not pass a normal CPU virtual address directly to hardware and assume it is a DMA address. Use the Linux DMA API and follow the platform's coherency requirements. DMA is a design topic beyond the small sysfs demonstration.

---

## 11. FFT block demonstration: register map and sample format

The slide's MMIO array example uses this register layout:

| Offset | Register | Meaning |
|---:|---|---|
| `0x00` | `CTRL` | bit 0 = EN, bit 1 = START |
| `0x04` | `STATUS` | bit 0 = DONE |
| `0x08` | `LEN` | Number of complex samples |
| `0x100` | `DATA` | 64 × 32-bit words = 32 complex samples |

The data window stores 64 32-bit values. Each complex sample uses two 32-bit words: one real value and one imaginary value.

Conceptual layout:

```text
DATA + 0x00 : sample 0 real
DATA + 0x04 : sample 0 imaginary
DATA + 0x08 : sample 1 real
DATA + 0x0C : sample 1 imaginary
                 ...
DATA + 0xFC : sample 31 imaginary
```

The lecture describes writing each word using:

```c
writel(value, base + OFF_DATA + i * 4);
```

Then program the number of complex samples:

```c
writel(n / 2, base + OFF_LEN);
```

Here `n` is the number of 32-bit words written. Dividing by two converts the word count into a complex-sample count.

Finally, pulse the START bit according to the hardware's register protocol. The exact sequence (whether EN must be set first, whether START is a pulse or level, and how DONE is cleared) must come from the hardware specification.

### 11.1 Worked example: eight words

Suppose the user supplies:

```text
1 2 3 4 5 6 7 8
```

Pairing gives four complex samples:

| Complex sample | Real word | Imaginary word |
|---:|---:|---:|
| 0 | 1 | 2 |
| 1 | 3 | 4 |
| 2 | 5 | 6 |
| 3 | 7 | 8 |

There are 8 scalar words, therefore:

\[
\text{complex sample count} = \frac{8}{2} = 4
\]

So the driver writes `LEN = 4`.

If four more scalar words are appended, the total becomes 12 words, representing 6 complex samples.

**Exam point:** `LEN` is the number of complex samples, not the number of 32-bit real/imaginary words.

---

## 12. Sysfs for small values versus block/binary data

The transcript demonstrates that a sysfs attribute can parse human-readable strings and write multiple values into a device's vector/data window. This is convenient for testing and teaching.

For example, a string containing eight values can be parsed into eight 32-bit words, then the driver can set `LEN` to four complex samples.

However, parsing text is inefficient:

1. The kernel receives ASCII characters.
2. It must parse each number.
3. It converts each value into a binary integer.
4. It writes each integer to the MMIO data window.

For actual high-volume data transfer, the lecture notes that a binary interface is more appropriate. The transcript also demonstrates a file-to-file workflow in which already-binary data can be copied to the device-facing interface.

**Design guideline:**

- A few control/status values → sysfs is suitable.
- Small demonstration blocks → a simple vector interface may be acceptable.
- Large/frequent buffers → design a proper binary or DMA path.
- High-throughput accelerator → use DMA and an appropriate buffer ownership protocol.

Do not mistake a convenient teaching interface for an efficient production data path.

---

## 13. Module loading: `insmod`, `modprobe`, aliases and autoload

### 13.1 `insmod`

```bash
sudo insmod smarttimer.ko
```

`insmod` inserts the exact module file specified. It is useful for manual experiments, but it does not perform the full name/alias/dependency resolution that `modprobe` provides.

### 13.2 `modprobe`

```bash
sudo modprobe smarttimer
```

`modprobe` loads a module by its module name and uses module dependency and alias information. It is the normal tool used by the user-space module-loading infrastructure.

### 13.3 Why autoload needs more than a driver source file

For DT-based automatic loading, the system needs:

1. A driver module containing `MODULE_DEVICE_TABLE(of, st_of)`.
2. The module installed under the target root's `/lib/modules/<kernel-version>/`.
3. Dependency and alias metadata generated by `depmod`.
4. A user-space hotplug manager such as `udev` or BusyBox `mdev`.
5. `modprobe` available in the root filesystem / initramfs.
6. The kernel uevent path configured so the modalias can be acted upon.

### 13.4 Build/install and metadata commands

```bash
make -C "$KDIR" M="$PWD" modules
```

Builds the external module against the selected kernel build tree.

```bash
sudo make -C "$KDIR" M="$PWD" modules_install
```

Installs the module into the default module directory for that kernel (subject to build configuration and permissions).

For a staged initramfs root:

```bash
make -C "$KDIR" M="$PWD" \
    INSTALL_MOD_PATH="$INITRAMFS" modules_install
```

Then generate metadata for that root:

```bash
depmod -a -b "$INITRAMFS" "$(make -s -C "$KDIR" kernelrelease)"
```

- `-a` asks `depmod` to process module dependencies and aliases.
- `-b` specifies the alternate root directory.
- `kernelrelease` supplies the matching kernel version directory name.

The initramfs should contain the installed modules and metadata such as `modules.dep` and `modules.alias`, plus `/sbin/modprobe` (kmod or BusyBox) and a configured `udev` or `mdev` hotplug mechanism.

### 13.5 Autoload sequence

```text
DT device registered
       |
       v
Kernel emits uevent with modalias
       |
       v
udev / mdev receives event
       |
       v
modalias matched against modules.alias
       |
       v
modprobe loads matching module
       |
       v
driver binds and probe() runs
```

**Troubleshooting:** if the device exists but the module does not autoload, check the compatible string, OF match table, `MODULE_DEVICE_TABLE`, installed module path, kernel version directory, `depmod` metadata, `modprobe` availability and udev/mdev configuration.

---

## 14. Initramfs: what must be included?

An initramfs is an early user-space root filesystem loaded during boot. If module autoload is expected before the real root filesystem is mounted, the required pieces must be available there.

Checklist:

- `/lib/modules/<kernel-version>/<module>.ko`
- `/lib/modules/<kernel-version>/modules.dep`
- `/lib/modules/<kernel-version>/modules.alias`
- `/sbin/modprobe` (kmod or BusyBox implementation)
- `udev` or BusyBox `mdev`, configured to handle hotplug events
- Any required helper utilities and configuration

The module must match the running kernel version and configuration. A module built for a different kernel release may fail to load.

---

## 15. Comparison with other operating systems

| Environment | How devices/drivers are associated |
|---|---|
| Linux platform driver | DT/ACPI describes device; compatible/ID table matches driver; probe initialises it |
| Windows WDF | INF declares hardware IDs; Plug-and-Play manager matches and loads the driver; registry stores configuration/resources |
| Zephyr / RTOS | Often uses static device tables or build-time Device Tree; driver instances are initialised using build-time definitions/macros |
| Bare metal | No general OS driver-discovery framework; firmware uses known addresses and initialises hardware manually |

Linux's DT/platform model supports late binding and multiple instances while keeping the driver reusable. Bare-metal code has fewer layers and can be simpler for a fixed system, but hardware discovery and driver management are manual.

---

## 16. Practical lab workflow: from FPGA IP to Linux sysfs

This workflow combines the lecture's SmartTimer demonstration and the slide deck's platform-driver flow.

### Step 1 — Confirm the hardware design

Before writing Linux code, confirm:

- The FPGA IP block is actually present in the bitstream / SoC design.
- Its AXI/MMIO base address and address range are known.
- Register offsets, widths, access permissions and reset values are documented.
- The hardware is reachable from the CPU and any clock/reset requirements are satisfied.

The DT does not create the peripheral. It describes hardware that must already exist in the FPGA/SoC design or simulation platform.

### Step 2 — Describe it in Device Tree

Add the correct node under the actual parent bus:

```dts
smart-timer@70000000 {
    compatible = "acme,smart-timer-v1";
    reg = <0x70000000 0x1000>;
    status = "okay";
};
```

Ensure address/size cell definitions and bus address translation are correct for the parent bus.

### Step 3 — Verify the live tree

After booting with the correct DTB:

```bash
ls /proc/device-tree/
ls /proc/device-tree/axi/
hexdump -C /proc/device-tree/axi/smart-timer@70000000/compatible
hexdump -C /proc/device-tree/axi/smart-timer@70000000/reg
```

This confirms the node and properties reached the running kernel. It does not prove the hardware is electrically or logically functioning.

### Step 4 — Implement the OF match table

Ensure the driver's compatible string exactly matches the DT node and include `MODULE_DEVICE_TABLE(of, ...)`.

### Step 5 — Implement `probe()`

Allocate state, obtain the memory resource, map it using `devm_ioremap_resource()`, save driver data, and create the sysfs group. Check every function that can fail.

### Step 6 — Build and load

Build against the target kernel's build tree. For a first test, manually load the module with `insmod` or `modprobe`, then inspect kernel messages:

```bash
dmesg | tail -n 50
ls /sys/bus/platform/devices/
```

### Step 7 — Test one safe register

Read a documented status/control register. Write only a documented safe value. Confirm the result using `cat` on the sysfs attribute and, where possible, observe the hardware output.

### Step 8 — Test remove/unload

Remove the module during a controlled test. Verify that the sysfs group disappears and managed resources are released.

### Step 9 — Enable autoload

Install the module into the correct root filesystem, run `depmod`, include the required metadata/tools in initramfs and verify the uevent → modalias → modprobe path.

### Step 10 — Extend to block transfers

Only after register access is reliable, add an MMIO array or FIFO interface. For large/frequent transfers, evaluate DMA.

---

## 17. Common errors and debugging

| Symptom | Likely cause | What to check |
|---|---|---|
| `probe()` never runs | No device node or compatible mismatch | Live DT node, `status`, OF table, kernel logs |
| Module does not autoload | Missing alias metadata or hotplug tool | `MODULE_DEVICE_TABLE`, `modules.alias`, `depmod`, udev/mdev |
| `devm_ioremap_resource()` fails | Invalid or conflicting resource | DT `reg`, parent bus cells/ranges, resource ownership |
| Reads return unexpected values | Wrong offset/width, clock/reset issue, incorrect hardware map | IP register specification and actual address map |
| System hangs after register write | Unsafe write or side-effect register misuse | Verify register semantics and only write documented bits |
| Sysfs file absent | `sysfs_create_group()` failed or probe did not complete | Check return code and `dmesg` |
| Sysfs file remains / lifecycle issue | Missing removal of manually created group | `sysfs_remove_group()` in remove |
| Works with `insmod`, not autoload | Module alias / initramfs setup issue | `modinfo`, `modules.alias`, module installation path |
| Second device breaks first | Global state used instead of per-device state | `platform_set_drvdata()` / `dev_get_drvdata()` |

### Safe debugging principles

1. Never test a guessed MMIO address by writing random values.
2. Check the DT resource and actual FPGA address map independently.
3. Start with a documented read-only register where possible.
4. Add one feature at a time: binding, mapping, read, write, sysfs, block transfer.
5. Check return values from all resource and sysfs operations.
6. Use `dmesg` and `dev_info()` / `dev_err()` for kernel-side diagnostics.
7. Test on a development board or simulator before relying on the driver in a critical system.

---

## 18. Important APIs — quick reference

| API / macro | Purpose |
|---|---|
| `struct of_device_id` | DT compatible match table |
| `MODULE_DEVICE_TABLE(of, ...)` | Exports OF aliases for module autoload |
| `module_platform_driver()` | Registers/unregisters platform driver |
| `probe()` | Initialises one matched device |
| `remove()` | Tears down manually managed interfaces/state |
| `devm_kzalloc()` | Device-managed, zeroed kernel allocation |
| `platform_get_resource()` | Gets resource from platform device |
| `devm_ioremap_resource()` | Requests and maps MMIO resource |
| `IS_ERR()` / `PTR_ERR()` | Checks and extracts error pointer |
| `platform_set_drvdata()` | Associates private state with device |
| `dev_get_drvdata()` | Retrieves private state in callbacks |
| `readl()` / `writel()` | 32-bit MMIO read/write accessors |
| `DEVICE_ATTR_RW()` | Declares read/write sysfs attribute |
| `sysfs_create_group()` | Creates device attribute group |
| `sysfs_remove_group()` | Removes device attribute group |
| `scnprintf()` | Formats text safely into bounded buffer |
| `kstrtoul()` | Parses user-provided integer text |
| `depmod` | Generates module dependency and alias metadata |
| `modprobe` | Loads modules by name/alias and handles dependencies |
| `insmod` | Inserts a specified module file |

---

## 19. Exam-focused questions and answers

### Q1. What is a platform device?

A platform device is generally an on-SoC or board-integrated peripheral described through firmware such as Device Tree or ACPI. It is not normally discovered by PCI/USB-style enumeration.

### Q2. How does Linux match a DT device to a platform driver?

The DT node supplies a `compatible` string. The driver provides a `struct of_device_id` table containing supported strings. The kernel compares them and binds a matching device to the driver, invoking `probe()`.

### Q3. What is the purpose of `MODULE_DEVICE_TABLE(of, ...)`?

It exports the OF match table into module metadata so module tools can generate aliases. Those aliases support automatic loading in response to a device modalias/uevent.

### Q4. Why is `probe()` called non-destructive?

Because the driver must not assume an arbitrary address or immediately write to hardware. It should acquire and validate the resource and initialise only documented registers. An incorrect write can affect unrelated hardware.

### Q5. Why use `platform_get_resource()`?

It retrieves the resource described for the device by firmware/platform setup. This avoids hard-coded physical addresses and allows one driver to work with different instances or boards.

### Q6. What is the advantage of `devm_ioremap_resource()`?

It requests and maps the MMIO resource, validates it, and automatically releases the mapping/resource when the device is detached or probe fails.

### Q7. What is the difference between `readl()` and `writel()`?

`readl()` reads a 32-bit value from MMIO; `writel()` writes a 32-bit value to MMIO. They are I/O accessors, not ordinary RAM loads/stores.

### Q8. Why use `platform_set_drvdata()`?

It stores per-device private state. This avoids global variables and supports multiple instances of the same peripheral.

### Q9. What is the purpose of sysfs?

Sysfs exposes selected device attributes as files in a virtual filesystem. A `show` callback returns information to user space; a `store` callback accepts user input and performs a controlled operation.

### Q10. Why are `kstrtoul()` and `scnprintf()` used?

`kstrtoul()` parses user text into an integer; `scnprintf()` formats a value into the bounded output buffer for a sysfs read.

### Q11. Why should sysfs not be used for large data transfers?

Sysfs is designed for small attributes. Text parsing and per-value operations add overhead. Binary interfaces or DMA-oriented buffer paths are more suitable for large/frequent data.

### Q12. Compare FIFO, MMIO array and DMA.

FIFO writes each word to one register; it is simple but requires many CPU writes. An MMIO array writes words to consecutive offsets then programs length/start; it suits small blocks. DMA transfers larger buffers with less CPU copying but needs DMA mapping, synchronisation and completion handling.

### Q13. In the FFT demo, why is `LEN = n/2`?

The data is stored as 32-bit scalar words in real/imaginary pairs. Two words represent one complex sample, so `n` words correspond to `n/2` complex samples.

### Q14. What is needed for module autoload?

An OF match table exported with `MODULE_DEVICE_TABLE`, an installed module, `depmod`-generated alias/dependency metadata, `modprobe`, and a hotplug manager such as udev or mdev to react to uevents.

### Q15. What is the role of initramfs?

It provides early user space. If a driver must load before the real root filesystem is mounted, initramfs must contain the module, matching module metadata, `modprobe`, and a configured uevent handler.

### Q16. Why is Device Tree not the hardware itself?

DT is a description. The FPGA/SoC design must actually implement the peripheral and decode the described address range. A node in `/proc/device-tree` proves only that the kernel received the description.

---

## 20. Practical exercises

1. **Binding exercise:** change the compatible string in the DT node but not the driver. Predict whether `probe()` runs, then verify.
2. **Resource exercise:** inspect the live `reg` property and compare it with the hardware address map.
3. **Probe exercise:** add `dev_info()` messages at the beginning and end of `probe()` and inspect `dmesg`.
4. **MMIO exercise:** read a documented status register using `readl()` and expose it through a read-only sysfs attribute.
5. **Sysfs exercise:** implement a control attribute that accepts only values 0–3 and rejects invalid input.
6. **Multi-instance exercise:** describe two compatible timer instances at different addresses and verify that each gets separate private state.
7. **FFT exercise:** write eight scalar words and verify that `LEN` becomes four complex samples.
8. **Autoload exercise:** inspect module aliases, install the module into a test root, run `depmod`, and verify the modalias-to-modprobe path.
9. **Design exercise:** decide when a FIFO, MMIO array or DMA is appropriate for a 32-sample accelerator input.

## 21. Final revision summary

- A platform device is described by DT/ACPI because it is generally not self-enumerating like PCI/USB.
- DT `compatible` must match an entry in the driver's OF table.
- `MODULE_DEVICE_TABLE(of, ...)` exports match metadata for module autoload.
- `probe()` safely allocates state, obtains resources, maps MMIO and creates interfaces.
- `remove()` removes manually created interfaces; `devm_*` resources are automatically released.
- Use `readl()` and `writel()` for MMIO.
- Use sysfs for small control/status attributes, not high-throughput buffers.
- For block data, choose FIFO, MMIO array or DMA based on throughput and complexity.
- In the FFT example, two 32-bit words form one complex sample, so `LEN = words / 2`.
- Autoload requires module aliases, installed modules, `depmod`, `modprobe`, and udev/mdev in the appropriate root filesystem or initramfs.

**One-line takeaway:** Device Tree describes the peripheral; the platform driver binds to it, obtains its resources safely, controls it through MMIO, and exposes only a deliberate interface to user space.
