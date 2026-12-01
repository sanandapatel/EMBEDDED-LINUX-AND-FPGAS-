# Week 7 — Hardware Co-Simulation: Verilator + Renode Integration

## Detailed exam notes with theory, architecture, practical workflow, calculations, debugging and revision questions

**Source basis:** `ELFPGA7.pdf` (83-page lecture transcript, Lectures 1–5) and `07-fir-cosimulation.pdf` (31-slide deck, *Hardware Co-Simulation — Verilator + Renode Integration*). These notes follow the lecture's terminology, SmartTimer and FIR examples, register map, Q15 representation, and demonstration sequence. Explanatory calculations and implementation guidance are identified as **Practical interpretation** where they go beyond the slide wording.

**Main theme:** Hardware co-simulation connects a system-level emulation in Renode with a cycle-accurate simulation of synthesizable Verilog RTL compiled by Verilator. This allows bare-metal software and Linux drivers to interact with the same RTL that is intended for FPGA implementation, before the hardware is deployed on a board.

------------------------------------------------------------------------

## 1. Learning objectives

By the end of this chapter, you should be able to:

1. Explain hardware co-simulation and distinguish it from pure system emulation and standalone RTL simulation.
2. Explain why hardware and software teams use co-simulation to work in parallel.
3. Describe how Verilator converts Verilog RTL into generated C++ code and how a wrapper and shared library connect it to Renode.
4. Explain the role of the Renode CPU, system bus, memory, peripherals and Verilator co-simulation interface.
5. Distinguish Renode virtual time, Verilator simulation cycles and real wall-clock time.
6. Explain why bus transactions are the synchronization point between the two simulation environments.
7. Describe the three-step SmartTimer demonstration: standalone RTL validation, bare-metal software and Renode co-simulation.
8. Explain FIR filtering, taps, coefficients, sample history, zero-padding and moving-average behaviour.
9. Convert Q15 values between hexadecimal, signed integer and decimal fractional representations.
10. Explain Q15 addition and multiplication, including the Q30 intermediate product and rescaling.
11. Read the FIR memory map and interpret the CTRL, STATUS, LEN, COEFF, DATA_IN and DATA_OUT registers.
12. Explain W1P and W1C register semantics and the FIR processing state machine.
13. Trace a Linux sysfs vector transfer from a user command to MMIO writes and back to output samples.
14. Explain how Verilator traces, VCD files, Renode monitor output and Linux `dmesg` help debug the complete system.
15. Discuss the performance trade-off between pure emulation and co-simulation.

## 2. What is hardware co-simulation?

Hardware co-simulation is a method in which a **simulation of the hardware RTL** runs alongside a **system-level emulation of the processor and platform**.

In this lecture:

- **Renode** emulates the processor-based system: CPU, memory, bus and other peripherals.
- **Verilator** simulates the synthesizable Verilog RTL of a custom peripheral.
- The generated Verilator model is compiled into C++ code and a shared library.
- Renode communicates with that library when software accesses the co-simulated peripheral through the bus.

The peripheral is not a physical FPGA device during this stage. It is the actual RTL design being simulated, integrated into an emulated computer system.

### 2.1 Three concepts that must not be confused

| Approach | What is being run? | Main purpose |
|---|---|---|
| Pure system emulation | A software model or stub of the peripheral inside Renode | Fast system-level software testing |
| Standalone RTL simulation | Verilog RTL in a hardware simulator such as Verilator | Validate the hardware logic itself |
| Hardware co-simulation | Renode system emulation connected to the Verilator RTL simulation | Test software against the actual RTL behaviour |

### 2.2 Pure emulation

In pure emulation, a peripheral is represented by a software model or stub. For example, a Renode peripheral model may implement the behaviour of a SmartTimer using software code.

Advantages:

- Fast execution.
- Relatively easy to set up.
- Useful for early software development.

Limitation:

The stub is a separate implementation from the Verilog RTL. If the RTL contains a bug, the software stub may not contain the same bug. The two implementations can behave differently.

### 2.3 Standalone RTL simulation

In standalone RTL simulation, the Verilog design is simulated directly.

Advantages:

- Exercises the actual RTL.
- Helps verify register behaviour and hardware logic.
- Can use testbenches and signal-level traces.

Limitation:

A standalone RTL testbench does not automatically provide a complete emulated ARM system running the target bare-metal program or Linux kernel.

### 2.4 Co-simulation

Co-simulation combines both environments:

- Renode provides the emulated processor and system.
- Verilator provides the RTL behaviour of the custom peripheral.
- The emulated CPU executes software that accesses the peripheral.
- Those bus accesses activate the Verilator model.

The important benefit is that the software interacts with the RTL itself rather than a separately written dummy model.

**Exam point:** Co-simulation is not the same as running the RTL on a physical FPGA. The RTL is simulated, while the processor-based platform is emulated.

------------------------------------------------------------------------

## 3. Why do we need co-simulation?

The lecture identifies a development bottleneck between hardware and software teams.

### 3.1 Traditional hardware/software development flow

A traditional sequence may look like this:

```text
Hardware team                         Software team
-------------                         -------------
Design RTL                            Wait for hardware
     |                                      |
Simulate and debug RTL                 Wait for stable register map
     |                                      |
Synthesize RTL                         Write driver
     |                                      |
Program FPGA                           Wait for board availability
     |                                      |
Hardware debugging  <-------------->  Driver debugging
```

The software team may have to wait until the hardware is sufficiently complete. Driver development and debugging on the real board may also be delayed by synthesis, implementation and hardware bring-up.

### 3.2 Co-simulation development flow

```text
Hardware team                         Software team
-------------                         -------------
Design RTL                            Study register specification
     |                                      |
Validate RTL with Verilator            Write bare-metal code / Linux driver
     |                                      |
Expose RTL to Renode                   Test software in Renode
     |                                      |
          Both teams validate together
                       |
                       v
              FPGA deployment
```

The hardware team can continue RTL development while the software team starts writing and testing software against the register interface.

### 3.3 Main benefits

1. **Parallel development:** hardware and software work can progress at the same time.
2. **Earlier bug detection:** register and driver problems can be found before FPGA deployment.
3. **Same RTL:** software can interact with the RTL intended for synthesis instead of a separately written stub.
4. **Repeatability:** deterministic simulation makes it possible to reproduce a failure.
5. **Full-stack debugging:** Linux logs, bus transactions and RTL traces can be inspected together.

**Practical interpretation:** Co-simulation reduces integration risk, but it does not eliminate the need for FPGA testing. Synthesis, timing, physical interfaces and board-level behaviour still need validation.

------------------------------------------------------------------------

## 4. Verilator: converting Verilog into C++

Verilator is the RTL simulator used in the lecture. Its important characteristic in this workflow is that it translates supported Verilog RTL into generated C++ code.

### 4.1 Basic conversion flow

```text
Verilog RTL (.v)
       |
       | Verilator
       v
Generated C++ model
       |
       | C++ wrapper / simulation driver
       v
Compiled object code
       |
       | Shared-library build
       v
libVtop.so
       |
       v
Renode loads it as a co-simulated peripheral
```

The slide illustrates the flow with:

```bash
verilator --cc --exe wrapper.cpp
```

This is a schematic illustration of the Verilator flow. A real build also supplies the relevant RTL source files, top module, include paths, build options and wrapper sources.

### 4.2 What happens to `always` blocks?

Consider a simple sequential RTL fragment:

```verilog
always @(posedge clk) begin
    count <= count + 1;
end
```

The RTL describes behaviour that occurs at a rising clock edge.

Verilator translates the design into generated C++ functions and data structures that evaluate the RTL model. The wrapper drives the input signals, advances the simulation time/clock and evaluates the generated model.

The generated C++ model represents the RTL's logic and state. It is not a hand-written software reimplementation of the peripheral's functionality.

### 4.3 Why is a wrapper needed?

The wrapper is C++ code that controls the generated model.

Conceptually it must:

1. Instantiate the generated top-level model.
2. Set input signals such as clock, reset and bus signals.
3. Evaluate the model.
4. Advance the simulation clock/time.
5. Make the required model functions available to the integration layer.

The lecture's SmartTimer example includes a wrapper file such as `sim_main.cpp`. The wrapper contains integration boilerplate and connects the RTL model to the Renode interface.

### 4.4 What is a shared library?

The generated model and wrapper can be compiled into a shared object such as:

```text
libVtop.so
```

- `lib` is a common library naming convention.
- `Vtop` is an example name associated with the Verilator top module.
- `.so` means shared object on Linux.

A shared library contains compiled functions that another program can load and call. Renode can load the library and use its exported integration functions to communicate with the RTL model.

### 4.5 Why is this useful?

Instead of rewriting the hardware behaviour in a Renode software stub, the system uses the C++ model generated from the RTL.

**Important distinction:**

- Verilator translates RTL into C++.
- The wrapper controls the generated model.
- The build produces a shared library.
- Renode loads and communicates with the shared library.

------------------------------------------------------------------------

## 5. Renode integration architecture

Renode is the system-level emulation environment in this workflow.

The slide's architecture contains:

- An emulated ARM CPU (the slide shows A9/A53 examples).
- An AXI interconnect/system bus.
- Memory representing system RAM/DDR.
- Other peripherals such as UART and GIC models.
- A timer and FIR peripheral connected through the Verilator interface.
- A Linux guest running on the emulated platform.

### 5.1 Conceptual architecture

```text
                  Renode system emulation
  +---------------------------------------------------+
  |                                                   |
  |       Emulated ARM CPU                            |
  |              |                                    |
  |              v                                    |
  |          AXI interconnect                         |
  |          /     |      \                           |
  |         /      |       \                          |
  |      Memory   UART    Other peripherals           |
  |                         |                         |
  |                         v                         |
  |                 Co-simulated FIR / Timer          |
  |                         |                         |
  +-------------------------|-------------------------+
                            |
                            v
                 Verilator interface
                      libVtop.so
                            |
                            v
                  Generated C++ RTL model
                            |
                            v
                    Verilog peripheral
```

### 5.2 What happens when software accesses the FIR?

Suppose a Linux driver performs an MMIO write to the FIR's input array.

1. The Linux driver writes to the mapped device register.
2. The emulated CPU issues a bus transaction.
3. Renode routes the access to the FIR peripheral's address range.
4. The co-simulation integration calls the relevant Verilator model functions.
5. The RTL model processes the bus access and updates its internal state.
6. Renode receives the result for reads, or completes the write transaction.
7. The Linux driver continues.

This is the bridge between the emulated software environment and the simulated hardware logic.

### 5.3 Why is the CPU not enough by itself?

An operating system runs on a complete system, not merely on a CPU core. It needs:

- Memory to hold the kernel, programs and data.
- A bus/interconnect to access devices.
- A console/UART for messages.
- Timers and interrupt infrastructure.
- Other platform devices needed by the OS.

Renode emulates the system around the CPU so that the guest Linux kernel can boot and execute.

------------------------------------------------------------------------

## 6. Two clock domains and simulation time

This is one of the most important concepts in the lecture.

There are two separate notions of time:

1. **Renode virtual time** — the emulated system's time.
2. **Verilator simulation time** — the cycle-by-cycle time used by the RTL model.

There is also ordinary real-world wall-clock time, which is the time measured by a physical clock outside the simulation.

### 6.1 Renode virtual time

Renode maintains an internal notion of time for the emulated platform.

The emulated operating system needs time for:

- Timer interrupts.
- Scheduling.
- Timeouts.
- Context switching.
- Other time-dependent operating-system functions.

Renode can advance its virtual time independently of how much real-world time has passed.

### 6.2 Verilator simulation time

The RTL model must evaluate sequential logic at clock edges.

For example:

```verilog
always @(posedge clk)
```

means that the relevant logic must be evaluated when the simulated clock rises.

Verilator's model advances through simulation steps under the control of the wrapper/integration.

### 6.3 Wall-clock time

Wall-clock time is the ordinary time measured by a real clock.

The simulation does not need to run at the same speed as real time. A simulated second may take more or less than one real second to execute.

### 6.4 Why are the clocks separate?

Renode is emulating a processor-based system. Verilator is simulating the peripheral RTL.

The two environments have different modelling goals:

- Renode provides functional system-level execution and virtual time.
- Verilator evaluates the RTL cycle by cycle.

The lecture gives an example of an emulated CPU at 100 MHz and a peripheral simulation at 50 MHz. These are example frequencies, not a requirement that every project use those values.

### 6.5 Bus transactions synchronize the environments

The bus provides the interaction point.

```text
Linux / bare-metal software
             |
             v
      Emulated CPU in Renode
             |
             v
       Renode bus access
             |
             v
   Verilator peripheral model
             |
             v
       RTL evaluates cycles
             |
             v
      Read/write result
             |
             v
       Renode continues
```

A Renode MMIO read or write activates the co-simulation interface. The Verilator model advances by the configured number of cycles for that interaction.

When a read requires a result from the peripheral, Renode waits for the response before completing the access.

### 6.6 Why not run the RTL at the full emulated CPU frequency?

If every emulated CPU clock tick caused a full RTL simulation step, the number of Verilator evaluations could become very large.

The lecture explains that the Verilator-side clock can be configured at a lower rate for this type of bus-oriented functional co-simulation. This reduces the amount of RTL simulation work while retaining the intended bus interaction behaviour.

The trade-off is important:

- The goal is correct functional interaction through bus transactions.
- The setup is not necessarily an exact cycle-by-cycle timing model of the complete CPU and peripheral system.
- If exact timing relationships are required, the modelling approach must be chosen accordingly.

### 6.7 Determinism

The lecture emphasises that the two virtual clocks are internal to the simulation environments. Their progress is controlled by the simulation, not by unpredictable wall-clock timing.

This supports repeatable tests: the same software actions and inputs can reproduce the same simulated sequence.

**Exam point:** Renode virtual time and Verilator RTL cycles are different clock domains. Bus transactions are the synchronization/interaction point between them.

------------------------------------------------------------------------

## 7. Demo 1 — SmartTimer with bare-metal software

The first demonstration uses the SmartTimer because it is a simple peripheral and does not require an operating system.

### 7.1 Purpose

The aim is to demonstrate co-simulation with the simplest possible software environment.

The lecture's three steps are:

1. Validate the SmartTimer RTL using standalone Verilator simulation.
2. Develop bare-metal ARM code to configure and use the timer.
3. Run the bare-metal program on the emulated ARM CPU in Renode, with the timer connected to the real RTL model.

### 7.2 Step 1: standalone RTL validation

Before integrating the timer into Renode, validate the RTL independently.

This checks that the hardware logic behaves as expected in its own simulation environment.

### 7.3 Step 2: bare-metal software

The lecture uses a C program such as:

```text
timer_test.c
```

Bare-metal software runs directly on the emulated processor without a full operating system.

It accesses the timer's memory-mapped registers using the known base address and offsets.

A simplified concept is:

```c
#define TIMER_BASE 0x70000000
#define TIMER_CTRL   (*(volatile unsigned int *)(TIMER_BASE + 0x00))
#define TIMER_PERIOD (*(volatile unsigned int *)(TIMER_BASE + 0x04))
```

**Practical interpretation:** this is a simplified illustration of direct MMIO in bare-metal C. The `volatile` qualifier tells the compiler that accesses are observable and must not be treated as ordinary cached program variables. It does not by itself provide all ordering, protection or resource-management guarantees of a Linux driver.

The lecture also uses a UART for printing messages. The UART used for console output is separate from the co-simulated timer in this demonstration.

### 7.4 Step 3: Renode co-simulation

The Renode platform is started with the emulated ARM CPU and the co-simulated timer peripheral.

The timer is no longer just a software stub. The timer's accesses are connected to the Verilator-generated RTL model.

### 7.5 Same register interface

The lecture highlights that the same register offsets are used across the standalone RTL test, bare-metal code and co-simulation.

The slide explicitly gives:

- `0x00` — CTRL
- `0x04` — PERIOD

The exact additional register meanings must be taken from the SmartTimer RTL/register specification.

**Key learning:** if the hardware register interface remains consistent, software written against that interface can be tested first in a standalone or emulated environment and then carried toward FPGA deployment.

------------------------------------------------------------------------

## 8. Introducing the FIR filter

The second demonstration uses a Finite Impulse Response (FIR) filter. It is more complex than the SmartTimer because it processes arrays of samples rather than only a few control registers.

The FIR example introduces:

- Batch processing.
- Arrays of input and output samples.
- Filter coefficients called taps.
- Q15 fixed-point arithmetic.
- Vector-mode data transfer.
- A Linux platform driver with a sysfs interface.
- Renode + Verilator co-simulation.

### 8.1 What is a digital filter?

A digital filter processes a sequence of discrete-time input samples and produces an output sequence.

For example, an input signal may contain rapid variations or noise. A low-pass filter can smooth those variations.

A FIR filter is one common digital filter structure.

### 8.2 What does FIR mean?

FIR stands for **Finite Impulse Response**.

The output is calculated using a finite number of recent input samples and fixed coefficients.

The word *finite* refers to the finite number of input samples used in the filter equation.

### 8.3 FIR equation

For a filter with \(M\) taps:

\[
y[n] = \sum_{k=0}^{M-1} h[k]x[n-k]
\]

Where:

- \(y[n]\) = output sample at time index \(n\).
- \(x[n]\) = input sample at time index \(n\).
- \(h[k]\) = filter coefficient at tap \(k\).
- \(M\) = number of taps.
- \(k\) = tap index.

Expanded for a four-tap filter:

\[
y[n] = h[0]x[n] + h[1]x[n-1]
       + h[2]x[n-2] + h[3]x[n-3]
\]

The output is a weighted sum of the current input and recent previous inputs.

### 8.4 What is a tap?

A tap is one coefficient/input-delay contribution in the FIR equation.

For a four-tap FIR:

- Tap 0 multiplies the current input sample.
- Tap 1 multiplies the previous input sample.
- Tap 2 multiplies the sample before that.
- Tap 3 multiplies the third previous sample.

The coefficient values determine how strongly each sample contributes to the output.

### 8.5 Properties highlighted by the lecture

The slide deck identifies these FIR properties:

- Always stable.
- Linear phase (for appropriate symmetric or antisymmetric coefficient sets).
- Straightforward hardware implementation.

**Practical clarification:** the slide's linear-phase statement is a common FIR advantage when the coefficient sequence has the required symmetry; not every arbitrary FIR coefficient set is automatically linear phase.

------------------------------------------------------------------------

## 9. Four-tap moving-average example

The lecture uses a four-tap moving-average filter.

All four coefficients are set to:

\[
h[0]=h[1]=h[2]=h[3]=0.25
\]

The equation becomes:

\[
y[n] = 0.25x[n] + 0.25x[n-1]
       + 0.25x[n-2] + 0.25x[n-3]
\]

Factor out 0.25:

\[
y[n] = \frac{x[n]+x[n-1]+x[n-2]+x[n-3]}{4}
\]

Therefore, the filter averages the current sample and the previous three samples.

### 9.1 Input sequence

The slide's input is:

\[
x = [4,\ 8,\ 12,\ 16,\ 20]
\]

At the beginning of the sequence, previous samples do not exist. The lecture uses zero-padding:

\[
x[n-k]=0 \quad \text{when } n-k<0
\]

### 9.2 Calculate each output

**Output 0**

Only the first input sample is available:

\[
y[0]=0.25(4+0+0+0)=1
\]

**Output 1**

\[
y[1]=0.25(8+4+0+0)=3
\]

**Output 2**

\[
y[2]=0.25(12+8+4+0)=6
\]

**Output 3**

\[
y[3]=0.25(16+12+8+4)=10
\]

**Output 4**

\[
y[4]=0.25(20+16+12+8)=14
\]

### 9.3 Final result

| Sample index | Input | Calculation | Output |
|---:|---:|---|---:|
| 0 | 4 | (4 + 0 + 0 + 0) / 4 | 1 |
| 1 | 8 | (8 + 4 + 0 + 0) / 4 | 3 |
| 2 | 12 | (12 + 8 + 4 + 0) / 4 | 6 |
| 3 | 16 | (16 + 12 + 8 + 4) / 4 | 10 |
| 4 | 20 | (20 + 16 + 12 + 8) / 4 | 14 |

\[
\boxed{y=[1,\ 3,\ 6,\ 10,\ 14]}
\]

**Exam point:** the first few outputs are affected by zero-padding because the filter does not yet have a full history of previous input samples.

------------------------------------------------------------------------

## 10. Q15 fixed-point number representation

The FIR hardware uses Q15 fixed-point arithmetic for its coefficients and sample representation.

A fixed-point format represents fractional values using integers. It avoids needing a floating-point unit for every arithmetic operation.

### 10.1 Q15 bit layout

The lecture describes Q15 as a 16-bit signed fractional representation:

```text
Bit:    15 | 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0
        -----------------------------------------
        Sign bit       Fractional bits
```

- Bit 15 is the sign bit.
- Bits 14 through 0 represent the fractional portion.
- The signed integer represented by the 16-bit pattern is divided by \(2^{15}\).

### 10.2 Conversion formula

\[
\text{Q15 value} =
\frac{\text{signed 16-bit integer}}{32768}
\]

Since:

\[
2^{15}=32768
\]

To encode a decimal value \(v\):

\[
\text{Q15 integer} \approx v \times 32768
\]

The result is stored as a signed 16-bit integer.

### 10.3 Q15 range

The signed 16-bit integer range is:

\[
-32768 \text{ to } 32767
\]

Divide by 32768:

\[
-1.0 \text{ to } \left(1-\frac{1}{32768}\right)
\]

So the exact Q15 range is:

\[
\boxed{-1.0 \text{ to } 0.9999694824\ldots}
\]

The positive value 1.0 cannot be represented exactly in signed Q15.

### 10.4 Q15 examples from the slides

| Hexadecimal | Signed integer | Q15 decimal |
|---|---:|---:|
| `0x7FFF` | 32767 | approximately 1.0 |
| `0x4000` | 16384 | 0.5 |
| `0x2000` | 8192 | 0.25 |
| `0x0000` | 0 | 0.0 |
| `0x8000` | -32768 | -1.0 |

### 10.5 Worked conversion: 0.25 to Q15

\[
0.25 \times 32768 = 8192
\]

Convert 8192 to hexadecimal:

\[
8192 = 0x2000
\]

Therefore:

\[
\boxed{0.25 \text{ in Q15} = 0x2000}
\]

This is why the FIR demonstration uses:

```text
COEFF0 = 0x2000
COEFF1 = 0x2000
COEFF2 = 0x2000
COEFF3 = 0x2000
```

### 10.6 Worked conversion: 0.5 to Q15

\[
0.5 \times 32768 = 16384 = 0x4000
\]

Therefore:

\[
\boxed{0.5 \text{ in Q15} = 0x4000}
\]

### 10.7 Decode a negative Q15 value

For a 16-bit two's-complement number, first interpret the bit pattern as a signed integer, then divide by 32768.

For example:

```text
0x8000 = -32768
```

\[
-32768/32768=-1.0
\]

**Exam point:** do not divide an unsigned hexadecimal value by 32768 when the sign bit is set. Interpret it as a signed 16-bit two's-complement number first.

------------------------------------------------------------------------

## 11. Q15 arithmetic: addition and multiplication

### 11.1 Addition

Two Q15 values can be added as signed integers, provided the result does not overflow the available representation.

Conceptually:

\[
Q15 + Q15 = Q15
\]

Example:

\[
0.25+0.5=0.75
\]

Integer representation:

\[
8192+16384=24576
\]

\[
24576=0x6000
\]

So:

\[
0x2000+0x4000=0x6000
\]

### 11.2 Multiplication

When two Q15 numbers are multiplied, the binary fractional scaling doubles.

\[
Q15 \times Q15 = Q30
\]

Why?

Each operand has 15 fractional bits. Multiplication combines the fractional positions:

\[
15+15=30
\]

The product therefore has 30 fractional bits.

To return the result to Q15 scale, shift right by 15 bits:

\[
Q30 \gg 15 \rightarrow Q15
\]

### 11.3 Example: 0.25 × 0.5

Q15 encodings:

- 0.25 = 8192 = `0x2000`
- 0.5 = 16384 = `0x4000`

Multiply the integers:

\[
8192 \times 16384 = 134217728
\]

This is a Q30-scaled product.

Rescale:

\[
134217728 \div 32768 = 4096
\]

The resulting Q15 integer is 4096:

\[
4096/32768=0.125
\]

Therefore:

\[
\boxed{0.25 \times 0.5 = 0.125}
\]

### 11.4 Why is Q15 useful for FIR hardware?

The slide lists these reasons:

- Coefficients are compact (16 bits).
- Arithmetic can use integer hardware and shifts.
- It avoids requiring floating-point arithmetic for the basic FIR operation.
- The slide quotes precision of approximately 0.003%.

**Practical interpretation:** fixed-point arithmetic is efficient, but it introduces finite precision, truncation/rounding and overflow considerations. The accumulator width must be sufficient for the sum of products.

------------------------------------------------------------------------

## 12. FIR hardware architecture

The FIR accelerator is controlled through an AXI-Lite slave interface.

The slide's architecture contains:

- AXI-Lite register interface.
- Control and status registers.
- Length register.
- Coefficient registers.
- Input data array.
- Processing finite-state machine (FSM).
- Output data array.

### 12.1 Conceptual architecture

```text
              AXI-Lite bus
                   |
                   v
          +-------------------+
          | Register interface|
          | CTRL / STATUS     |
          | LEN / COEFF[]     |
          +-------------------+
                   |
          +--------+---------+
          |                  |
          v                  v
     DATA_IN[32]        Control FSM
          |                  |
          +--------+---------+
                   |
                   v
             FIR MAC loop
        multiply + accumulate
                   |
                   v
             DATA_OUT[32]
```

### 12.2 What is AXI-Lite?

AXI-Lite is a simplified memory-mapped interface in the AXI family. It is commonly used for control/status register access.

In this example, the CPU accesses the FIR accelerator by reading and writing memory-mapped register offsets.

The lecture uses AXI-Lite as the bus interface for the FIR register block.

### 12.3 What is MAC?

MAC means **Multiply-Accumulate**.

A FIR output requires several multiplications followed by addition:

\[
acc = \sum_{k=0}^{M-1} h[k]x[n-k]
\]

The hardware performs a sequence of multiply and accumulate operations for each output sample.

------------------------------------------------------------------------

## 13. FIR memory map

The slide defines a 4 KiB MMIO window.

| Offset | Register / region | Meaning |
|---:|---|---|
| `0x000` | CTRL | Control register |
| `0x004` | STATUS | Status register |
| `0x008` | LEN | Number of input samples |
| `0x010` | COEFF0 | FIR coefficient 0 |
| `0x014` | COEFF1 | FIR coefficient 1 |
| `0x018` | COEFF2 | FIR coefficient 2 |
| `0x01C` | COEFF3 | FIR coefficient 3 |
| `0x100` | DATA_IN[32] | Input sample array |
| `0x200` | DATA_OUT[32] | Output sample array |

Total mapped window:

\[
\boxed{4\text{ KiB}}
\]

### 13.1 Why are the offsets important?

The Linux driver and hardware must agree on the same register map.

For example:

```c
#define FIR_CTRL      0x000
#define FIR_STATUS    0x004
#define FIR_LEN       0x008
#define FIR_COEFF0    0x010
#define FIR_DATA_IN   0x100
#define FIR_DATA_OUT  0x200
```

These definitions are illustrative names for the offsets shown in the slide. The exact driver definitions must match the RTL.

### 13.2 Data array offsets

The input array begins at `0x100`. If each register slot is addressed at a 4-byte interval, the conceptual offset of input element `i` is:

\[
DATA\_IN\_OFFSET(i)=0x100+4i
\]

Similarly, the output array begins at `0x200`:

\[
DATA\_OUT\_OFFSET(i)=0x200+4i
\]

The slide describes 32 input and 32 output sample entries. The sample values are 16-bit signed values; the MMIO register access convention and storage packing must follow the RTL interface.

------------------------------------------------------------------------

## 14. Register semantics: CTRL, STATUS and LEN

The slide specifies the following behaviour.

### 14.1 CTRL register

```text
CTRL (RW)
bit 0 = EN
bit 1 = START (W1P)
bit 2 = RESET (W1P)
```

- **EN:** enables the FIR block.
- **START:** a write-one pulse command that starts processing.
- **RESET:** a write-one pulse command that resets the relevant hardware state.

### 14.2 What is W1P?

W1P means **Write One to Pulse**.

Writing a 1 to the bit triggers an action/pulse. It is not simply a persistent configuration bit that remains set forever.

For example, the slide's usage sequence writes:

```text
CTRL = 0x3
```

Binary:

```text
0x3 = 0000 0011
```

This sets EN (bit 0) and START (bit 1) in the same write.

### 14.3 STATUS register

```text
STATUS
bit 0 = DONE (W1C)
bit 1 = READY
```

- **DONE:** indicates that processing has completed.
- **READY:** indicates that the accelerator is ready for a new operation.
- DONE is cleared using W1C semantics.

### 14.4 What is W1C?

W1C means **Write One to Clear**.

Writing a 1 to a W1C bit clears that status bit.

For this example:

```text
Write 0x1 to STATUS
```

clears STATUS.DONE.

This is different from writing zero to a normal control register. A W1C bit is cleared by writing a one to that bit.

### 14.5 LEN register

```text
LEN (RW)
Valid sample count: 1 to 32
```

LEN specifies the number of input samples to process.

It is not the number of taps. The number of taps is four in the lecture's FIR example.

### 14.6 Important comparison

| Term | Meaning | Example |
|---|---|---|
| RW | Read/write | LEN |
| RO | Read-only | STATUS fields as described |
| WO | Write-only | DATA_IN |
| W1P | Write one to pulse | START, RESET |
| W1C | Write one to clear | STATUS.DONE |

**Exam point:** START and RESET are W1P commands; DONE is W1C status. Do not confuse the two.

------------------------------------------------------------------------

## 15. FIR processing state machine

The slide describes three conceptual states.

### 15.1 IDLE

- READY = 1.
- The hardware waits for a START pulse.
- It is not currently processing a block.

### 15.2 PROCESSING

When START is received:

1. The FSM enters PROCESSING.
2. It loops over output sample indices from 0 to LEN−1.
3. For each output sample, it performs the FIR calculation.
4. It stores the result in DATA_OUT.

### 15.3 DONE

After the final output sample is computed:

- STATUS.DONE is set to 1.
- The FSM returns to IDLE.
- READY becomes 1 according to the described state behaviour.
- Software can read the output array.
- Software acknowledges completion by writing 1 to the DONE W1C bit.

### 15.4 State sequence

```text
             Reset / initial state
                     |
                     v
              +-------------+
              |    IDLE     |
              | READY = 1   |
              +-------------+
                     |
                 START pulse
                     |
                     v
              +-------------+
              | PROCESSING  |
              | FIR MAC loop|
              +-------------+
                     |
              All LEN samples done
                     |
                     v
              +-------------+
              |    DONE     |
              | DONE = 1    |
              +-------------+
                     |
            Return to IDLE / ready
```

The diagram is conceptual; exact cycle timing and signal transitions are determined by the RTL implementation.

------------------------------------------------------------------------

## 16. FIR computation in Verilog

The slide provides the following algorithm:

```verilog
// For each output sample n:
acc = 0;

for (k = 0; k < NUM_TAPS; k = k + 1) begin
    if (n >= k) begin
        // Q15 × Q15 = Q30
        acc = acc + (coeff[k] * data_in[n - k]);
    end
end

// Extract Q15 result from Q30
data_out[n] = acc[30:15];
```

### 16.1 Understand the outer loop

The hardware calculates output samples:

```text
n = 0, 1, 2, ..., LEN-1
```

For every output sample, it evaluates the FIR equation.

### 16.2 Understand the inner loop

The inner loop iterates through all taps:

```text
k = 0, 1, 2, 3
```

For each tap, it selects the corresponding input history sample and multiplies it by the coefficient.

### 16.3 Why is there an `if (n >= k)` condition?

At the beginning of the input sequence, some previous samples do not exist.

For example, when `n = 0`:

- `x[0]` exists.
- `x[-1]` does not exist.
- `x[-2]` does not exist.
- `x[-3]` does not exist.

The condition skips those unavailable samples. This is equivalent to zero-padding:

\[
x[n-k]=0 \quad \text{when } n<k
\]

### 16.4 Why use an accumulator?

Each output is the sum of several coefficient/sample products.

The accumulator holds the running sum:

\[
acc = acc + h[k]x[n-k]
\]

The final accumulated result is rescaled from Q30 to Q15.

### 16.5 Why `acc[30:15]`?

The product of two Q15 values has Q30 scaling. Extracting bits `[30:15]` is the RTL's specified way of selecting the rescaled output portion in this example.

**Practical note:** bit slicing is not identical to a general-purpose rounded or saturating fixed-point conversion. The exact behaviour for negative values, overflow and discarded bits depends on the RTL's signed declarations and width rules. Always inspect the actual RTL before assuming rounding or saturation.

------------------------------------------------------------------------

## 17. FIR hardware usage flow

The slide gives this order:

1. Configure coefficients.
2. Load input data.
3. Set LEN.
4. Start the accelerator.
5. Wait for DONE.
6. Read output data.
7. Acknowledge completion.

### 17.1 Step-by-step sequence

**Step 1 — Configure coefficients**

Write the four coefficient values to:

```text
COEFF0
COEFF1
COEFF2
COEFF3
```

For a four-tap moving average, each coefficient is 0.25:

```text
0x2000, 0x2000, 0x2000, 0x2000
```

**Step 2 — Load input samples**

Write samples into:

```text
DATA_IN[0] ... DATA_IN[LEN-1]
```

**Step 3 — Set length**

Write the number of valid input samples to LEN.

**Step 4 — Enable and start**

The slide's example is:

```text
CTRL = 0x3
```

This sets EN and START.

**Step 5 — Wait for completion**

Poll STATUS.DONE. The slide notes that an interrupt could be used later, but the demonstration uses polling.

**Step 6 — Read results**

Read:

```text
DATA_OUT[0] ... DATA_OUT[LEN-1]
```

**Step 7 — Acknowledge completion**

Write:

```text
STATUS = 0x1
```

This clears DONE using W1C semantics.

### 17.2 Why does software poll DONE?

The hardware may take many clock cycles to process the samples.

The CPU must not assume that the result is ready immediately after START. It checks the completion status before consuming the output.

------------------------------------------------------------------------

## 18. Demo 1 FIR validation using standalone Verilator

The slide's first FIR demo validates the RTL independently.

### 18.1 Test configuration

Coefficients:

```text
[0x2000, 0x2000, 0x2000, 0x2000]
```

These represent:

```text
[0.25, 0.25, 0.25, 0.25]
```

Input:

```text
[4, 8, 12, 16, 20]
```

Expected output:

```text
[1, 3, 6, 10, 14]
```

### 18.2 What does this test verify?

It checks that the RTL:

- Accepts coefficient configuration.
- Accepts input samples.
- Handles the specified sample length.
- Starts processing.
- Applies the FIR equation.
- Implements the expected zero-padding behaviour.
- Produces the expected output samples.

### 18.3 Cocotb testbench checks

The slide lists these testbench checks:

1. AXI-Lite register read/write.
2. W1P behaviour — START and RESET self-clear.
3. W1C behaviour — STATUS.DONE clears on write.
4. FIR computation accuracy.
5. Passthrough test using a single tap.

The same RTL is then used in the Renode co-simulation demonstration.

**Exam point:** validate the RTL independently before introducing the additional complexity of system integration.

------------------------------------------------------------------------

## 19. Demo 2 — Linux driver + Renode co-simulation

The second FIR demonstration integrates the Linux platform driver with the co-simulated FIR RTL.

### 19.1 Architecture

```text
Linux user space
      |
      | sysfs files
      v
Linux platform driver
      |
      | MMIO read/write
      v
Renode AXI bus
      |
      v
Verilator co-simulation interface
      |
      v
libVtop.so
      |
      v
FIR RTL (fir_filter_axil.v)
```

The slide identifies the Linux driver example as:

```text
fir_simple.c
```

The important point is that the Linux driver accesses the same FIR RTL that was validated in standalone Verilator simulation.

### 19.2 Three project components

The slide divides the demonstration into three main parts.

**1. `driver/`**

Contains the Linux platform driver and sysfs interface.

The slide identifies attributes such as:

- `coeff`
- `data_in`
- `data_out`

The driver handles Q15 conversion and batch/vector processing.

**2. `renode/`**

Contains the Device Tree and Renode peripheral/platform description.

The FIR node is located at:

```text
0x70002000
```

The co-simulated peripheral is described through a Renode `.repl` platform file.

**3. `verilator_cosim/`**

Contains the RTL wrapper and build setup.

The build produces a shared library such as:

```text
libVtop.so
```

### 19.3 What does the Linux driver demonstrate?

- Driver development against real RTL.
- A sysfs interface for user-space access.
- Vector-mode transfer of up to 32 samples.
- Q15 coefficient handling.
- Batch processing.
- Debugging across Linux, Renode and Verilator.

------------------------------------------------------------------------

## 20. Sysfs vector-mode data transfer

The lecture uses sysfs to expose the FIR peripheral to user space.

The important attributes are:

| Attribute | Purpose |
|---|---|
| `coeff` | Inspect or configure filter coefficients |
| `data_in` | Write input samples |
| `data_out` | Read filtered output samples |
| `control` | Trigger control operations such as start/reset |
| `status` | Inspect completion/readiness |
| `length` | Inspect or configure sample count, depending on driver interface |

The slide explicitly names `coeff`, `data_in` and `data_out`. The precise filenames and access permissions should be checked in the actual driver source.

### 20.1 Why is it called vector mode?

Instead of exposing only one sample per operation, the driver allows a sequence of samples to be transferred as a block.

For example:

```text
10,20,30,40,50
```

The driver parses the values and writes them into consecutive input-array locations.

### 20.2 How does the driver track length?

The lecture's demonstration shows that the driver maintains the number of values written.

For example:

1. The user writes five values.
2. The driver writes them into DATA_IN.
3. The driver updates LEN to five.
4. If another value is appended, it writes the next input location.
5. The length becomes six.

This is convenient because the user does not have to calculate the register offset for each sample.

### 20.3 Why are DATA_IN and DATA_OUT access directions different?

The lecture demonstrates:

- `data_in` is write-only.
- `data_out` is read-only.

Attempting to read `data_in` or write `data_out` produces an attribute access error.

This prevents user space from using the interface in an unintended direction.

### 20.4 Reset and start commands

The demonstration includes string commands interpreted by the driver.

- Writing `reset` through the appropriate control interface causes the driver to issue the reset operation and reset the length state.
- Writing `start` through the control interface causes the driver to write the START/EN control value to the hardware.

These strings are conveniences implemented by the example driver. They are not universal Linux sysfs commands.

### 20.5 Why use sysfs here?

The lecture uses sysfs to demonstrate user-space access and batch processing in a simple way.

**Practical interpretation:** sysfs is appropriate for simple attributes and teaching demonstrations. For high-throughput sample streams or production data paths, a binary interface, character device or DMA-backed design may be more appropriate.

------------------------------------------------------------------------

## 21. Worked FIR example from the Linux demonstration

The transcript shows a second input sequence:

```text
10, 20, 30, 40, 50, 60
```

The four coefficients are:

```text
0.25, 0.25, 0.25, 0.25
```

The driver writes the samples into the input array and updates LEN to six.

### 21.1 Calculate expected outputs

**Sample 0**

\[
y[0]=(10+0+0+0)/4=2.5
\]

The example's fixed-point/RTL result is shown as 2.

**Sample 1**

\[
y[1]=(20+10+0+0)/4=7.5
\]

The example's result is shown as 7.

**Sample 2**

\[
y[2]=(30+20+10+0)/4=15
\]

**Sample 3**

\[
y[3]=(40+30+20+10)/4=25
\]

**Sample 4**

\[
y[4]=(50+40+30+20)/4=35
\]

**Sample 5**

\[
y[5]=(60+50+40+30)/4=45
\]

### 21.2 Result shown in the lecture

```text
Input : [10, 20, 30, 40, 50, 60]
Output: [ 2,  7, 15, 25, 35, 45]
```

The first two outputs are fractional mathematical averages (2.5 and 7.5). The RTL's bit extraction/truncation behaviour produces the displayed integer results.

**Important:** do not silently replace the lecture's observed RTL output with rounded mathematical values. The output depends on the actual fixed-point implementation and bit slicing.

------------------------------------------------------------------------

## 22. Co-simulation performance

The lecture compares pure emulation and co-simulation.

| Method | Performance characteristics |
|---|---|
| Pure emulation | Can run at real-time speed or faster |
| Co-simulation | Significantly slower because RTL is evaluated cycle by cycle |

The slide deck quotes approximately **10–100× slower** co-simulation, while the transcript notes that it can be hundreds of times slower depending on the setup. These are indicative observations, not guaranteed performance ratios.

### 22.1 Why is co-simulation slower?

Pure emulation may directly execute a software model of the peripheral.

Co-simulation must evaluate the actual RTL model, including the logic and clocked state transitions.

This extra work makes co-simulation more realistic at the RTL level but slower.

### 22.2 Clock-frequency trade-off

The lecture demonstrates that increasing the Verilator co-simulation frequency can make the Renode system noticeably slower.

If the co-simulation is activated very frequently, more RTL evaluation is required.

Choosing a lower simulation frequency can improve responsiveness when the goal is functional bus-level validation rather than exact timing correlation.

### 22.3 Is co-simulation suitable for regression testing?

The slide states that co-simulation is useful for interactive development but can be too slow for large regression-test workloads.

A practical development strategy is:

- Use fast unit tests and standalone RTL tests frequently.
- Use co-simulation for important software/RTL integration scenarios.
- Use FPGA tests for final hardware validation.

------------------------------------------------------------------------

## 23. Debugging the complete co-simulation system

One major advantage of the lecture's workflow is that multiple layers can be inspected.

### 23.1 Three main debugging sources

| Debug source | What it shows |
|---|---|
| Linux `dmesg` | Kernel and driver messages |
| Verilator traces / VCD | RTL signals, state transitions and hardware behaviour |
| Renode monitor/logs | Bus transactions and emulated platform activity |

### 23.2 Linux `dmesg`

Use kernel logs to inspect:

- Driver probe messages.
- Resource mapping failures.
- Sysfs creation failures.
- Driver errors.
- Device initialization messages.

Example:

```bash
dmesg | tail -n 50
```

This prints the most recent kernel messages.

### 23.3 Verilator traces and VCD

The lecture mentions Verilator traces and VCD files.

A VCD (Value Change Dump) file records signal-value changes over simulation time. It can be opened using a waveform viewer such as GTKWave.

Use it to inspect:

- FSM state.
- Clock and reset.
- AXI valid/ready signals.
- Register write enables.
- START and DONE.
- Input and output data.
- Internal counters and accumulator values, if exposed.

### 23.4 Renode monitor

Renode logs show bus accesses and peripheral interactions.

The monitor can help identify:

- Which address was accessed.
- Whether the operation was a read or write.
- The data value involved.
- Whether the peripheral responded.

The transcript also mentions using Renode monitor `sysbus read` and `sysbus write` commands to inspect or directly test memory-mapped registers.

**Caution:** direct monitor writes should only use documented safe register values. Do not write arbitrary values to unknown addresses.

### 23.5 Common co-simulation failures

| Symptom | Possible cause | Debugging approach |
|---|---|---|
| FSM stuck | Incorrect state transition or missing condition | Inspect RTL state and VCD trace |
| AXI transaction hangs | Valid/ready handshake problem | Compare Renode transaction logs with RTL AXI signals |
| Clock not advancing | Wrapper/integration is not ticking the model | Check clock-driving and evaluation functions |
| START has no effect | Wrong control offset/bit or W1P handling | Inspect CTRL writes and RTL logic |
| DONE never sets | Processing loop not finishing or state machine stuck | Check LEN, counters and FSM trace |
| Output incorrect | Coefficient format, sample order or arithmetic issue | Verify Q15 conversion and FIR equation |
| Simulation very slow | Co-simulation frequency too high or too many RTL evaluations | Adjust simulation frequency and workload |
| Infinite loop | Software or wrapper loop does not terminate | Inspect loop conditions, counters and time advancement |

### 23.6 Debugging sequence

A useful sequence is:

1. Check that the Linux driver loaded and probed.
2. Confirm the MMIO base address and register offsets.
3. Confirm that a Renode bus transaction reaches the peripheral.
4. Check that the Verilator model receives the transaction.
5. Inspect AXI valid/ready handshakes.
6. Check whether START reaches the RTL.
7. Inspect the FSM state transitions.
8. Check LEN and loop counters.
9. Verify the coefficient and sample values.
10. Inspect the final output and DONE status.

**Exam point:** use all three layers together. `dmesg` shows the driver view, Renode logs show the bus view, and VCD/Verilator traces show the RTL view.

------------------------------------------------------------------------

## 24. End-to-end practical workflow

The lecture's overall development sequence is:

### Step 1 — Validate RTL standalone

Use Verilator or another RTL simulator to check the peripheral logic.

For the FIR, test:

- AXI-Lite register access.
- Control-bit behaviour.
- FIR calculation.
- Expected output values.
- Boundary behaviour and zero-padding.

### Step 2 — Build the Renode co-simulation model

Prepare:

- Verilator-compatible RTL.
- A wrapper such as `sim_main.cpp`.
- The generated C++ model.
- The shared library, for example `libVtop.so`.
- Renode integration/peripheral description.

### Step 3 — Integrate the peripheral into Renode

Connect the co-simulated peripheral to the emulated system bus and configure its address range.

For the FIR lecture example:

```text
FIR base address = 0x70002000
```

### Step 4 — Test with bare-metal software

The SmartTimer demo shows how bare-metal ARM code can configure a peripheral through MMIO while running on the emulated CPU.

### Step 5 — Test with Linux

For the FIR demo:

- Boot Linux in Renode.
- Load/bind the platform driver.
- Use the sysfs interface.
- Write coefficients and input samples.
- Start the accelerator.
- Poll DONE.
- Read output samples.

### Step 6 — Debug across layers

Use:

- Linux `dmesg`.
- Renode monitor/logs.
- Verilator traces.
- VCD waveform files.

### Step 7 — Deploy to FPGA

After the RTL and software have been validated in co-simulation, move to FPGA deployment and perform board-level testing.

Co-simulation increases confidence but does not replace validation of the synthesized design and physical hardware.

------------------------------------------------------------------------

## 25. Important terminology — quick reference

| Term | Meaning |
|---|---|
| RTL | Register Transfer Level hardware description |
| Verilog | Hardware description language used for the peripheral |
| Verilator | Tool that translates supported RTL into a C++ model |
| Renode | System-level emulator used for the processor/platform |
| Co-simulation | Integration of system emulation and RTL simulation |
| Wrapper | C++ integration code that drives the generated model |
| `.so` | Linux shared-object library |
| MMIO | Memory-Mapped I/O |
| AXI | Advanced eXtensible Interface bus family |
| AXI-Lite | Simplified memory-mapped AXI interface for control/status |
| FIR | Finite Impulse Response digital filter |
| Tap | One coefficient/sample contribution in a FIR |
| MAC | Multiply-Accumulate |
| Q15 | Signed fixed-point format with 15 fractional bits |
| Q30 | Product format with 30 fractional bits |
| W1P | Write One to Pulse |
| W1C | Write One to Clear |
| FSM | Finite State Machine |
| VCD | Value Change Dump waveform file |
| Cocotb | Python-based verification framework used with HDL simulation |
| `dmesg` | Kernel message log viewer |
| `.repl` | Renode platform description file |

------------------------------------------------------------------------

## 26. Exam-focused questions and answers

### Q1. What is hardware co-simulation?

Hardware co-simulation runs a simulation of the peripheral's RTL alongside a system-level emulation of the processor platform. In this lecture, Verilator simulates the RTL and Renode emulates the ARM-based system.

### Q2. How is co-simulation different from pure emulation?

Pure emulation uses a software model or stub of the peripheral. Co-simulation connects the system emulator to the RTL model itself. Co-simulation is generally more realistic at the RTL level but slower.

### Q3. Why is co-simulation useful?

It allows hardware and software teams to work in parallel, enables early driver testing, uses the same RTL intended for FPGA synthesis and provides debugging across the software and hardware layers.

### Q4. What does Verilator do?

Verilator translates supported Verilog RTL into generated C++ code. A wrapper drives the generated model and the build can produce a shared library that Renode can load.

### Q5. What is the purpose of the C++ wrapper?

It instantiates and controls the generated RTL model, drives inputs such as clock/reset, advances simulation time and provides the integration functions needed to connect the model to Renode.

### Q6. What is `libVtop.so`?

It is an example shared library produced from the generated Verilator model and wrapper. Renode can load the shared library and call its integration functions.

### Q7. What are the two clock domains?

Renode virtual time is the emulated system clock/time domain. Verilator simulation time is the cycle-accurate RTL clock domain. They are distinct and are coordinated through peripheral/bus interactions.

### Q8. Why are bus transactions important in co-simulation?

Bus transactions provide the interaction point between Renode and the RTL peripheral. A read/write activates the co-simulation model, which advances and provides the required response.

### Q9. Why can the Verilator clock be configured lower?

Evaluating RTL for every emulated CPU tick can be expensive. For bus-oriented functional testing, a lower co-simulation rate can reduce simulation work while preserving the intended transaction-level interaction. It is not a claim of exact full-system cycle timing.

### Q10. What are the three steps in the SmartTimer demonstration?

1. Validate SmartTimer RTL using standalone Verilator.
2. Write bare-metal ARM code to configure the timer.
3. Run the code on the Renode-emulated CPU with the timer connected to the Verilator RTL.

### Q11. What is a FIR filter?

A Finite Impulse Response filter calculates each output as a weighted sum of a finite number of current and previous input samples.

### Q12. Write the FIR equation.

\[
y[n]=\sum_{k=0}^{M-1}h[k]x[n-k]
\]

Here \(h[k]\) are coefficients, \(x[n-k]\) are input samples and \(M\) is the number of taps.

### Q13. What is a tap?

A tap is one coefficient and its corresponding delayed input-sample contribution in the FIR equation.

### Q14. What is zero-padding?

At the beginning of a sample sequence, some previous samples do not exist. The lecture treats those missing samples as zero.

### Q15. What is Q15?

Q15 is a 16-bit signed fixed-point format with 15 fractional bits. Its value is the signed integer divided by 32768.

### Q16. Convert 0.25 to Q15.

\[
0.25\times32768=8192=0x2000
\]

### Q17. Why does Q15 × Q15 produce Q30?

Each operand has 15 fractional bits. Multiplication produces a result with 30 fractional bits, so the result is Q30-scaled.

### Q18. How is a Q30 product converted back to Q15?

The lecture's RTL extracts the rescaled result using a right shift of 15 bits, represented in the example by `acc[30:15]`.

### Q19. What is W1P?

Write One to Pulse. Writing a 1 to a W1P bit triggers a pulse/action, such as START or RESET.

### Q20. What is W1C?

Write One to Clear. Writing a 1 to the status bit clears it. The FIR example uses W1C for STATUS.DONE.

### Q21. What is the purpose of LEN?

LEN specifies how many input samples the FIR should process. The slide gives a valid range of 1–32.

### Q22. What is the purpose of DATA_IN and DATA_OUT?

DATA_IN holds the input sample array. DATA_OUT holds the filtered output array. In the lecture's Linux driver demonstration, DATA_IN is write-only and DATA_OUT is read-only from user space.

### Q23. Describe the FIR state machine.

IDLE waits for START and indicates READY. PROCESSING iterates through the requested samples and computes outputs. DONE sets the completion status and returns the hardware to its ready/idle condition.

### Q24. What is vector-mode transfer?

It is a block-oriented interface in which multiple samples are transferred through an array interface rather than performing a separate user-level operation for each sample. The example driver tracks the number of values and updates the length.

### Q25. What are the three main debug sources?

Linux `dmesg`, Renode monitor/log output and Verilator traces/VCD waveforms.

### Q26. Why is co-simulation slower than pure emulation?

Co-simulation evaluates the RTL model cycle by cycle, while pure emulation can execute a simpler software model of the peripheral. The RTL evaluation adds computational overhead.

### Q27. Does successful co-simulation guarantee the FPGA will work?

No. It validates the RTL/software interaction in the simulation environment. Synthesis, timing, physical interfaces, clocking, reset, board integration and other hardware-specific issues still require FPGA validation.

------------------------------------------------------------------------

## 27. Practical exercises

1. **Concept exercise:** explain the difference between pure emulation, standalone RTL simulation and co-simulation.
2. **Flow exercise:** draw the Verilog → Verilator → generated C++ → shared library → Renode flow.
3. **Clock exercise:** explain why Renode virtual time and Verilator simulation cycles are separate.
4. **SmartTimer exercise:** identify the purpose of standalone RTL validation, bare-metal code and Renode integration.
5. **FIR calculation:** calculate the output for `[4, 8, 12, 16, 20]` using four coefficients equal to 0.25.
6. **Q15 conversion:** convert 0.25, 0.5 and −1.0 to their 16-bit Q15 encodings.
7. **Q15 arithmetic:** multiply 0.25 by 0.5 using integer Q15 representations and show the rescaling.
8. **Register-map exercise:** identify CTRL, STATUS, LEN, COEFF, DATA_IN and DATA_OUT offsets.
9. **Register-semantics exercise:** explain the difference between W1P and W1C.
10. **FSM exercise:** draw the IDLE → PROCESSING → DONE sequence and identify the role of READY and DONE.
11. **Linux exercise:** describe how writing a comma-separated vector to `data_in` leads to MMIO writes and a LEN update.
12. **Debugging exercise:** diagnose a case where START is written but DONE never becomes 1 using Renode logs and a VCD trace.

## 28. Final revision summary

- Co-simulation combines Renode system emulation with Verilator RTL simulation.
- Pure emulation uses a software peripheral model; co-simulation uses the RTL model.
- Verilator converts supported Verilog RTL into C++ code.
- A wrapper controls the generated model and a shared library such as `libVtop.so` connects it to Renode.
- Renode emulates the CPU, memory, bus and platform; Verilator simulates the peripheral RTL.
- Renode virtual time and Verilator simulation time are separate clock domains.
- Bus transactions are the interaction/synchronization point.
- The SmartTimer demo validates RTL, develops bare-metal code and then integrates both in Renode.
- FIR output is a weighted sum of recent input samples: \(y[n]=\sum h[k]x[n-k]\).
- A four-tap moving average uses four coefficients of 0.25.
- Q15 stores signed fixed-point values using 15 fractional bits; 0.25 is `0x2000`.
- Q15 multiplication produces Q30 and the example rescales by shifting right 15 bits.
- FIR register map: CTRL `0x000`, STATUS `0x004`, LEN `0x008`, COEFF `0x010`–`0x01C`, DATA_IN `0x100`, DATA_OUT `0x200`.
- START and RESET use W1P; DONE uses W1C.
- The FSM waits in IDLE, processes samples and signals DONE.
- The Linux driver exposes vector-style sample transfer through sysfs.
- Debug using Linux `dmesg`, Renode bus logs and Verilator/VCD traces.
- Co-simulation is slower than pure emulation but provides stronger RTL/software integration confidence.
- FPGA deployment and board-level testing are still required.

**One-line takeaway:** Verilator simulates the actual peripheral RTL, Renode emulates the processor system, and co-simulation lets bare-metal software or Linux drivers test their interaction before FPGA deployment.
