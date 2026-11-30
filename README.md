# PHY1030 Virtual Oscilloscope Bench

An interactive bench for PHY1030 Session 4 (Oscilloscopes). It has a four-channel oscilloscope laid out like the lab's **Tektronix TBS1104** and two waveform generators laid out like the **Keithley 3390**. Everything is in a single self-contained `index.html`, with no build step and no external libraries.

## Publish with GitHub Pages

1. Create a new **public** repository on GitHub, e.g. `phy1030-scope`.
2. Upload `index.html` and this `README.md` (Add file → Upload files → Commit).
3. Go to **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After about a minute the bench is live at `https://<your-username>.github.io/phy1030-scope/`.

## Embed in a Canvas page

In the Canvas page editor, open the **HTML editor** (`</>`) and paste:

```html
<iframe src="https://<your-username>.github.io/phy1030-scope/?embed=1"
        title="PHY1030 virtual oscilloscope bench"
        width="100%" height="1600" style="border:0;" loading="lazy"
        allow="fullscreen"></iframe>
<p><a href="https://<your-username>.github.io/phy1030-scope/" target="_blank" rel="noopener">Open the virtual oscilloscope bench in a new tab</a></p>
```

`?embed=1` hides the page title. The **Set up for** bar stays visible, so students can switch between Power on, Tasks 1–2, Task 3, Task 4, Task 5 and the mystery signal inside Canvas. Each button reloads the bench with that setup and shows a one-line reminder of what to do. Keep the "new tab" link: the instruments are easier to use at full width.

## Start-up setups (match the script's tasks)

Students choose these with the **Set up for** bar. You can also link straight to one by adding it to the address (combine with `&`, e.g. `?embed=1&preset=task4`):

| Setup | What it does |
|---|---|
| *(none)* | Power-on state: scope default setup; both generators at 1 kHz, 100 mVpp, 0 V offset, 50 Ω load, **output off**. |
| `preset=task1` | Gen A as in Task 1 step 4: 1 kHz, 100 mVpp, 100 mV offset, output on. Students adjust the scope themselves. |
| `preset=task3` | 1 kHz, 100 mVpp, Auto Set already pressed (triggering task). |
| `preset=task4` | 1 kHz, 10 mVpp, Auto Set pressed. The trace is visibly noisy (scope noise ≈ 1 mV rms). |
| `preset=task5` | Both generators at 1 kHz, 100 mVpp, outputs on and the 10 MHz reference linked. Gen B starts with an unknown phase offset, so students must use **Adj Phase**. |
| `noise=20` (or `noiseA=`, `noiseB=`) | Adds that many mV rms of noise to Gen A's (or B's) signal. It combines with a preset, e.g. `?preset=task3&noise=20`. |
| `preset=mystery` | Hidden-signal challenge: measure frequency and Vpp, then get feedback on agreement with your uncertainty. |

## What is modelled

**Oscilloscope (TBS1104 layout)**
- Four channels (CH1 yellow, CH2 blue, CH3 magenta, CH4 green). Pressing a channel's menu button while its menu is open turns that channel off.
- Readouts as in the lab manual's Figure 4.2: "Trig'd" and M Pos at the top; channel scales, timebase, trigger source/slope/level and the frequency counter at the bottom.
- 2500-point record, 8-bit resolution (25 levels/div), clipping beyond ±5 div (measurements flagged with `?`).
- Measure: five slots, each with Source and Type (Freq, Period, Mean, Pk-Pk, Cyc RMS, Min, Max, Rise Time, Fall Time, Pos Width, Neg Width).
- Cursor: Type (Amplitude/Time), Source, Δ, and Cursor 1 / Cursor 2 selection. The multipurpose knob's green light comes on when it moves a cursor, and cursors can also be dragged on the screen.
- Acquire: Sample, Peak Detect, Average (4/16/64/128).
- Trigger: edge; source CH1–4; rising/falling slope; Auto/Normal mode; AC, DC, Noise Reject, HF Reject and LF Reject coupling. Also Set to 50 %, Force Trig and the trigger-frequency counter.
- Display: vectors/dots, persistence, YT/XY. Math: CH1 − CH2 and similar.
- Roll (scan) mode from 100 ms/div.

**Generators (3390 layout)**
- Waveform keys: Sine, Square, Ramp, Pulse, Noise (Arb is shown but not used).
- Freq / Ampl / Offset softkeys, numeric keypad with unit softkeys, knob with ◀ ▶ digit cursor, and Units (Vpp/Vrms).
- **Output** key, off at power-on as on the real instrument.
- Utility → Output Setup: Load 50 Ω / High Z (switching doubles the displayed values while the output stays the same), Normal/Invert, Adj Phase.
- Generator B is "shared with another group". Without the 10 MHz reference link, its clock differs by 15 ppm, so a Lissajous figure slowly rotates.

**Add noise to the signal (bench option)**
- Below the generators, two sliders (0–100 mV rms) add random noise to the Gen A → CH1 and Gen B → CH2 signals. The real 3390 can't do this, so it is presented as a separate bench option. The noise is band-limited to 100 kHz and only present while that generator's output is on.
- The trigger sees the noise too. On a 200 mVpp, 1 kHz sine (64 averages, Set to 50 %):

| Added noise | DC trigger | Noise Reject |
|---|---|---|
| 10 mV rms | 183 mVpp (mostly stable) | 206 mVpp |
| 20 mV rms | 68 mVpp (mis-triggers, averages away) | 211 mVpp |
| 40 mV rms | 89 mVpp | 187 mVpp |

**Behaviour checked against the Session 4 script**
- Task 2: 100 mVpp set on the generator reads 200 mVpp on the scope (50 Ω setting into the 1 MΩ input).
- Task 3: moving the trigger level outside the waveform gives an untriggered display; the falling slope inverts the view.
- Task 4: at 10 mVpp the trace is noisy. Set to 50 % triggers stably, and averaging 4/16/64 recovers the sine. With the trigger moved into the noise, the averaged signal washes out. Noise Reject helps with a noisy trigger.
- Task 5: XY mode gives an ellipse until the phase is adjusted. 45° gives y₀/y_max = sin 45°.

It is a teaching simulation: the layouts follow the lab's instruments, but this is not the manufacturers' firmware.
