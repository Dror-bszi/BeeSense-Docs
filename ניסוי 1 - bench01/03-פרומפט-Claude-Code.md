# 03 – פרומפט ל-Claude Code (bench01)

להריץ ב-WSL מתוך `~/BeeSense` (repo הקוד), אחרי ש-`/dev/ttyACM0` קיים (ראו [[02-מהלך-הניסוי]]). להעתיק את כל הבלוק:

```text
You are working with me (Dror) on BeeSense, a 4th-year EE project at BGU: hive monitoring with
ESP32-C3 nodes. Talk to me in Hebrew; write code, comments and commit messages in English.

## Goal
Build and run a small bench experiment, "bench01", with one ESP32-C3 SuperMini connected to this PC
over USB, with an I2S MEMS microphone and an HX711 + load cells attached. The output is real measured
numbers for our preliminary report. Keep it simple and student-level: one small ESP-IDF app plus one
Python host script. Do not build the full node firmware.

## Repos and paths
- Code repo (this one): ~/BeeSense  (GitHub: Dror-bszi/BeeSense). Existing skeleton in firmware/node,
  host tools in tools/ (tools/README.md, tools/bench_hx711.py, tools/bench_fft_timing.py are placeholders).
- Docs vault (Obsidian, separate repo):
  /mnt/c/Users/drorb/Documents/dror/Universty/Electrical enginering/Project/BeeSense
  The experiment plan is in the folder "ניסוי 1 - bench01" there (README, 01-wiring, 02-procedure,
  04-results). Read it first. Also read hardware/README.md and docs/pre-report-plan.md for context.
  The vault's AGENTS.md rules apply to it.
- Commit after each working step in the code repo (git pull --rebase first; never force-push; if push
  fails, tell me).

## Hardware (already wired; ask me to confirm before the first flash)
ESP32-C3 SuperMini, powered from USB, 3.3 V logic:
- HX711: DOUT -> GPIO5, SCK -> GPIO6, VCC -> 3V3, GND. Load cells: 50 kg 3-wire half-bridge cells;
  ask me which option is wired (4 cells in a ring, 2 cells, or 1 cell + two 1 kOhm resistors).
- I2S mic MS3625 (INMP441-compatible): SD -> GPIO7, WS -> GPIO10, SCK -> GPIO20, L/R -> GND (left
  channel), VDD -> 3V3. Never 5 V.
- Avoid strapping pins GPIO2/8/9. Console is the native USB-Serial-JTAG (GPIO18/19), not UART0.
The USB port is passed to WSL with usbipd (--auto-attach); the device re-enumerates on every reset,
so expect /dev/ttyACM0 to disappear briefly. If no port is visible, tell me to run usbipd attach.

## Step 0 – environment
1. Check: `ls /dev/ttyACM*`, `idf.py --version`. If ESP-IDF is missing, install ESP-IDF v5.3.x
   (Linux prerequisites + install.sh esp32c3) and tell me what you installed. Add me to dialout if needed.
2. Python venv for tools/ with tools/requirements.txt.

## Step 1 – firmware: experiments/bench01/ (new ESP-IDF project, target esp32c3)
A simple command loop over the USB console (one command per line, replies as plain text / CSV lines,
binary only where noted). Use the official esp-dsp component for the FFT.
Commands:
- `ping` -> `pong` + firmware version.
- `scale raw N` -> N raw HX711 readings (24-bit, gain 128, 10 SPS), one per line with a ms timestamp.
- `scale tare`, `scale cal <grams>` (store offset and counts/g in NVS), `scale read N` -> grams.
- `mic rec <seconds>` -> record I2S at 16 kHz (32-bit slots, 24-bit data, left channel), convert to
  int16, low-pass + decimate by 8 to 2 kHz on the C3, send as a binary block with a short text header
  (sample rate, count) so the host can parse it.
- `mic bands` -> record 10 s, compute Welch spectrum on the C3 (1024-point Hann, 50% overlap, Q15
  fixed-point FFT via esp-dsp), sum into 24 log-spaced bands between 50 and 800 Hz, print the 24
  normalized energies e_k and the total power.
- `fft bench` -> time one 1024-point Q15 FFT and one full 10 s Welch (us), using esp_timer; also
  report the float FFT time for comparison.
Keep the code short and readable, with a README.md explaining wiring and commands.

## Step 2 – host script: tools/bench01.py
Talks to the board with pyserial, saves every run to tools/results/bench01/<date>/ (CSV + PNG),
and prints a summary. Subcommands:
- `scale-noise`: 200 raw readings with no load -> mean, std (counts and grams).
- `scale-cal`: interactive: tare, ask me to put a known mass (I will weigh it on a kitchen scale),
  calibrate; then ask for 2-3 more masses, each placed 3 times -> linearity error in grams; plot.
- `scale-drift --minutes 30`: constant load, one reading per 10 s -> drift in grams; plot.
- `mic-tones`: ask me to play tones from my phone (110, 250, 440, 800 Hz), record 5 s each, plot
  spectra, report the detected peak vs. the played frequency.
- `mic-noise`: 10 s in a quiet room -> noise floor spectrum and the 24 bands; also compare the
  on-board `mic bands` result with the same computed in numpy (should agree within ~1 dB).
- `fft`: run `fft bench` 10 times -> mean/min/max.

## Step 3 – results
Write tools/results/bench01/RESULTS.md with a table: test | result (number + unit) | pass/fail vs.
target | notes. Targets from the report: weight change error <= +-20 g over 30 min; FFT fast enough
to finish well within the ~10 s awake window. Then fill the table in the vault file
"ניסוי 1 - bench01/04-תוצאות.md" (follow the vault's AGENTS.md) so we can put the numbers in the
report's "Progress since the PDR" table.

## How to work
- Go step by step; after each step tell me in Hebrew what works and what I need to do physically
  (place a weight, play a tone, reconnect USB).
- If a reading looks wrong (all zeros, saturated, 0xFFFFFF from HX711, silent mic), stop and help me
  debug the wiring before continuing (see the troubleshooting table in 02-מהלך-הניסוי.md).
- Report numbers honestly, including bad ones.
```
