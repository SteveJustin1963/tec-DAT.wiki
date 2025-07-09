tec1_JMON_rom_docs.pdf

# code audio tones

The provided documentation describes a Z80 assembly routine for sending audio to a tape recorder to store program data. Here's a breakdown of how it works:

**Overall Process (Tape Output Routine - 04F0 onwards)**

The tape output routine (starting at address 04F0) handles the entire process of saving data to tape. It follows these steps:

1.  **Leader Tone Output:** A low-frequency tone "leader" is outputted first. This helps the tape recorder synchronize with the signal. The duration of this leader is set by loading `HL` with `3000h` (04F0-04F3). The `CALL 0680` instruction then initiates the low tone generation.
2.  **File Information Block Output:** After the leader, a 12-byte "File Information Block" is outputted (04F6-04FF).
    * `HL` is loaded with `08A4h`, which is the start address of the file information block.
    * `B` is loaded with `0Ch` (12 bytes), representing the number of bytes to output.
    * The accumulator `A` is cleared to initialize the checksum.
    * `CALL 064B` is used to call the `OUT BLOCK` routine, which handles the actual byte output and checksum calculation.
3.  **Middle Sync Tone:** Following the file information block, several seconds of a high-frequency "middle sync" tone are outputted (04FF-0505). This tone serves as a delay for the tape input routine to display the file number.
4.  **Data Block Output Loop:** The program data is then outputted in blocks of 256 bytes (0505 onwards).
    * The byte count (`BC`) is loaded with the total number of bytes.
    * A routine (`CALL 05C9`) is called to convert the block count (`B` register) to a display format and output it to Port 2. This routine also handles testing for zero blocks and updating the count.
    * If a full 256-byte block is to be outputted, a short high tone sync is outputted (`CALL 0684`) before each block.
    * The `OUTBLOCK` routine (`CALL 064B`) is then called to output the 256-byte block and its checksum.
    * A loop continues until all blocks are outputted.
5.  **End of File Tone:** Once all blocks are transmitted, a high-frequency "end of file" tone is outputted.

**Subroutines Involved:**

* **`TONE ROUTINE` (0686 onwards):** This routine generates either a low-frequency (long period) or high-frequency (short period) tone based on the value in the `L` register and the `C` register (0680, 0684, 0686). It accounts for high-speed saves by halving the cycle count. The speaker is also toggled (0698).
* **`OUTPUTS A SINGLE BIT` (0666 onwards):** This routine outputs a single bit to the tape (0666).
    * A logic 1 is represented by 2 short and 2 long periods.
    * A logic 0 is represented by 4 short periods and 1 long period.
    * The `L` register is loaded with double the low-speed cycle count (066B, 0670, 0674, 0679).
    * It calls either the `HIGH TONE` (0684) or `LOW TONE` (0680) routines depending on the bit value.
* **`OUTPUTS A SINGLE BYTE` (0657 onwards):** This routine outputs a single byte (in register `E`) to the tape. The format includes a start bit (binary zero), eight data bits, and a stop bit (binary one) (0657). It uses `CALL 0666` (Output Bit) to send each individual bit (065A, 065F).
* **`OUT BLOCK` (064A onwards):** This routine outputs a block of data to the tape.
    * `B` holds the number of bytes in the block, and `HL` addresses the block (064A).
    * As each byte is outputted, a checksum is calculated by adding the byte to the accumulator (064B, 064C).
    * The `OUT BYTE` routine (`CALL 0657`) is called to send each byte (064E, 064F).
    * After all bytes, the checksum (incremented by 1) is sent to the tape (0654, 0655, 0656).
* **`PERIOD MEASUREMENT` (0630 onwards):** This routine (`CALL 0630`) measures the period of each tape cell and compares it to a threshold to distinguish between short and long periods. It also echoes the tape level on the TEC speaker (0630).

This detailed approach ensures reliable storage of program data on a tape recorder by carefully controlling the audio signals, including leader, data blocks with checksums, and end-of-file markers.

# modulation



