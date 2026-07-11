# Tone-chip
Tone-chip is a full (ready for SoC implementation or FPGA) multi-purpose SystemVerilog component dedicated for storing, processing and reproducing digital signals. Designer may use this component
to effectively store continuous digital signals into RAM memory and later request its read with optional post-processing (undersampling, offset, filtering).

## Specification
* Frequency: 50 MHz
* I2C interface (commands)
* Wishbone system bus
* Single RAM memory for storing digital signal
* DSP features:
    - Undersampling
    - Filtering
    - Offset
* Verification using UVM

## I2C Commands
I2C bus is the main interface for the system to control DSP features and to read and write from/into memory. 
Commands can be divide into following cathegories:
* Simple Register R/W
    - Each and every register has its unique address, therefore user can perform read or write operation to it.
    - Some of the registers are RO and WO.
    - **Register Read**
    - **Register Write**
* Advanced commands
    - Set of commands that manipulate memory contents.
    - **Erase Single RAM**
    - **Fill with sinus**
        - Selected RAM contents are filled with default sinus
    - **Read from selected RAM**
        - After the command, component sends RAM contents from selected RAM
    - 

### Memory write


## Registers
