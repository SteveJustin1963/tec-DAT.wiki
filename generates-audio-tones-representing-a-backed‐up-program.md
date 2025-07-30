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
