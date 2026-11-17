# Week 5 — Device Tree: Describing Hardware for Linux
## Detailed exam notes with theory, implementation workflow, diagrams and revision questions

**Source basis:** `ELFPGA5.pdf` (47-page lecture transcript) and `05-device-tree.pdf` (22-page lecture slide deck). These notes preserve the lecture's terminology, SmartTimer example, commands and demonstration flow. Explanatory additions and project-specific extensions are identified as **Practical interpretation** where appropriate.

**Main theme:** Device Tree separates the description of hardware resources from the implementation of reusable Linux device drivers. The lecture demonstrates this using a SmartTimer peripheral at `0x70000000` in a Zynq/ZedBoard Renode platform.

------------------------------------------------------------------------

## 1. Learning objectives

By the end of this week, you should be able to:

1.  Explain why Linux needs a description of the hardware present in an
    embedded system.
2.  Explain the role of the bootloader, kernel, Device Tree Source
    (DTS), Device Tree Blob (DTB), and Device Tree Compiler (DTC).
3.  Read the important nodes and properties in a Device Tree.
4.  Decompile a DTB into DTS, edit the description, compile it, and
    inspect the live tree.
5.  Explain how a `compatible` string connects a Device Tree node to a
    Linux platform driver.
6.  Explain how a platform driver obtains a memory resource and maps it
    for register access.
7.  Distinguish the Device Tree approach from older board files and from
    the typical x86 ACPI/PCI approach.
8.  Trace the path from an FPGA peripheral to a Linux driver and,
    eventually, a user-space interface.

------------------------------------------------------------------------

## 2. Why does Linux need hardware description?

A Linux kernel needs to know what hardware exists in the system and
where its resources are located.

For a memory-mapped peripheral, the kernel may need to know:

-   The peripheral's register base address.
-   The size of its register region.
-   The interrupt number, if it uses an interrupt.
-   The bus under which the peripheral is connected.
-   Which driver is suitable for the peripheral.

### 2.1 The earlier, hard-coded approach

In a simple bring-up experiment, a developer may load a module and
directly pass a physical base address:

``` bash
sudo insmod mmio_demo.ko phys_base=0x70000000
```

This can be useful during initial testing. However, the driver or
module-loading command is now tied to a particular address.

If the same peripheral is moved to another address, or the design is
used on another board, the developer may have to change the parameters
or code.

**Main limitation:** hardware-specific information becomes mixed with
the driver-loading procedure.

### 2.2 Device Tree approach

Device Tree separates hardware description from driver implementation.

-   The hardware is described as data.
-   The description is passed to the kernel at boot.
-   A driver declares which hardware descriptions it supports.
-   The kernel matches the driver to the appropriate Device Tree node.
-   The driver obtains the resources from the kernel rather than
    hard-coding the address.

This makes it possible to reuse a driver across different boards when
the hardware interface is compatible.

**Important idea:** describe the hardware once; reuse the driver
wherever that hardware is present.

------------------------------------------------------------------------

## 3. Declarative versus imperative programming

  -----------------------------------------------------------------------
  Imperative approach                 Declarative approach
  ----------------------------------- -----------------------------------
  Describes the steps to perform      Describes the state or facts

  Often contains procedural           Contains a hardware description
  instructions                        

  Board-specific setup may be written Hardware information is written in
  in C                                DTS

  Changes can require rebuilding      A different DTB can describe a
  board-specific code                 different board
  -----------------------------------------------------------------------

Device Tree is **declarative**. It tells Linux what hardware exists; it
does not provide a sequence of instructions for operating that hardware.

A Device Tree should describe hardware, not encode operating policy or
application logic.

------------------------------------------------------------------------

## 4. Bootloader, kernel, and Device Tree boot flow

A simplified embedded Linux boot sequence is:

``` text
Power ON
   |
   v
Boot ROM / initial platform boot
   |
   v
Bootloader
   |---- Loads Linux kernel image
   |
   |---- Loads Device Tree Blob (DTB)
   |
   |---- Passes DTB information to the kernel
   v
Linux kernel starts
   |
   |---- Reads the Device Tree
   |---- Identifies devices and resources
   |---- Matches devices with available drivers
   v
Drivers probe and initialize devices
   |
   v
Linux user space starts
```

### 4.1 What does the bootloader do?

The bootloader is responsible for preparing the system to start the
operating system. In the context of this lecture, the important point is
that it loads the kernel and the DTB and makes the Device Tree
information available to the kernel.

### 4.2 What does the kernel do with the DTB?

The kernel reads the hardware description and uses it to identify
devices and their resources. A driver can then obtain information such
as a register address and size through kernel resource APIs.

### 4.4 Device Tree boot and driver-discovery sequence

The following is a conceptual system sequence, not a hardware bus timing diagram:

```mermaid
flowchart TD
    A[Power-on and boot ROM] --> B[Bootloader loads kernel and DTB]
    B --> C[Linux kernel parses the DTB]
    C --> D[Kernel creates platform device from node]
    D --> E[Compare DT compatible with driver match table]
    E --> F{Compatible match?}
    F -- Yes --> G[Call platform driver's probe]
    G --> H[Obtain and map MMIO resource]
    H --> I[Initialize peripheral and expose interface]
    F -- No --> J[Device remains without this driver bound]
```

**Exam point:** the DTB tells Linux what hardware is described; the driver supplies the code that knows how to operate that hardware. A Device Tree node alone does not operate the peripheral.

### 4.3 Is Device Tree essential?

No. The lecture explains that Device Tree is not the only possible way
to describe hardware.

-   Bare-metal firmware can directly include hardware information in its
    bring-up code, but this does not scale well.
-   Typical x86 systems use ACPI and PCI enumeration.
-   Device Tree is commonly used for embedded Linux systems such as ARM
    and RISC-V platforms.
-   Linux can operate without Device Tree on some platforms, but a
    scalable hardware-description mechanism is still required.

------------------------------------------------------------------------

## 5. Important Device Tree file formats and tools

  -----------------------------------------------------------------------
  Term                    Meaning                 Purpose
  ----------------------- ----------------------- -----------------------
  DTS                     Device Tree Source      Human-readable text
                                                  description

  DTB                     Device Tree Blob        Compiled binary
                                                  description passed to
                                                  the kernel

  DTBO                    Device Tree Blob        Compiled overlay that
                          Overlay                 modifies or extends a
                                                  base tree

  DTC                     Device Tree Compiler    Converts between DTS
                                                  and DTB formats

  `fdtoverlay`            Overlay utility         Applies a DTBO to a
                                                  base DTB
  -----------------------------------------------------------------------

### 5.1 DTS

A DTS file is the editable, text-based description of the hardware.

Example:

``` dts
uart0: serial@101f1000 {
    compatible = "arm,pl011";
    reg = <0x101f1000 0x1000>;
    interrupts = <5>;
};
```

### 5.2 DTB

A DTB is the compiled binary representation of a DTS. The bootloader
passes the DTB to the kernel.

### 5.3 DTC

DTC can compile a DTS into a DTB and decompile a DTB into a DTS.

Check the available options:

``` bash
dtc -h
```

Decompile a DTB:

``` bash
dtc -I dtb -O dts -o zynq-zed.dts zynq-zed.dtb
```

Compile a DTS:

``` bash
dtc -I dts -O dtb -o zynq-zed.dtb zynq-zed.dts
```

Interpretation:

-   `-I` specifies the input format.
-   `-O` specifies the output format.
-   `-o` specifies the output file.

------------------------------------------------------------------------

## 6. Nodes and properties

A Device Tree is a hierarchical structure made of **nodes** and
**properties**.

-   A **node** represents a hardware component, bus, or logical
    grouping.
-   A **property** describes an attribute of that node.
-   Nodes can contain child nodes.
-   The root node is `/`.

Example:

``` dts
/ {
    axi {
        smart-timer@70000000 {
            compatible = "acme,smart-timer-v1";
            reg = <0x70000000 0x1000>;
            status = "okay";
        };
    };
};
```

Here:

-   `/` is the root node.
-   `axi` is a child of the root.
-   `smart-timer@70000000` is a child of the AXI bus node.
-   `compatible`, `reg`, and `status` are properties.

## 7. Important Device Tree properties

### 7.1 `compatible`

Identifies the programming interface or hardware type so that a suitable
driver can match the device.

``` dts
compatible = "acme,smart-timer-v1";
```

The driver must use a matching string in its Device Tree match table.

A mismatch can prevent the driver from binding to the device.

### 7.2 `reg`

Describes the device's address and size within its parent bus address
space.

Lecture example:

``` dts
reg = <0x70000000 0x1000>;
```

Interpretation in the lecture's example:

-   Base address: `0x70000000`
-   Size: `0x1000` bytes
-   `0x1000` bytes = 4096 bytes = 4 KiB

The `reg` property's interpretation depends on the parent bus's
address-cell and size-cell definitions. Do not assume that every Device
Tree uses the same number of cells.

### 7.3 `status`

Indicates whether a device is enabled.

``` dts
status = "okay";
```

A node may also be disabled:

``` dts
status = "disabled";
```

### 7.4 `interrupts`

Describes the interrupt information associated with a device.

``` dts
interrupts = <5>;
```

The exact interpretation depends on the interrupt controller and its
binding. The lecture's simplified UART example uses interrupt number
`5`.

### 7.5 `#address-cells`

Specifies how many cells are used to represent an address in a bus's
child `reg` properties.

### 7.6 `#size-cells`

Specifies how many cells are used to represent a region size in a bus's
child `reg` properties.

### 7.7 `ranges`

Describes address translation between a child bus address space and its
parent address space.

**Exam point:** `#address-cells`, `#size-cells`, and `ranges` are
bus-level properties that affect how child-device resources are
interpreted.

------------------------------------------------------------------------

## 8. Important standard nodes

When inspecting a board's DTS, the lecture asks you to recognize these
common nodes:

  -----------------------------------------------------------------------
  Node                                General purpose
  ----------------------------------- -----------------------------------
  `/`                                 Root of the Device Tree

  `/chosen`                           Boot-time information such as
                                      kernel command line and console
                                      selection

  `/aliases`                          Short aliases for selected Device
                                      Tree paths

  `/memory`                           Describes system memory

  `/cpus`                             Describes CPU nodes

  `/axi`                              AXI bus node in the lecture's
                                      ZedBoard example
  -----------------------------------------------------------------------

The tree also contains hardware descriptions for components such as the
interrupt controller (GIC) and timers.

**Important:** `/axi` is the parent bus used by the lecture's ZedBoard
example. A different board or FPGA design may have a different
hierarchy.

------------------------------------------------------------------------

## 9. Unit address and `reg`

The node name may contain a unit address after `@`.

Example:

``` dts
smart-timer@70000000 {
    reg = <0x70000000 0x1000>;
};
```

The unit address `70000000` corresponds to the first address value in
the `reg` property in this example.

Do not confuse:

-   Node name: `smart-timer@70000000`
-   Base address: `0x70000000`
-   Region size: `0x1000`

------------------------------------------------------------------------

## 10. Lecture example: adding SmartTimer

The slides use a Zynq/ZedBoard-style Device Tree example and add a
SmartTimer peripheral under the AXI bus.

The example properties are:

  Property            Lecture value
  ------------------- ------------------------
  Node name           `smart-timer@70000000`
  Compatible string   `acme,smart-timer-v1`
  Base address        `0x70000000`
  Size                `0x1000`
  Status              `okay`
  Parent              `/axi`

DTS example:

``` dts
/ {
    axi {
        smarttimer0: smart-timer@70000000 {
            compatible = "acme,smart-timer-v1";
            reg = <0x70000000 0x1000>;
            status = "okay";
        };
    };
};
```

This is a fragment illustrating the node to add. In an actual DTS, edit
the existing tree and place the node inside the correct existing parent.
Do not create duplicate root or bus nodes accidentally.

### 10.1 Why is the node under `/axi`?

The lecture's hardware model places the SmartTimer on the AXI bus. The
Device Tree hierarchy should reflect the actual hardware
interconnection.

Placing a node under the wrong bus can cause its address to be
interpreted incorrectly.

### 10.2 Why does the address matter?

The driver eventually needs to access the peripheral's memory-mapped
registers. The Device Tree describes the register region so that the
kernel can provide it to the driver.

### 10.3 Why does the size matter?

The size tells Linux how large the resource region is. In this example,
the region is 4 KiB.

------------------------------------------------------------------------

## 11. Decompile the original DTB

The lecture first converts the existing binary Device Tree into an
editable DTS.

``` bash
dtc -I dtb -O dts -o dts/zynq-zed.dts \
    binfiles/zynq-zed.dtb
```

Then inspect the DTS:

``` bash
less dts/zynq-zed.dts
```

Look for:

-   Root `model` and top-level `compatible`.
-   `/chosen`.
-   `/aliases`.
-   `/memory`.
-   `/cpus`.
-   Interrupt-controller and timer descriptions.
-   `/axi`.
-   `#address-cells`.
-   `#size-cells`.
-   `ranges`.

Useful searches:

``` bash
grep -n "axi" dts/zynq-zed.dts
grep -n "address-cells" dts/zynq-zed.dts
grep -n "size-cells" dts/zynq-zed.dts
```

------------------------------------------------------------------------

## 12. Device Tree overlay

An overlay is an additional Device Tree description that can be applied
to a base DTB.

It is useful when you want to add or modify hardware descriptions
without manually rebuilding the complete base DTS.

Lecture overlay example:

``` dts
/dts-v1/;
/plugin/;

/ {
    fragment@0 {
        target-path = "/axi";

        __overlay__ {
            smarttimer0: smart-timer@70000000 {
                compatible = "acme,smart-timer-v1";
                reg = <0x70000000 0x1000>;
                status = "okay";
            };
        };
    };
};
```

### 12.1 Understand the overlay

-   `/dts-v1/;` identifies the DTS format version.
-   `/plugin/;` marks the file as an overlay.
-   `fragment@0` defines an overlay fragment.
-   `target-path = "/axi"` identifies the target node.
-   `__overlay__` contains the new node or changes to apply.
-   The SmartTimer node is added under `/axi`.

### 12.2 Compile the overlay

``` bash
dtc -I dts -O dtb \
    -o binfiles/overlay-smarttimer.dtbo \
    dts/overlay-smarttimer.dts
```

### 12.3 Apply the overlay to the base DTB

``` bash
fdtoverlay \
    -i binfiles/zynq-zed.dtb \
    -o binfiles/zynq-zed-smarttimer.dtb \
    binfiles/overlay-smarttimer.dtbo
```

Meaning:

-   `-i`: input/base DTB.
-   `-o`: output DTB after applying the overlay.
-   Final argument: overlay DTBO.

### 12.4 Boot with the modified DTB

In the lecture's Renode workflow, the simulation script is configured to
use the new DTB:

``` text
binfiles/zynq-zed-smarttimer.dtb
```

The lecture reuses the previous kernel. The simulated MMIO window
remains mapped by the Renode platform description at `0x70000000`.

**Important:** the DTB does not create the hardware. The actual hardware
or simulation platform must implement and map the peripheral at the
address described in the DTB.

------------------------------------------------------------------------

## 13. Verify the live Device Tree in Linux

After booting with the modified DTB, inspect the live Device Tree.

``` bash
ls -R /proc/device-tree/axi/
```

Inspect the compatible string:

``` bash
hexdump -C \
  /proc/device-tree/axi/smart-timer@70000000/compatible
```

Inspect the register property:

``` bash
hexdump -C \
  /proc/device-tree/axi/smart-timer@70000000/reg
```

Another common view of the live tree is:

``` bash
ls /sys/firmware/devicetree/base/
```

### 13.1 Why use `hexdump`?

Device Tree properties are not necessarily stored as ordinary text
files. A string property may contain a terminating NUL byte, and a `reg`
property is encoded as binary cells. `hexdump` lets you inspect the raw
bytes.

### 13.2 What should verification establish?

1.  The node is present.
2.  It is under the expected parent bus.
3.  The compatible property contains the expected string.
4.  The register property encodes the expected address and size.

**Caution:** the kernel trusts the supplied Device Tree description. A
node appearing in `/proc/device-tree` does not prove that physical
hardware exists at that address. The hardware description must match the
actual design.

------------------------------------------------------------------------

## 14. What is a platform device?

A platform device is commonly used for a memory-mapped device that is
part of the SoC or board and is not discovered through an enumerating
bus such as PCI.

The Device Tree describes the platform device and its resources. A
platform driver declares which devices it supports.

The kernel connects the device and driver when the matching information
agrees.

## 15. The `compatible` matching mechanism

The lecture's SmartTimer driver uses an OF (Open Firmware / Device Tree)
match table.

``` c
static const struct of_device_id smarttimer_of_match[] = {
    { .compatible = "acme,smart-timer-v1" },
    { /* sentinel */ }
};

MODULE_DEVICE_TABLE(of, smarttimer_of_match);
```

### 15.1 What does the match table do?

-   The table lists compatible strings supported by the driver.
-   The kernel compares these strings with the `compatible` property in
    Device Tree nodes.
-   If a match is found, the driver can be associated with the device.

### 15.2 Why is the sentinel entry present?

The final empty entry marks the end of the table.

### 15.3 Why is `MODULE_DEVICE_TABLE` used?

It exposes the device match information in the module metadata so that
module-loading infrastructure can identify supported devices and support
automatic module loading.

**Critical rule:** the compatible string in the driver must match the
compatible string in the DTS.

------------------------------------------------------------------------

## 16. Driver probe function

When a driver is matched to a device, the kernel calls the driver's
`probe()` function to initialize that device.

Lecture skeleton:

``` c
static int smarttimer_probe(struct platform_device *pdev)
{
    struct resource *res =
        platform_get_resource(pdev, IORESOURCE_MEM, 0);

    void __iomem *base =
        devm_ioremap_resource(&pdev->dev, res);

    if (IS_ERR(base))
        return PTR_ERR(base);

    /* create sysfs, etc. */

    return 0;
}
```

### 16.1 Understand each function

#### `platform_get_resource()`

``` c
platform_get_resource(pdev, IORESOURCE_MEM, 0);
```

Obtains the first memory resource associated with the platform device.

The resource originates from the hardware description and
platform-device setup. It contains the register region's address and
size.

#### `devm_ioremap_resource()`

``` c
devm_ioremap_resource(&pdev->dev, res);
```

Requests and maps the memory resource so that the driver can access
memory-mapped I/O registers through an I/O memory pointer.

The `devm_` form is device-managed: the kernel manages the resource's
lifetime with the device.

#### `IS_ERR()`

``` c
if (IS_ERR(base))
```

Checks whether the returned pointer represents an error.

#### `PTR_ERR()`

``` c
return PTR_ERR(base);
```

Extracts and returns the error code.

#### `__iomem`

A kernel annotation used for pointers to I/O memory. It is not an
ordinary pointer to normal RAM.

### 16.2 Why is this better than hard-coding an address?

The driver does not need to contain a board-specific constant such as:

``` c
#define SMARTTIMER_BASE 0x70000000
```

Instead, it obtains the resource from the platform device. The same
driver can work with a compatible peripheral at a different address,
provided the hardware interface and driver assumptions remain valid.

------------------------------------------------------------------------

## 17. `insmod` versus `modprobe`

  -----------------------------------------------------------------------
  Command                             Meaning
  ----------------------------------- -----------------------------------
  `insmod module.ko`                  Inserts a specified module file

  `modprobe module_name`              Loads a module by name using module
                                      information and can handle
                                      dependencies
  -----------------------------------------------------------------------

In the lecture's earlier experiment, the module was loaded with a
physical address parameter. In the Device Tree approach, the driver can
discover the matching device through its compatible table and obtain the
address through the platform resource API.

The lecture demonstrates using `modprobe` to load the module and
establish the association.

### 17.1 Automatic loading

The lecture also explains that manual `modprobe` is not always required.
When the system is configured correctly, the kernel's device and module
infrastructure can match devices with available drivers and load the
required modules automatically.

For automatic loading to work, the driver must be built and installed
correctly, its device-match information must be available, and the
relevant userspace/module-loading configuration must be present.

------------------------------------------------------------------------

## 18. What happens after the driver binds?

The lecture mentions the platform-driver interface and the possibility
of exposing a user-space interface, such as sysfs.

A simplified conceptual flow is:

``` text
Device Tree node
      |
      v
compatible string
      |
      v
Driver match table
      |
      v
Kernel matches device and driver
      |
      v
probe() is called
      |
      v
Driver obtains and maps resources
      |
      v
Driver initializes the peripheral
      |
      v
Optional user-space interface (for example, sysfs)
```

The lecture also mentions the uevent mechanism. Kernel device events can
inform user space that a device has appeared or changed, and userspace
device-management tools can participate in module loading and device
setup.

### 18.1 Driver-binding sequence at a glance

```mermaid
sequenceDiagram
    participant DT as Device Tree
    participant K as Linux device core
    participant D as Platform driver
    participant HW as MMIO peripheral
    DT->>K: Node with compatible and reg
    K->>D: Match compatible string
    K->>D: Call probe(pdev)
    D->>K: Request memory resource
    K-->>D: Resource address and size
    D->>K: Map resource for I/O access
    K-->>D: __iomem mapping
    D->>HW: Register reads/writes
```

This sequence explains the relationship between the Device Tree, Linux device core, platform driver and memory-mapped hardware. It does not specify AXI channel timing.

------------------------------------------------------------------------

## 19. Older board-specific method

Before Device Tree became the common approach on many embedded
platforms, board-specific C code could register platform devices and
their resources.

Simplified lecture example:

``` c
static struct resource st_res[] = {
    {
        .start = 0x70000000,
        .end = 0x70000fff,
        .flags = IORESOURCE_MEM
    },
};

static struct platform_device st_dev = {
    .name = "smarttimer",
    .id = 0,
    .num_resources = ARRAY_SIZE(st_res),
    .resource = st_res,
    .dev = { .platform_data = NULL },
};
```

The board initialization code registers the device:

``` c
static void __init zedboard_init(void)
{
    platform_device_register(&st_dev);
}
```

### 19.1 Advantages and disadvantages

**Advantage** - Can be straightforward for one fixed board.

**Disadvantages** - Hardware changes may require kernel rebuilds. -
Board-specific setup can duplicate logic. - It is less portable across
boards. - Hardware information is embedded in C code.

### 19.2 Device Tree versus board files

  -----------------------------------------------------------------------
  Device Tree                         Older board files
  ----------------------------------- -----------------------------------
  Hardware description is data        Hardware description is C code

  Passed to the kernel at boot        Compiled into board-specific kernel
                                      code

  Reusable drivers across compatible  Board-specific registration code
  devices                             

  Often avoids kernel rebuild for     Changes can require rebuilding the
  resource/address changes            kernel
  -----------------------------------------------------------------------

Some legacy systems still use board files, but the lecture emphasizes
using Device Tree where possible.

------------------------------------------------------------------------

## 20. What about x86?

The lecture contrasts embedded Device Tree systems with typical x86
systems.

### 20.1 PCI / PCIe

PCI devices can be enumerated. Devices identify themselves through
vendor and device identifiers (VID:DID).

### 20.2 ACPI

ACPI firmware tables describe platform information and devices that are
not discovered through self-enumerating buses.

### 20.3 General comparison

  -----------------------------------------------------------------------
  Embedded ARM/RISC-V systems         Typical x86 systems
  ----------------------------------- -----------------------------------
  Device Tree is common               ACPI is common

  Many SoC peripherals are not        PCI/PCIe devices can be enumerated
  self-enumerating                    

  DT describes devices and resources  ACPI and PCI provide
                                      hardware/resource information
  -----------------------------------------------------------------------

The goal is similar: let the kernel learn which devices exist and what
resources they use without hard-coding all board details into drivers.

------------------------------------------------------------------------

## 21. End-to-end workflow from hardware to Linux driver

For a memory-mapped FPGA peripheral, the conceptual process is:

``` text
1. Design peripheral in RTL
          |
          v
2. Integrate it into the FPGA system
          |
          v
3. Assign an address in the hardware address map
          |
          v
4. Generate the FPGA bitstream
          |
          v
5. Describe the peripheral in Device Tree
          |
          v
6. Boot Linux with the matching DTB
          |
          v
7. Verify the node in the live Device Tree
          |
          v
8. Write/build a platform driver
          |
          v
9. Match the compatible string
          |
          v
10. Obtain and map the memory resource in probe()
          |
          v
11. Initialize and control the peripheral
          |
          v
12. Expose a suitable user-space interface
```

### 21.0 Hardware-to-driver implementation flow

```mermaid
flowchart TD
    A[RTL peripheral] --> B[Integrate into FPGA system]
    B --> C[Assign and verify AXI address range]
    C --> D[Generate bitstream]
    D --> E[Describe peripheral in DTS]
    E --> F[Compile DTS or overlay to DTB]
    F --> G[Boot Linux with matching DTB]
    G --> H[Verify live Device Tree node]
    H --> I[Match platform driver]
    I --> J[Probe and map MMIO resource]
    J --> K[Expose controlled user-space interface]
```

### 21.1 The three descriptions must agree

For a memory-mapped peripheral, check consistency between:

1.  **FPGA hardware design:** actual peripheral and address mapping.
2.  **Device Tree:** compatible string, address, size, interrupt and bus
    placement.
3.  **Linux driver:** compatible match table and register
    layout/behavior expected by the driver.

A correct Device Tree cannot compensate for incorrect hardware mapping.
A matching compatible string cannot make an incompatible register
interface work.

------------------------------------------------------------------------

## 22. Applying the concepts to a PYNQ-Z2 4-bit counter

This section is an application exercise, not a claim that the lecture's
SmartTimer node is already present in your PYNQ-Z2 design.

Suppose you have a 4-bit counter implemented in FPGA fabric and
connected to the processor through an AXI memory-mapped interface.

The Linux-side plan would be:

1.  Confirm the counter is integrated into the AXI system.
2.  Confirm the actual assigned AXI base address and address range in
    the Vivado design.
3.  Define the counter's register map.
4.  Add a Device Tree node under the correct bus in the board's actual
    Device Tree.
5.  Use a `compatible` string that identifies your counter hardware.
6.  Write a platform driver with the same compatible string.
7.  In `probe()`, obtain the memory resource and map it.
8.  Implement safe register reads/writes according to the actual
    register map.
9.  Expose a suitable interface to user space.
10. Test from Linux and compare the observed behavior with the RTL
    simulation.

### 22.1 Illustrative register map --- example only

A simple possible register map might be:

    Offset Register   Example purpose
  -------- ---------- ---------------------------
    `0x00` CONTROL    Enable/reset control bits
    `0x04` COUNT      Current 4-bit count
    `0x08` STATUS     Ready or status flags

This is only a suggested design exercise. It is **not** specified by the
lecture and must not be treated as your actual peripheral register map.
The register offsets and bit meanings must be implemented in your RTL
and confirmed in your hardware design.

### 22.2 Illustrative Device Tree node --- do not copy until verified

``` dts
counter@ACTUAL_BASE_ADDRESS {
    compatible = "your-vendor,fpga-counter-4bit";
    reg = <ACTUAL_BASE_ADDRESS ACTUAL_REGION_SIZE>;
    status = "okay";
};
```

Replace the placeholders with values from your actual hardware design.
The node must be placed under the correct bus and must follow that bus's
cell definitions and address translation rules.

### 22.3 Important PYNQ-Z2 warning

The lecture's SmartTimer example uses `0x70000000` and
`acme,smart-timer-v1` in a Zynq/ZedBoard Renode demonstration. These
values are **not** automatically valid for your PYNQ-Z2 counter.

Do not copy the lecture's address or compatible string into your project
unless your own hardware design genuinely uses those exact values and
interface.

------------------------------------------------------------------------

## 23. Common Device Tree mistakes

  -----------------------------------------------------------------------
  Mistake                             Likely consequence
  ----------------------------------- -----------------------------------
  `compatible` string mismatch        Driver does not bind

  Incorrect `reg` address             Driver maps the wrong region or
                                      fails

  Incorrect resource size             Mapping/access problems

  Wrong parent bus                    Address interpreted incorrectly

  Incorrect `#address-cells` or       `reg` parsed incorrectly
  `#size-cells` assumptions           

  Incorrect or missing interrupt      Interrupt setup fails or behaves
  description                         incorrectly

  Node is disabled                    Device may not be instantiated for
                                      normal use

  DTB does not match actual hardware  Kernel trusts incorrect hardware
                                      information

  Overlay targets the wrong path      Overlay does not modify the
                                      intended node
  -----------------------------------------------------------------------

## 24. Common driver mistakes

1.  Using a different compatible string in the driver and DTS.
2.  Hard-coding the physical address instead of obtaining the platform
    resource.
3.  Ignoring errors returned by resource-mapping functions.
4.  Treating an `__iomem` pointer as ordinary RAM.
5.  Accessing register offsets that do not match the RTL register map.
6.  Forgetting to register or install the module correctly.
7.  Assuming that loading a module proves the hardware is functioning.

## 25. Debugging checklist

### Device Tree checks

``` bash
# Inspect the live tree
ls -R /proc/device-tree/

# Inspect the relevant bus
ls -R /proc/device-tree/axi/

# Inspect the compatible property
hexdump -C /proc/device-tree/axi/DEVICE_NODE/compatible

# Inspect the reg property
hexdump -C /proc/device-tree/axi/DEVICE_NODE/reg
```

Replace `DEVICE_NODE` with the real node directory.

### Module checks

``` bash
# List loaded modules
lsmod

# Load a module by name
sudo modprobe MODULE_NAME

# Remove a module by name
sudo modprobe -r MODULE_NAME

# Inspect kernel messages
dmesg | tail -n 50
```

### Device and sysfs checks

``` bash
# Inspect platform devices
ls /sys/bus/platform/devices/

# Inspect platform drivers
ls /sys/bus/platform/drivers/

# Inspect a driver's binding directory
ls -l /sys/bus/platform/drivers/DRIVER_NAME/
```

The exact paths and entries depend on the device, kernel configuration,
and driver.

------------------------------------------------------------------------

## 26. Device Tree commands

``` bash
# Show DTC help
dtc -h

# Decompile DTB to DTS
dtc -I dtb -O dts -o board.dts board.dtb

# Compile DTS to DTB
dtc -I dts -O dtb -o board.dtb board.dts

# Compile an overlay
dtc -I dts -O dtb -o overlay.dtbo overlay.dts

# Apply an overlay to a base DTB
fdtoverlay -i base.dtb -o updated.dtb overlay.dtbo

# Inspect live Device Tree
ls -R /proc/device-tree/

# Inspect firmware Device Tree base
ls /sys/firmware/devicetree/base/
```

## 27. Kernel module and platform commands

``` bash
# Insert a module file
sudo insmod module.ko

# Load a module by module name
sudo modprobe module_name

# Remove a module by module name
sudo modprobe -r module_name

# List loaded modules
lsmod

# View recent kernel messages
dmesg | tail -n 50

# List platform devices
ls /sys/bus/platform/devices/

# List platform drivers
ls /sys/bus/platform/drivers/
```

------------------------------------------------------------------------

## 28. Very short questions (1--2 marks)

1.  What is Device Tree?
2.  Expand DTS, DTB, DTBO, and DTC.
3.  What is the purpose of the `compatible` property?
4.  What information is stored in the `reg` property?
5.  What is the purpose of the `status` property?
6.  What does `interrupts` describe?
7.  What is a Device Tree node?
8.  What is a Device Tree property?
9.  What is the role of the bootloader in passing the DTB?
10. What is the purpose of `#address-cells`?
11. What is the purpose of `#size-cells`?
12. What does `ranges` describe?
13. What is a platform device?
14. What is a platform driver?
15. What is the purpose of `probe()`?
16. What does `platform_get_resource()` return?
17. What does `devm_ioremap_resource()` do?
18. What is the purpose of `MODULE_DEVICE_TABLE()`?
19. What is the difference between `insmod` and `modprobe`?
20. What is ACPI?

## 29. Short-answer questions (3--5 marks)

1.  Explain why Device Tree is needed in embedded Linux.
2.  Differentiate between DTS and DTB.
3.  Explain the boot flow involving the bootloader, DTB, and Linux
    kernel.
4.  Explain the roles of `compatible`, `reg`, and `status`.
5.  Explain the significance of `#address-cells`, `#size-cells`, and
    `ranges`.
6.  Describe how to decompile a DTB into a DTS file.
7.  Explain how a Device Tree overlay is compiled and applied.
8.  Explain how to verify a Device Tree node from Linux user space.
9.  Explain how the kernel matches a Device Tree node with a platform
    driver.
10. Explain the purpose of the platform driver's `probe()` function.
11. Compare Device Tree with older board-specific C files.
12. Explain why Device Tree is common on embedded ARM systems while
    ACPI/PCI are common on typical x86 systems.
13. Explain why a driver should obtain its resource through
    `platform_get_resource()` rather than hard-coding an address.
14. Explain the purpose of the uevent mechanism as discussed in the
    lecture.

## 30. Long-answer questions (8--10 marks)

1.  **Explain the complete Device Tree mechanism in embedded Linux.**
    Include DTS, DTB, bootloader, kernel parsing, device creation,
    driver matching, and probe.
2.  **Describe the SmartTimer example from the lecture.** Include the
    Device Tree node, compatible string, register address, size, overlay
    creation, compilation, application, and Linux verification.
3.  **Explain platform driver binding in detail.** Discuss
    `of_device_id`, `MODULE_DEVICE_TABLE`, `platform_get_resource`,
    `devm_ioremap_resource`, `IS_ERR`, and `PTR_ERR`.
4.  **Compare Device Tree and the older board-file approach.** Discuss
    portability, code duplication, kernel rebuilds, and driver reuse.
5.  **Explain how an FPGA peripheral can be made accessible to Linux.**
    Trace the process from RTL and AXI integration through address
    mapping, Device Tree, platform driver, and user-space access.

------------------------------------------------------------------------

## 31. Code and numerical questions

### Question 1

Given:

``` dts
reg = <0x70000000 0x1000>;
```

Find the base address and region size.

**Answer:**

-   Base address = `0x70000000`
-   Size = `0x1000` bytes = 4096 bytes = 4 KiB

### Question 2

Given:

``` dts
compatible = "acme,smart-timer-v1";
```

What must the driver contain for a match?

**Answer:** An entry with the same string in its `struct of_device_id`
match table, and the table must be made available through the
appropriate module device-table declaration.

### Question 3

Find the mistake:

DTS:

``` dts
compatible = "acme,smart-timer-v1";
```

Driver:

``` c
{ .compatible = "acme,smarttimer-v1" },
```

**Answer:** The strings differ (`smart-timer` versus `smarttimer`). The
kernel will not match these entries as the same compatible identifier.

### Question 4

Why is this code used?

``` c
if (IS_ERR(base))
    return PTR_ERR(base);
```

**Answer:** It checks whether the mapping operation returned an error
pointer and, if so, returns the corresponding error code.

### Question 5

Why should the node be placed under the correct bus?

**Answer:** The parent bus determines how child addresses and sizes are
interpreted. An incorrect parent can cause incorrect resource
translation.

------------------------------------------------------------------------

## 32. Lab 1: Inspect an existing Device Tree

**Goal:** Learn to read a real board's live Device Tree.

Tasks:

1.  Boot the target Linux system.
2.  Run `ls /proc/device-tree/`.
3.  Identify `/chosen`, `/aliases`, `/memory`, `/cpus`, and available
    bus nodes.
4.  Inspect a peripheral node.
5.  Read its `compatible`, `reg`, and `status` properties.
6.  Write down what each property means.

Deliverable: a short report containing the node path, compatible string,
address, size, and status.

## 33. Lab 2: Decompile a DTB

**Goal:** Convert a binary Device Tree into an editable source file.

Tasks:

1.  Locate the board DTB.
2.  Run `dtc -I dtb -O dts`.
3.  Open the generated DTS.
4.  Locate the AXI bus node or the corresponding bus on your board.
5.  Identify `#address-cells`, `#size-cells`, and `ranges`.
6.  Explain how these properties affect child `reg` entries.

Deliverable: the decompiled DTS and notes about its hierarchy.

## 34. Lab 3: Add a peripheral node

**Goal:** Add a node for a memory-mapped peripheral.

Tasks:

1.  Confirm the peripheral's actual base address and size.
2.  Confirm the correct parent bus.
3.  Add a node with a suitable compatible string.
4.  Set `reg` and `status`.
5.  Compile the DTS.
6.  Boot using the modified DTB.
7.  Verify the node under `/proc/device-tree/`.

Deliverable: the edited DTS, compiled DTB, and verification output.

## 35. Lab 4: Create and apply an overlay

**Goal:** Learn the overlay workflow.

Tasks:

1.  Create an overlay DTS.
2.  Set the correct `target-path`.
3.  Add a peripheral node under `__overlay__`.
4.  Compile the overlay to DTBO.
5.  Apply it to the base DTB using `fdtoverlay`.
6.  Inspect or boot the resulting DTB.
7.  Verify the new node.

Deliverable: overlay DTS, DTBO, updated DTB, and verification output.

## 36. Lab 5: Understand platform driver matching

**Goal:** Trace the match between a Device Tree node and a driver.

Tasks:

1.  Read the `compatible` string from the live Device Tree.
2.  Find the corresponding driver's `of_device_id` table.
3.  Compare the strings exactly.
4.  Locate the driver's `probe()` function.
5.  Identify the resource acquisition and mapping calls.
6.  Inspect kernel messages after the driver is loaded.

Deliverable: a flow diagram from Device Tree node to driver probe.

## 37. Lab 6: PYNQ-Z2 FPGA counter --- extension exercise

**Goal:** Extend the concepts to your own FPGA peripheral.

Tasks:

1.  Simulate the 4-bit counter RTL.
2.  Integrate the counter into the FPGA design.
3.  Confirm its AXI interface and address assignment.
4.  Define a register map in the RTL/design documentation.
5.  Generate and load the FPGA bitstream.
6.  Identify the correct Device Tree location and bus cell format.
7.  Add a node using your own compatible string.
8.  Verify the node in Linux.
9.  Write a platform driver that matches the node.
10. Map the resource and implement register access.
11. Expose a controlled interface to user space.
12. Test enable, reset, and count behavior.

**Do not use the lecture's SmartTimer address or compatible string
blindly.** Your Device Tree must describe your actual FPGA design.

------------------------------------------------------------------------

## 38. Conceptual viva

1.  Why can't a generic Linux driver always assume a peripheral's
    physical address?
2.  Why is Device Tree called declarative?
3.  What is the difference between a node and a property?
4.  Why does the kernel need the Device Tree before normal device-driver
    initialization?
5.  Can two different boards use the same driver?
6.  Can a wrong Device Tree still be parsed by the kernel?
7.  Does adding a Device Tree node create the physical hardware?
8.  Why is the compatible string important?
9.  What happens if the compatible strings do not match?
10. Why does the driver use a resource API?
11. What is the difference between an address and a size in `reg`?
12. Why are bus address-cell definitions important?
13. What is the role of a Device Tree overlay?
14. Why are platform devices commonly used for SoC peripherals?
15. What does `probe()` do?

## 39. Practical viva

1.  Show how you would decompile a DTB.
2.  Show how you would compile a DTS.
3.  Show how you would compile a DTBO.
4.  Show how you would apply an overlay.
5.  Show how you would verify a node in Linux.
6.  Show how you would inspect a compatible string.
7.  Explain how you would debug a driver that does not bind.
8.  Explain how you would verify that the driver's address matches the
    FPGA address map.
9.  Explain how you would check kernel logs after loading a driver.
10. Explain the steps needed to control an FPGA counter from Linux.

------------------------------------------------------------------------

Try answering these before checking your notes.

1.  Which format is passed to the kernel: DTS or DTB?
2.  Which property is used for driver matching?
3.  In the lecture's SmartTimer example, what is the base address?
4.  What is the size of the SmartTimer region?
5.  Which tool compiles DTS into DTB?
6.  Which utility applies a DTBO to a base DTB?
7.  Which directory exposes the live Device Tree in Linux?
8.  Which function obtains a platform device's memory resource?
9.  Which function maps the resource for I/O access?
10. What is the purpose of `probe()`?

### Answer key

1.  DTB.
2.  `compatible`.
3.  `0x70000000`.
4.  `0x1000` bytes, or 4 KiB.
5.  DTC (`dtc`).
6.  `fdtoverlay`.
7.  `/proc/device-tree/` (also commonly available at
    `/sys/firmware/devicetree/base/`).
8.  `platform_get_resource()`.
9.  `devm_ioremap_resource()`.
10. It initializes a device after the kernel has matched the device with
    the driver.

------------------------------------------------------------------------

## 40. Ten points to remember

1.  Device Tree describes hardware as data; it is not a driver.
2.  DTS is human-readable; DTB is the compiled binary passed to the
    kernel.
3.  DTC converts between DTS and DTB.
4.  The bootloader loads the kernel and provides the DTB.
5.  `compatible` identifies the hardware interface for driver matching.
6.  `reg` describes a resource address and size, interpreted using the
    parent bus's cell definitions.
7.  A DTBO can extend or modify a base DTB.
8.  A platform driver's `probe()` function initializes a matched device.
9.  `platform_get_resource()` and `devm_ioremap_resource()` avoid
    hard-coding a board-specific MMIO address in the driver.
10. The Device Tree must accurately describe the real hardware; it does
    not create or verify the hardware.

## 41. One-minute explanation

Device Tree is a declarative description of the hardware in an embedded
Linux system. The board's DTS is compiled into a DTB, which the
bootloader passes to the Linux kernel. The kernel reads the tree to
identify devices and their resources. A platform driver contains a
compatible match table. When the compatible string in the Device Tree
matches the driver's table, the kernel associates the driver with the
device and calls its `probe()` function. The driver obtains the memory
resource using `platform_get_resource()` and maps it using
`devm_ioremap_resource()`. This separates board-specific hardware
information from reusable driver code.

------------------------------------------------------------------------

## Source coverage and boundaries

These notes combine the Week 5 lecture transcript and slide deck:

- **Slides 1–3:** objectives, recap of the Renode SmartTimer MMIO experiment, and motivation for Device Tree.
- **Slides 4–6:** older board-specific C registration, Device Tree approach, and comparison with ACPI/PCI.
- **Slides 7–9:** Device Tree nodes/properties, decompiling the original DTB, and adding the SmartTimer node.
- **Slides 10–12:** overlay DTS, compiling/applying the overlay, and booting Renode with the modified DTB.
- **Slides 13–14:** verifying the live Device Tree and matching a platform driver.
- **Lecture transcript:** explains why Device Tree is declarative, how the kernel uses `compatible`, how resources are obtained by a platform driver, and how the SmartTimer driver is loaded and checked through sysfs and the Renode monitor.

**Source limitations and practical boundaries:**

- The SmartTimer address `0x70000000`, size `0x1000`, and compatible string `acme,smart-timer-v1` belong to the lecture's Zynq/ZedBoard Renode example. They are not universal addresses or identifiers.
- The lecture introduces platform-driver binding and demonstrates an existing SmartTimer platform module; it does not provide a complete production driver implementation for an arbitrary FPGA peripheral.
- The PYNQ-Z2 counter section is a **Practical interpretation** that applies the lecture's concepts to a separate project. Its sample register map and compatible string are illustrative, not source-provided hardware specifications.
- The Mermaid diagrams are explanatory system-flow diagrams. They are not AXI/AMBA cycle waveforms and do not claim bus timing details that the supplied Week 5 material does not specify.
- A Device Tree node does not create hardware or verify that hardware exists. Always verify the actual FPGA address map, bus hierarchy, register layout, interrupt wiring and kernel version before using a DTB or driver on a physical board.
