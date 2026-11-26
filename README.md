# SDR labs with GNU Radio

Two software-defined radio labs I did in GNU Radio during the second year of my BUT in Networks &
Telecommunications (IUT Auxerre, 2024-2025):

1. [`meteor-m2-reception/`](meteor-m2-reception/): demodulating a recorded pass of the Meteor-M2 weather satellite
   (LRPT downlink at 137.9 MHz) step by step, from the raw IQ file to soft symbols, then to MSU-MR images.
2. [`ofdm-433mhz-link/`](ofdm-433mhz-link/): building an OFDM transmitter, sending a PNG file over the air at
   433 MHz with an ADALM-Pluto and receiving it with an RTL-SDR dongle.

Each folder holds the GNU Radio Companion flowgraphs (`.grc`) and the Python scripts GRC generated from them
(`.py`), plus a few screenshots and results.

## Software and hardware

- GNU Radio 3.10 (the scripts were generated with 3.10.1.1) with the Qt GUI blocks
- `gr-iio` for the ADALM-Pluto sink and `gr-osmosdr` for the RTL-SDR source (OFDM lab only)
- [SatDump](https://github.com/SatDump/SatDump) to turn the Meteor soft symbols into images
- Hardware for the OFDM lab: ADALM-Pluto (transmitter), RTL-SDR dongle (receiver), a Rigol spectrum analyser for
  the measurements

## 1. Meteor-M2 LRPT reception

The input is an IQ recording of a Meteor-M2 pass (complex float, 2.4 MS/s) that the teachers provided on the lab
computers. According to the metadata written by the decoder (`images/dataset.json`), the satellite was
METEOR-M2-3 and the pass was on 19 March 2024 around 09:43 UTC. The recording itself is not in this repository.

The lab builds the receiver in stages, one flowgraph per question:

| Flowgraph | What it does |
|---|---|
| `I2` | Reads the IQ file and shows its spectrum and waterfall around 137.9 MHz. |
| `I3` | Simulation: random bytes, differential QPSK modulator (2 samples per symbol, excess bandwidth 0.35), Gaussian noise set by a slider, then constellation and eye diagram. Shows how the eye closes as the noise grows. |
| `I32` | Sends a single impulse through a low-pass FIR (144 kS/s, cutoff 36 kHz, 1 kHz transition, Hamming window) to look at its impulse and frequency response. |
| `I32_after_Taps` | Same impulse through the low-pass filter and through a root-raised-cosine filter (72 ksymbols/s, 361 taps). A drop-down selects the roll-off: 0.01, 0.35, 0.7 or 1. |
| `before_doppler` | Real signal: rational resampler from 2.4 MS/s to 144 kS/s (2 samples per symbol at 72 ksymbols/s), matched RRC filter (roll-off 0.7), then spectrum, eye diagram and constellation. |
| `doppler` | Resamples to 144 kS/s, decimates by 8 and shows a waterfall 18 kHz wide to see the carrier drift caused by the satellite's motion. |
| `synchro` | Resampler, RRC filter, then a 4th-order Costas loop (loop bandwidth 0.015) to lock the carrier phase and frequency. |
| `décodage` | Full chain: resampler, RRC, Costas loop, symbol synchroniser (Mueller and Müller timing error detector, MMSE 8-tap interpolator), QPSK soft decoder, clipping to [-1, 1] and conversion to signed 8-bit. The soft symbols are written to `image<date>.s`. |

So the decoding chain is:

```
IQ file (2.4 MS/s) -> resampler (144 kS/s) -> RRC matched filter -> Costas loop (carrier)
  -> symbol sync (timing) -> soft QPSK decision -> int8 soft symbols (.s) -> SatDump -> MSU-MR images
```

The `.s` file was then loaded into SatDump (METEOR M2-x LRPT pipeline), which does the frame sync, the Viterbi and
Reed-Solomon decoding and builds the MSU-MR imager products.

### Results

Doppler shift seen on the waterfall. The upper waterfall is the raw file, the lower one the resampled and
decimated signal (see known issues about the titles). In my report I read the drift as lying between about -1 kHz
and -0.5 kHz.

![Doppler waterfall](meteor-m2-reception/images/doppler-waterfall.jpg)

Spectrum, eye diagram and constellation after the RRC filter and the Costas loop (`synchro`):

![Constellation after the Costas loop](meteor-m2-reception/images/costas-loop-constellation.png)

Two of the MSU-MR images SatDump produced from the soft symbols: an RGB composite of channels 2-2-1 and the
MCIR composite with map overlay, both geometrically corrected. The strips are short (264 lines) because the
recording only covers part of the pass.

![MSU-MR RGB 221, corrected](meteor-m2-reception/images/msu-mr-rgb221-corrected.jpg)

![MSU-MR MCIR, corrected, with map overlay](meteor-m2-reception/images/msu-mr-mcir-corrected-map.jpg)

My lab report (in French, with all the screenshots) is in
[`meteor-m2-reception/docs/lab-report-fr.pdf`](meteor-m2-reception/docs/lab-report-fr.pdf).

### How to run it

1. Get an LRPT IQ recording of a Meteor-M2 pass at 2.4 MS/s (complex float32).
2. Open the `.grc` files in GNU Radio Companion and change the path of the File Source block (it still points to
   the lab computer, `/home/etudiants/Bureau/Data Meteor/...`).
3. Run `décodage.grc`. It writes `image<date>.s` in the working directory.
4. Open that file in SatDump with the METEOR M2-x LRPT pipeline, using the soft-symbol file as input.

## 2. OFDM link at 433 MHz

| Flowgraph | What it does |
|---|---|
| `TP2` | OFDM transmitter built by hand: random bytes, QPSK mapping, packets of 32 symbols, carrier allocator (128-point FFT, carriers -16 to -1 and 1 to 16), IFFT, 16-sample cyclic prefix, then the ADALM-Pluto at 433 MHz, 2 MS/s. Used to look at single subcarriers, their spacing and the occupied bandwidth on the spectrum analyser. |
| `TP2_réelle` | Real transmission: reads a PNG file, cuts it into 64-byte packets and sends them through GNU Radio's OFDM Transmitter block (64-point FFT, 16-sample cyclic prefix, 48 data carriers and 4 pilots, BPSK header, QPSK payload) on the Pluto at 433 MHz. |
| `TP2_réception-réelle` | Receiver: RTL-SDR at 433 MHz, 2 MS/s, through the OFDM Receiver block with the same parameters. The decoded bytes are written to `Image<date>.png`. |

The carrier layout, pilots and sync words in the last two flowgraphs are GNU Radio's defaults for a 64-point OFDM
(close to 802.11a). The OFDM blocks add a CRC to each packet and the receiver drops packets whose CRC fails.

### Results

Spacing between two subcarriers measured on the spectrum analyser with the `TP2` flowgraph. The expected value is
2 MS/s / 128 = 15.625 kHz; the delta marker reads 14 kHz.

![Subcarrier spacing](ofdm-433mhz-link/images/ofdm-subcarrier-spacing.png)

Occupied bandwidth with all the carriers allocated (delta marker: 566.7 kHz):

![OFDM spectrum](ofdm-433mhz-link/images/ofdm-spectrum-occupied-bandwidth.png)

For the receptions below, the file we sent was a screenshot. All the received files have a size that is a multiple of 64 bytes, which fits
with whole packets being dropped. Some receptions came out almost complete, others broke after the first lost
packet. The two images below were re-saved with Pillow so that a browser can open them, because the raw received
files are truncated.

| Good reception | Broken reception |
|---|---|
| ![Received image](ofdm-433mhz-link/images/received-image-ok.png) | ![Corrupted image](ofdm-433mhz-link/images/received-image-corrupted.png) |

### How to run it

Connect the Pluto and the RTL-SDR, change the File Source path in `TP2_réelle.grc` to the file you want to send,
start the receiver first, then the transmitter. Transmitting at 433 MHz is only allowed within the limits of the
ISM band rules of your country; we worked at short range in the lab.

## Known issues

- The Meteor recording is not included, and the File Source blocks use absolute paths from the lab computers.
- In `doppler`, the waterfall titles say "Sans rrc filter" (without RRC filter) and "RRC filter", but there is no
  RRC filter in that flowgraph: the first one shows the raw file, the second one the resampled and decimated signal.
  The first waterfall is also drawn with an 18 kHz span while the file is at 2.4 MS/s, so its frequency axis is
  wrong.
- In `synchro`, the `deltaf` slider is not connected to any block; the Costas loop does the frequency correction.
- In `TP2_réelle`, the `ampli` slider is not connected either; the gain before the Pluto is fixed at 0.3.
- In `TP2`, the `samp_rate` variable is 3 MS/s while the Pluto runs at 2 MS/s, so the frequency axis of the GUI
  spectrum is off. The IFFT block also keeps GRC's default Blackman-Harris window, where an OFDM modulator would
  normally use a rectangular one.
- There is no bit error rate or packet loss measurement: the results are the screenshots and decoded files above.
- Window titles were left at GRC's default ("Not titled yet"), and comments and some names are in French.

## Files

```
meteor-m2-reception/
  flowgraphs/   .grc flowgraphs and generated .py scripts
  images/       screenshots, MSU-MR images, decoder metadata
  docs/         lab report (French, PDF)
ofdm-433mhz-link/
  flowgraphs/   .grc flowgraphs and generated .py scripts
  images/       spectrum analyser screenshots, received images
```

## Author

Antoine Blondeau, now an embedded systems engineering student at ENSTA.