# Computer Processors & Logic Chips (Implementation Part)

[TOC]



## Res
### Related Topics
↗ [Digital (Logic) Electronics Foundations](../../⚡️%20Digital%20%28Logic%29%20Electronics%20Foundations/Digital%20%28Logic%29%20Electronics%20Foundations.md)
↗ [Transistors & Metal–Oxide Semiconductor (MOS)](../../⚡️%20Digital%20%28Logic%29%20Electronics%20Foundations/0x01%20Logic%20Gate/Transistors%20&%20Metal–Oxide%20Semiconductor%20%28MOS%29.md)

↗ [Microchips, Chips, Computer Chips & IC (in General)](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Microchips,%20Chips,%20Computer%20Chips%20&%20IC%20%28in%20General%29.md)
- ↗ [Computer Processors & Logic Chips (Theory Part)](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/🚦%20Computer%20Processors%20&%20Logic%20Chips%20%28Theory%20Part%29/Computer%20Processors%20&%20Logic%20Chips%20%28Theory%20Part%29.md) ✅
	- ↗ [Microprocessor & Microprocessors Unit (MPU)](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/🚦%20Computer%20Processors%20&%20Logic%20Chips%20%28Theory%20Part%29/📌%20Microprocessor%20&%20Microprocessors%20Unit%20%28MPU%29/Microprocessor%20&%20Microprocessors%20Unit%20%28MPU%29.md)
	- ↗ [CPU (Central Processing Unit)](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/🚦%20Computer%20Processors%20&%20Logic%20Chips%20%28Theory%20Part%29/📌%20Microprocessor%20&%20Microprocessors%20Unit%20%28MPU%29/🧠%20CPU%20%28Central%20Processing%20Unit%29/CPU%20%28Central%20Processing%20Unit%29.md)
	- ↗ [GPU (Graphics Processing Unit)](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/🚦%20Computer%20Processors%20&%20Logic%20Chips%20%28Theory%20Part%29/📌%20Microprocessor%20&%20Microprocessors%20Unit%20%28MPU%29/Accelerators%20%28Coprocessors%29/GPU%20%28Graphics%20Processing%20Unit%29/GPU%20%28Graphics%20Processing%20Unit%29.md)
	- etc.
- ↗ [Computer Memory & Storage](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/Computer%20Memory%20&%20Storage/Computer%20Memory%20&%20Storage.md)
	- ↗ [DRAM (Dynamic RAM) Technology](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/Computer%20Memory%20&%20Storage/Primary%20Storage%20%28Main%20Memory%29%20Technologies%20&%20RAM/🪫%20Semiconductor%20Memory%20Technology%20&%20Memory%20Chips%20&%20RAM/DRAM%20%28Dynamic%20RAM%29%20Technology/DRAM%20%28Dynamic%20RAM%29%20Technology.md)
	- ↗ [Disk Technology](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/Computer%20Memory%20&%20Storage/Secondary%20%28Auxiliary%29%20Storage%20Technologies%20&%20DAS%20%28Directly%20Attached%20Storage%29/💾%20Disk%20Technology/Disk%20Technology.md)
	- etc.
- [Computer IO System & Device Management](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/Computer%20IO%20System%20&%20Device%20Management/Computer%20IO%20System%20&%20Device%20Management.md)
	- ↗ [Device Controllers & Adapter Cards (Expansion Cards)](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/Computer%20IO%20System%20&%20Device%20Management/Device%20Controllers%20&%20Adapter%20Cards%20%28Expansion%20Cards%29.md)
	- etc.

↗ [Embedded Hardwares & Chips](../../../../Computer%20Engineering,%20Embedded%20&%20IoT/🚟%20Embedded%20Computer%20Systems/Embedded%20Hardwares%20&%20Chips/Embedded%20Hardwares%20&%20Chips.md)
- ↗ [ASIC (Application-Specific Integrated Circuit)](../../../../Computer%20Engineering,%20Embedded%20&%20IoT/🚟%20Embedded%20Computer%20Systems/Embedded%20Hardwares%20&%20Chips/Computing%20Units%20&%20Chips%20&%20Boards/📌%20ASIC%20%28Application-Specific%20Integrated%20Circuit%29/ASIC%20%28Application-Specific%20Integrated%20Circuit%29.md)
- ↗ [Configurable Processors (PLDs, Programmable Logic Devices)](../../../../Computer%20Engineering,%20Embedded%20&%20IoT/🚟%20Embedded%20Computer%20Systems/Embedded%20Hardwares%20&%20Chips/Computing%20Units%20&%20Chips%20&%20Boards/Configurable%20Processors%20%28PLDs,%20Programmable%20Logic%20Devices%29/Configurable%20Processors%20%28PLDs,%20Programmable%20Logic%20Devices%29.md)
- ↗ [Standardized Processors (off-the-shelf)](../../../../Computer%20Engineering,%20Embedded%20&%20IoT/🚟%20Embedded%20Computer%20Systems/Embedded%20Hardwares%20&%20Chips/Computing%20Units%20&%20Chips%20&%20Boards/Standardized%20Processors%20%28off-the-shelf%29/Standardized%20Processors%20%28off-the-shelf%29.md)

↗ [Semiconductor Industry & Companies](../../../../🗺%20CS%20Overview/Electronics%20&%20Information%20Technologies%20Business%20Fields%20Research/Hardware%20Industry%20&%20Manufacturers/🏖️%20Semiconductor%20Industry%20&%20Companies/Semiconductor%20Industry%20&%20Companies.md)

↗ [Systems on Chip (SoC)](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Computer%20Architecture/Computer%20Microarchitectures%20%28Computer%20Organization%29%20&%20von%20Neumann%20Model/🚦%20Computer%20Processors%20&%20Logic%20Chips%20%28Theory%20Part%29/Systems%20on%20Chip%20%28SoC%29.md)

↗ [Digital (Logic) Electronics Foundations](../../⚡️%20Digital%20%28Logic%29%20Electronics%20Foundations/Digital%20%28Logic%29%20Electronics%20Foundations.md) 🤔🤔🤔


### Other Resources



## Intro



## Ref
