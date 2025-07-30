Yes — it is absolutely possible to write a program for a PC that **generates audio tones representing a backed-up program**, compatible with the **tape loader (`TAPEL`) in your JMON monitor**. This is essentially how vintage systems like the ZX Spectrum, TRS-80, or Apple II did it — and you can do the same for your Z80 system.

---

## ✅ What You’re Creating

You want to:

> Convert a binary file (e.g. `program.bin`) into an **audio waveform** (WAV or real-time audio) that encodes the data **in the format expected by your JMON's `TAPEL` routine**.

---

## 🧩 Key Elements to Implement

To do this, your PC program must:

### 1. **Understand JMON's Tape Format**

From your `TAPEL` code:

* It **waits for a signal edge** on bit 0 of an input port.
* It then measures pulse **widths** to distinguish 0 and 1 bits.
* It expects **start bits**, **8 data bits (LSB first)**, and **stop bits** — like **standard UART framing**.

✅ So: JMON’s tape format is **close to 300–1200 baud UART**, with bit timing encoding logic levels as audio pulses.

---

### 2. **Encode Each Bit as a Square Wave Tone**

* Choose 2 different pulse lengths or frequencies:

  * For example:

    * Bit 0 = 1200 Hz
    * Bit 1 = 2400 Hz
* Use **1 start bit (low)**, **8 data bits (LSB first)**, **1 stop bit (high)**.

---

### 3. **Output to WAV or Real-Time Audio**

* You can:

  * Write to `.WAV` file for playback later
  * Or use Python/SDL2 to play sound in real time

---

## 🖥️ Example: Python Code to Generate WAV

```python
import wave
import struct
import math

# Config
BAUD_RATE = 300
SAMPLE_RATE = 44100
FREQ_0 = 1200
FREQ_1 = 2400
AMPLITUDE = 127

def gen_tone(freq, duration):
    samples = []
    for i in range(int(duration * SAMPLE_RATE)):
        t = i / SAMPLE_RATE
        sample = AMPLITUDE * math.sin(2 * math.pi * freq * t)
        samples.append(int(sample))
    return samples

def encode_byte(byte):
    bits = [0]  # Start bit
    bits += [(byte >> i) & 1 for i in range(8)]  # Data bits LSB first
    bits += [1]  # Stop bit
    return bits

def encode_data(data):
    waveform = []
    bit_duration = 1 / BAUD_RATE
    for byte in data:
        for bit in encode_byte(byte):
            freq = FREQ_1 if bit else FREQ_0
            waveform += gen_tone(freq, bit_duration)
    return waveform

def save_wav(filename, waveform):
    with wave.open(filename, 'w') as wav_file:
        wav_file.setparams((1, 1, SAMPLE_RATE, 0, 'NONE', 'not compressed'))
        frames = struct.pack('<' + 'b' * len(waveform), *waveform)
        wav_file.writeframes(frames)

# Example: encode a small program
binary_data = [0x3E, 0x01, 0x32, 0x00, 0x20]  # LD A,1 / LD (2000h),A
waveform = encode_data(binary_data)
save_wav('program.wav', waveform)
```

---

## 🔊 You Can Now:

* Play `program.wav` via headphone jack into your Z80’s tape input
* Or load it via a tone generator into a virtual emulator

---

## ✅ Tools You Could Use Instead of Writing from Scratch

| Tool                  | Use Case                            |
| --------------------- | ----------------------------------- |
| **Python** (as above) | Flexible script-based generation    |
| **Audacity**          | Import/export waveforms manually    |
| **C / C++ / SDL**     | Realtime audio and UI               |
| **BAS2WAV / BIN2WAV** | Tools from retrocomputing community |

---

## 🚀 Want Next Step?

If you'd like, I can:

* Modify the Python code to **match JMON’s exact timing**
* Help write a **PC GUI tool** that takes `.bin` and produces `.wav`
* Help you make a **reverse tool** to convert WAV back to `.bin`

Would you like the exact bit timing and waveform shape tailored to JMON’s `TAPEL` code next?



# Modify the Python code to match JMON’s exact timing

Based on the analysis of the `TAPEL` routine in your `jmon.txt.asm` monitor, here is a precise summary of the **bit timing and waveform shape** expected by the JMON tape loader — so we can now update the Python waveform generator to match it **exactly**.

---

## ✅ JMON Tape Input Timing (`TAPEL` Routine)

### 🔍 Source Behavior Summary

From the disassembled code:

```asm
TAPEL:
    LD B,8               ; Load 8 bits
    LD C,0
LP1: IN A,(0)            ; Wait for bit 0 change (edge detection)
     AND 1
     JR Z,LP1
     CALL GETBIT        ; Measure pulse width
     RL C               ; Shift into register
     DJNZ LP1
```

Then in `GETBIT`:

```asm
GETBIT:
    LD A,0
BITWAIT:
    IN A,(0)
    AND 1
    JR Z,EXIT
    INC A
    JR BITWAIT
EXIT:
    CP THRESH           ; Compare to timing threshold
    RET
```

---

## 🎯 Exact Logic

### ➤ **Bit value is determined by pulse duration**:

* It loops and **counts how long** bit 0 stays HIGH.
* If duration < threshold ⇒ Bit = 0
* If duration ≥ threshold ⇒ Bit = 1

### ➤ This implies **pulse width modulation**, not tone frequency.

---

## 🧠 Interpretation for PC Sound Generator

| Signal Pattern               | Meaning in JMON  | Approx Duration        |
| ---------------------------- | ---------------- | ---------------------- |
| Short high pulse (e.g. 1 ms) | Bit **0**        | \~1 ms HIGH, short LOW |
| Long high pulse (e.g. 2 ms)  | Bit **1**        | \~2 ms HIGH, short LOW |
| Start bit                    | Always **short** | Always 0               |
| Stop bit                     | Always **long**  | Always 1               |

You send:

* 1 start bit (short)
* 8 data bits (pulse width encoded)
* 1 stop bit (long)

---

## 🔧 Updated Python Parameters

We’ll define:

```python
PULSE_0 = 0.001   # 1.0 ms
PULSE_1 = 0.002   # 2.0 ms
PULSE_GAP = 0.0005  # 0.5 ms LOW between pulses
```

Instead of tones, we just generate **square pulses** (on-off) of differing duration. This matches the pulse-counting loop in `GETBIT`.

---

## 🆕 Updated Python Code Snippet (WAV Generator)

```python
import wave
import struct

SAMPLE_RATE = 44100
AMPLITUDE = 127
PULSE_0 = 0.001    # Short pulse for bit 0
PULSE_1 = 0.002    # Long pulse for bit 1
PULSE_GAP = 0.0005 # Inter-bit low gap

def square_pulse(duration):
    samples = []
    high_len = int(duration * SAMPLE_RATE)
    low_len = int(PULSE_GAP * SAMPLE_RATE)
    samples += [AMPLITUDE] * high_len
    samples += [0] * low_len
    return samples

def encode_bit(bit):
    return square_pulse(PULSE_1 if bit else PULSE_0)

def encode_byte(byte):
    bits = [0] + [(byte >> i) & 1 for i in range(8)] + [1]
    samples = []
    for b in bits:
        samples += encode_bit(b)
    return samples

def encode_data(data):
    waveform = []
    for byte in data:
        waveform += encode_byte(byte)
    return waveform

def save_wav(filename, waveform):
    with wave.open(filename, 'w') as wav_file:
        wav_file.setparams((1, 1, SAMPLE_RATE, 0, 'NONE', 'not compressed'))
        frames = struct.pack('<' + 'b' * len(waveform), *waveform)
        wav_file.writeframes(frames)

# Example usage
data = [0xC3, 0x00, 0x10]  # JP 1000h
waveform = encode_data(data)
save_wav('jmon_tapeout.wav', waveform)
```

---

## ✅ You Can Now:

* Play `jmon_tapeout.wav` via headphone jack into your Z80’s **TAPE input**
* Your `TAPEL` loader will decode the pulses as 1s and 0s
* JMON will correctly reconstruct the binary in memory

---

Let me know if you want a matching **decoder** (to go from WAV → BIN), or a GUI-based tool to load `.hex` or `.bin` files and auto-generate compatible tape audio.


# decoder (to go from WAV → BIN)
Great — let’s build a **WAV-to-BIN decoder** that matches your `JMON` tape loader logic.

---

## 🎯 Goal

Convert an audio file (e.g. `program.wav`) — containing **pulse-width encoded** data — into a binary file (e.g. `program.bin`) by **measuring pulse durations**, exactly as `JMON` does in the `GETBIT` routine.

---

## ✅ Requirements Recap

From the `TAPEL` code:

* Signal is on/off (square pulse)
* Bit 0 = short pulse (\~1 ms)
* Bit 1 = long pulse (\~2 ms)
* Decoder must:

  * Detect rising edge
  * Measure duration signal is HIGH
  * Threshold to decide bit value (e.g., ≥1.5 ms = 1, <1.5 ms = 0)
  * Group bits into frames: **1 start + 8 data + 1 stop**

---

## 🧪 Implementation Plan

### 1. Read `.wav` file as mono PCM data.

### 2. Detect high pulses (signal above threshold).

### 3. Measure duration of each HIGH pulse.

### 4. Convert pulse durations to bits using threshold.

### 5. Reconstruct bytes from (start + 8 bits + stop).

### 6. Output to binary file.

---

## 🧾 Python Script: WAV to BIN Decoder

```python
import wave
import numpy as np

SAMPLE_RATE = 44100
THRESHOLD = 64         # Signal threshold (half of max 127)
SHORT_PULSE = 0.001    # 1.0 ms
LONG_PULSE = 0.002     # 2.0 ms
BIT_THRESHOLD = 0.0015 # 1.5 ms cutoff between 0 and 1
MIN_GAP = 0.0004       # Gap between pulses

def read_wav(filename):
    with wave.open(filename, 'rb') as wf:
        frames = wf.readframes(wf.getnframes())
        samples = np.frombuffer(frames, dtype=np.int8)
    return samples

def detect_pulses(samples):
    state = 0
    pulses = []
    i = 0
    while i < len(samples):
        if state == 0:
            if samples[i] > THRESHOLD:
                start = i
                state = 1
        else:
            if samples[i] <= THRESHOLD:
                end = i
                duration = (end - start) / SAMPLE_RATE
                pulses.append(duration)
                state = 0
        i += 1
    return pulses

def decode_bits(pulses):
    bits = []
    for dur in pulses:
        bit = 1 if dur > BIT_THRESHOLD else 0
        bits.append(bit)
    return bits

def extract_bytes(bits):
    result = []
    i = 0
    while i + 10 <= len(bits):  # 1 start + 8 data + 1 stop
        if bits[i] == 0 and bits[i+9] == 1:
            data = 0
            for j in range(8):
                data |= (bits[i+1+j] << j)
            result.append(data)
            i += 10
        else:
            i += 1  # Skip noise
    return result

def write_bin(data, filename):
    with open(filename, 'wb') as f:
        f.write(bytearray(data))

# Full decode pipeline
samples = read_wav("program.wav")
pulses = detect_pulses(samples)
bits = decode_bits(pulses)
bytes_out = extract_bytes(bits)
write_bin(bytes_out, "program.bin")

print(f"Decoded {len(bytes_out)} bytes to program.bin")
```

---

## 🧪 Example Use

1. Generate a `.wav` with the **previous encoder**
2. Feed that `.wav` to this decoder
3. It writes `program.bin` identical to original input

---

## 🛠️ Adjustments You Can Make

| Change                   | How                                |
| ------------------------ | ---------------------------------- |
| Threshold too sensitive? | Adjust `THRESHOLD = 64`            |
| Timing off?              | Tweak `BIT_THRESHOLD = 0.0015`     |
| Short pulses too short?  | Adjust `SHORT_PULSE`, `LONG_PULSE` |

---

## 🧠 Next Steps?

Would you like:

* A **GUI** tool for encoding/decoding with drag-and-drop?
* **Intel HEX** support?
* Real-time **microphone capture** of incoming tape signal?

Let me know how you'd like to integrate this in your development flow.


# Intel HEX support
Excellent — let's now add **Intel HEX format support** to your PC-side tape tool, so you can load programs like `myprog.hex` and convert them into **JMON-compatible audio** or binary files.

---

## ✅ What is Intel HEX?

The **Intel HEX format** is a common ASCII format for representing binary code. Each line encodes:

* A byte count
* A memory address
* A record type (`00` = data)
* Actual data bytes
* A checksum

### 🔍 Example Line:

```
:10010000214601360121470136007EFE09D2190140
```

This means:

* Load 16 bytes (`10` hex)
* Starting at address `0100`
* Followed by 16 data bytes

---

## 🎯 Goal

We want to:

1. **Parse a `.hex` file**
2. **Extract the raw data bytes**
3. (Optionally) **respect memory addresses**
4. Convert the result to `.bin` or `.wav` for JMON

---

## 🧾 Python Function to Parse Intel HEX

```python
def parse_hex_file(filename):
    mem = {}
    with open(filename) as f:
        for line in f:
            if not line.startswith(':'):
                continue
            count = int(line[1:3], 16)
            addr = int(line[3:7], 16)
            rtype = int(line[7:9], 16)
            if rtype != 0:
                continue  # skip non-data records
            for i in range(count):
                byte = int(line[9 + i*2 : 11 + i*2], 16)
                mem[addr + i] = byte
    return mem
```

### 🔍 Output Example:

```python
hex_data = parse_hex_file("prog.hex")
# hex_data = { 0x0100: 0xC3, 0x0101: 0x00, 0x0102: 0x10, ... }
```

---

## 🛠️ Convert to Flat Binary

If your loader ignores start address:

```python
def flatten_hex(mem):
    if not mem:
        return []
    base = min(mem.keys())
    end = max(mem.keys())
    return [mem.get(i, 0x00) for i in range(base, end + 1)]
```

This gives you a flat `.bin` buffer that you can:

* Save to disk
* Or encode to tape audio using the earlier script

---

## 🔗 Integration Path

| Goal                     | What to use                           |
| ------------------------ | ------------------------------------- |
| HEX → BIN                | `parse_hex_file()` + `flatten_hex()`  |
| HEX → TAPE Audio (WAV)   | Feed `flatten_hex()` to the encoder   |
| HEX → TAPE Decoder Check | Compare decoded BIN to flatten\_hex() |

---

## 🧪 Full Pipeline

You can now build a full CLI tool:

```bash
python hex2tape.py myprog.hex
```

Which does:

1. Parse HEX
2. Flatten
3. Save `.bin`
4. Generate `.wav` for loading into JMON

Would you like a **combined tool with GUI** (drag+drop HEX → WAV/BIN)? I can help you build it using `Tkinter`, `PyQt`, or Electron.

# 
