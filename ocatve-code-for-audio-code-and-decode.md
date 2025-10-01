The common term for the general class of audio data encoding formats used on early personal computers like the C64 and CPC464 is **Frequency-Shift Keying (FSK)**, or a similar variation.

However, many manufacturers developed their own **proprietary encoding schemes**, making it a complex area with no single universal format.

---

## 1. Commodore 64 (C64) - Datassette

The C64 and other Commodore machines used the **Commodore Datasette** tape drive, which employed a unique method:

* **Pulse-Length Encoding:** Instead of a simple FSK system, the Datasette used **pulse-length encoding**. Data bits were represented by a sequence of **short, medium, and long** pulses (square waves) of a specific frequency.
* **Redundancy for Reliability:** Data blocks were typically recorded **twice** on the tape, along with checksums, to increase reliability and allow the computer to correct errors by comparing the two copies.
* **Data Rate:** The original C64 Datasette was very slow, transferring data at a rate of around **50 bytes per second**. This led to the popularity of non-standard "turbo tape" software for faster loading of commercial games.

---

## 2. Amstrad CPC 464

The Amstrad CPC 464 used its own built-in cassette recorder, which also had its own encoding logic embedded in the firmware. Like many contemporary systems, it was based on **Audio Frequency-Shift Keying (AFSK)** principles, but implemented with specific frequencies and timing unique to Amstrad.

---

## 3. The De Facto Standard: Kansas City Standard (KCS)

Although the C64 and CPC had their own formats, the closest thing to an early *standard* was the **Kansas City Standard (KCS)**.

* **What it is:** KCS is an **Audio Frequency-Shift Keying (AFSK)** format developed in 1975 to provide a low-cost, reliable way to save and load data using standard audio cassette recorders.
* **Encoding:**
    * A logical **'0'** bit was represented by **four cycles of a 1200 Hz** tone.
    * A logical **'1'** bit was represented by **eight cycles of a 2400 Hz** tone.
* **Data Rate:** This yielded a very slow data rate of **300 bits per second (baud)**.
* **Users:** It was primarily adopted by many early US and European computers like the **Acorn Atom**, **Ohio Scientific**, and various **S-100 bus** systems.

In summary, the principle was generally **Frequency-Shift Keying (FSK)**—converting digital bits into audible tones—but the exact frequencies and timing pulses varied significantly between the C64/Datasette, CPC464, and the more standard KCS.