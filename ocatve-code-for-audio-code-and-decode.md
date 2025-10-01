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


That's a fantastic retro-computing project! Using a modern PC's sound card to handle the cassette I/O for an old Z80 SBC (Single Board Computer) is definitely feasible and a very common approach in the retro-community.

It is challenging, but not prohibitively difficult, as Octave (and its functions, often similar to MATLAB) has excellent signal processing capabilities.

The overall difficulty lies in precisely implementing the encoding and decoding logic, especially handling the synchronization and timing jitter inherent in analog cassette playback.

I've put together an Octave script that provides the framework for both generating (sending) and analyzing (receiving) data using the Kansas City Standard (KCS) as an example, since it's a well-documented FSK format.

The functions below use Octave's file I/O (audioread/audiowrite) which is the most reliable way to interface with the PC's audio system. You would need to use a physical cable connecting your sound card's Headphone Out to the SBC's Tape In, and the SBC's Tape Out to the PC's Mic/Line In.

Here is the essential Octave script:
Kansas City Standard (KCS) Encoder/Decoder Framework
Oct 1, 2:47 PM​

It's a challenging but rewarding process! Here are a few key points on the difficulty:

    Synchronization is Hard: The decode_kcs_file function I provided uses a simplified approach to find the bits. In reality, the tape speed isn't perfectly constant. A robust decoder needs a sophisticated Phase-Locked Loop (PLL) or an equivalent algorithm to constantly measure the incoming frequency and adjust the sampling window for each bit, ensuring the data is read correctly despite tape speed fluctuations.

    Noise and Jitter: Cassette tapes introduce noise, distortion, and signal dropouts. The decoding process requires good filtering (like the bandpass filter shown) to isolate the 1200 Hz and 2400 Hz tones accurately.

    Real-Time vs. File-Based: The included script uses file-based I/O (audioread/audiowrite), which is reliable but requires you to record the SBC's output to a .wav file first, and then run the decoding script. Achieving true real-time I/O (where Octave listens and decodes as the SBC plays) is much harder and often requires specific, non-standard Octave/MATLAB toolboxes or libraries.

Let me know if you would like to adjust this script to handle a different format (like the C64's more complex pulse-length encoding) or if you want to explore the concept of the FFT frequency detection in more detail!




```
# Octave Script for Cassette Data I/O (Kansas City Standard - KCS)
# This script demonstrates how to generate audio data (ENCODE) 
# and how to read/analyze audio data (DECODE) for communication
# with a Z80 SBC using the sound card.

pkg load signal;  # Ensure the signal package is loaded for analysis functions

# --- Configuration ---
Fs = 44100;       # Sample rate (Hz). Standard CD quality. Higher is better for precision.
BaudRate = 300;   # KCS standard data rate (bits per second)
T_bit = 1/BaudRate; # Time duration of a single bit (seconds, ~3.33ms)

# KCS Frequencies
F_mark = 2400;    # Frequency for '1' bit (Mark)
F_space = 1200;   # Frequency for '0' bit (Space)
Cycles_mark = 8;  # 8 cycles of 2400Hz per bit
Cycles_space = 4; # 4 cycles of 1200Hz per bit

# --- Part 1: Encoding (Digital Data to Audio Tone) ---

function audio_out = generate_tone(frequency, duration, Fs)
    # Generates a sine wave tone
    t = 0:(1/Fs):(duration - 1/Fs);
    audio_out = sin(2 * pi * frequency * t);
endfunction

function audio_signal = encode_kcs_byte(byte_value, Fs, T_bit, F_mark, F_space)
    # Encodes a single byte (8 data bits) using KCS format (1 start, 8 data, 2 stop bits)
    
    # 1. Byte Format: 
    # KCS uses 1 Start (0), 8 Data (LSB first), 2 Stop (1) = 11 bits total
    
    # Extract 8 data bits (LSB first)
    data_bits = zeros(1, 8);
    for i = 1:8
        data_bits(i) = bitand(bitshift(byte_value, -(i-1)), 1);
    end

    # Total bit sequence: [Start, Data(LSB to MSB), Stop, Stop]
    bit_sequence = [0, data_bits, 1, 1];
    
    audio_signal = [];
    
    for bit = bit_sequence
        if bit == 1 # Mark (2400 Hz)
            tone = generate_tone(F_mark, T_bit, Fs);
        else        # Space (1200 Hz)
            tone = generate_tone(F_space, T_bit, Fs);
        endif
        audio_signal = [audio_signal, tone];
    end
endfunction

function generate_kcs_file(data_array, Fs, T_bit, F_mark, F_space, filename)
    # Generates a KCS WAV file from an array of bytes (0-255)
    
    printf("Generating KCS Audio for %d bytes...\n", length(data_array));
    
    # KCS preamble (min 5 seconds of Marks '1' for synchronization)
    Preamble_duration = 6; # 6 seconds of Mark
    Preamble = generate_tone(F_mark, Preamble_duration, Fs);
    
    full_audio = Preamble;
    
    for byte = data_array
        encoded_byte = encode_kcs_byte(byte, Fs, T_bit, F_mark, F_space);
        full_audio = [full_audio, encoded_byte];
    end

    # Normalize volume and save to WAV file
    full_audio = full_audio / max(abs(full_audio));
    audiowrite(filename, full_audio, Fs);
    printf("Successfully wrote KCS audio to: %s\n", filename);
endfunction

# Example Usage: Generate an audio file to send data 'H', 'E', 'L', 'L', 'O'
data_to_send = double('HELLO'); # ASCII values: 72, 69, 76, 76, 79
generate_kcs_file(data_to_send, Fs, T_bit, F_mark, F_space, 'data_out.wav');

# --- Part 2: Decoding (Audio Tone to Digital Data) ---

function decoded_data = decode_kcs_file(filename, Fs, T_bit, F_mark, F_space)
    # Reads a WAV file and attempts to decode KCS data
    
    printf("\nReading and decoding KCS audio from: %s\n", filename);
    
    [audio_in, Fs_actual] = audioread(filename);
    if (Fs_actual != Fs)
        warning("Actual sample rate (%d) does not match expected (%d). Resampling is complex, proceeding with risk.", Fs_actual, Fs);
        # In a real application, you would need to resample the audio here.
    endif
    
    # --- Step 1: Find the Start of Data (Preamble Detection) ---
    
    # Use a simple filter/detector for the Mark frequency (2400Hz)
    # Design a narrow bandpass filter centered at F_mark
    w_low = F_mark - 100;
    w_high = F_mark + 100;
    [b, a] = butter(4, [w_low, w_high] / (Fs/2), 'bandpass');
    
    filtered_mark = filter(b, a, audio_in);
    energy_mark = filtered_mark.^2;
    
    # Find the start of the sustained 2400Hz preamble
    # This part is highly dependent on tape quality and noise, but we look for a high energy section.
    start_index = find(energy_mark > (0.1 * max(energy_mark)), 1, 'first'); 
    
    if isempty(start_index)
        error("Could not find a strong 2400Hz preamble signal. Check audio input.");
        decoded_data = [];
        return;
    endif
    
    printf("Preamble detected starting around sample %d.\n", start_index);
    
    # We skip past the preamble (e.g., skip 5 seconds) to reach the actual data stream
    skip_samples = 5 * Fs;
    data_start_index = start_index + skip_samples;
    
    # --- Step 2: Bit-by-Bit Demodulation (Simplified) ---
    
    # Since KCS is 300 baud, each bit is T_bit long.
    samples_per_bit = round(Fs * T_bit);
    
    # Start looking for the first Start Bit (0) after the preamble
    
    # NOTE: KCS is asynchronous, meaning the receiver (your SBC/Octave code) 
    # must re-synchronize to the start bit (a 1200Hz tone) of the first byte.
    
    # A complete, robust implementation requires complex Phase-Locked Loops (PLLs) 
    # or autocorrelation to precisely find the start of each bit cycle.
    
    # For demonstration, we'll implement a simple frequency detector on fixed segments.
    
    
    current_sample = data_start_index;
    decoded_bytes = [];
    
    while (current_sample + 11 * samples_per_bit < length(audio_in))
        byte_bits = zeros(1, 11); # 1 Start, 8 Data, 2 Stop
        
        # Look for the start bit (1200 Hz tone)
        # In a real decoder, you'd scan sample by sample here until you lock onto the 
        # start of a 1200Hz pulse. For simplicity, we assume we hit the start of a frame.
        
        # Iterate over the 11 bits of one frame (Start, Data, Stop)
        for i = 1:11
            segment = audio_in(current_sample : current_sample + samples_per_bit - 1);
            
            # Simple frequency detection using FFT
            N = length(segment);
            Y = abs(fft(segment .* hamming(N))); # Apply a window function
            P2 = Y(1:N/2+1);
            f = Fs*(0:(N/2))/N;
            
            # Find energy near 1200Hz and 2400Hz
            idx_1200 = find(f >= (F_space-100) & f <= (F_space+100));
            idx_2400 = find(f >= (F_mark-100) & f <= (F_mark+100));

            energy_1200 = sum(P2(idx_1200));
            energy_2400 = sum(P2(idx_2400));
            
            # Demodulate bit: Mark (1) or Space (0)
            if energy_2400 > energy_1200 * 2 # Check if 2400Hz is significantly stronger
                bit = 1; # Mark
            elseif energy_1200 > energy_2400 * 2
                bit = 0; # Space
            else
                # printf("Warning: Uncertain bit at sample %d. F1200: %f, F2400: %f\n", current_sample, energy_1200, energy_2400);
                # Defaulting to 1 to finish frame or break/return error
                bit = 1; 
            endif
            
            byte_bits(i) = bit;
            current_sample += samples_per_bit;
        end
        
        # Check frame validity: Start bit must be 0, Stop bits must be 1
        if (byte_bits(1) == 0 && byte_bits(10) == 1 && byte_bits(11) == 1)
            # Valid frame, extract data bits (bits 2 through 9)
            data_bits = byte_bits(2:9);
            
            # Convert 8 data bits (LSB first) back to a byte value
            byte_value = 0;
            for i = 1:8
                byte_value += data_bits(i) * 2^(i-1);
            end
            decoded_bytes = [decoded_bytes, byte_value];
        else
            # Error: Frame sync lost or invalid stop/start bits
            printf("Lost sync or invalid frame at sample %d. Start:%d, Stop1:%d, Stop2:%d\n", current_sample, byte_bits(1), byte_bits(10), byte_bits(11));
            # In a full program, you would search for the next start bit here
            break; 
        endif
    end
    
    decoded_data = decoded_bytes;
endfunction

# Example Usage: Decode the file we just created
decoded_bytes = decode_kcs_file('data_out.wav', Fs, T_bit, F_mark, F_space);

# Print the result
if !isempty(decoded_bytes)
    printf("Decoded Data (ASCII): %s\n", char(decoded_bytes));
    printf("Decoded Data (Numeric): %s\n", num2str(decoded_bytes));
endif

# IMPORTANT NOTE ON REAL-TIME I/O: 
# The decoding function above is *not* real-time. It requires the entire WAV file 
# to be saved first. For true real-time I/O, you would need to use Octave's 
# audio-related packages (like the 'audio' package with its 'audiorecord' function, 
# if available and configured) to grab samples from the input buffer continuously,
# which is significantly more complex than file-based processing.

```


