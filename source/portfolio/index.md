---
title: Portfolio
date: 2026-10-25 22:00:00
comments: false
aside: false
top_img: false
---

<style>
.pf { --pf-line: rgba(127,127,127,.28); --pf-soft: rgba(127,127,127,.08); --pf-mute: #8a8f98; font-size: 18px; line-height: 1.7; }
.pf p { margin: 0 0 .6em; }
.pf a { text-decoration: none; }
.pf-hero { padding: 6px 0 18px; border-bottom: 1px solid var(--pf-line); margin-bottom: 22px; }
.pf-hero h1 { font-size: 2.2em; margin: 0 0 2px; border: 0; padding: 0; }
.pf-hero .pf-role { font-size: 1.2em; color: var(--pf-mute); margin-bottom: 12px; }
.pf-links { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
.pf-links a { display: inline-flex; align-items: center; gap: 7px; border: 1px solid var(--pf-line); border-radius: 999px; padding: 6px 16px; font-size: .95em; }
.pf-links a.pf-gh-main { background: #24292f; border-color: #24292f; color: #fff !important; font-weight: 600; }
[data-theme="dark"] .pf-links a.pf-gh-main { background: #f0f3f6; border-color: #f0f3f6; color: #1f2328 !important; }
.pf-ico { width: 1.1em; height: 1.1em; flex: none; }
a.pf-gh { display: inline-flex; align-items: center; gap: 5px; border: 1px solid var(--pf-line); border-radius: 999px; padding: 1px 10px; font-size: .95em; vertical-align: middle; }
a.pf-gh:hover, .pf-links a:hover { border-color: currentColor; }
.pf-chips { display: flex; flex-wrap: wrap; gap: 6px; margin: 6px 0; }
.pf-chip { background: var(--pf-soft); border: 1px solid var(--pf-line); border-radius: 4px; padding: 2px 10px; font-size: .88em; white-space: nowrap; }
.pf-badge { display: inline-block; border-radius: 4px; padding: 1px 9px; font-size: .85em; font-weight: 600; vertical-align: middle; }
.pf-ok { background: rgba(46,160,67,.16); color: #2ea043; }
.pf-wip { background: rgba(210,153,34,.18); color: #c38a12; }
.pf-design { background: rgba(56,139,253,.16); color: #388bfd; }
#page .page-title { display: none; }
.pf-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 10px; margin: 10px 0 26px; }
@media (max-width: 900px) { .pf-grid { grid-template-columns: repeat(2, 1fr); } }
.pf-card { display: block; border: 1px solid var(--pf-line); border-radius: 8px; overflow: hidden; color: inherit !important; transition: transform .15s; }
.pf-card:hover { transform: translateY(-2px); }
.pf-card img { width: 100%; aspect-ratio: 4 / 3; object-fit: cover; margin: 0 !important; display: block; }
.pf-card div { padding: 8px 10px 10px; font-size: .95em; line-height: 1.4; }
.pf-card b { font-weight: 600; display: block; margin-bottom: 4px; }
.pf-proj { border: 1px solid var(--pf-line); border-radius: 10px; padding: 18px 20px 12px; margin: 0 0 22px; }
.pf-proj h2 { margin: 0 0 4px !important; padding: 0 !important; border: 0 !important; font-size: 1.55em; }
.pf-proj h2::before { display: none !important; }
.pf-meta { color: var(--pf-mute); font-size: .95em; margin-bottom: 8px; }
.pf-gal { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 10px; margin: 12px 0; }
.pf-gal4 { grid-template-columns: repeat(4, 1fr); }
.pf-gal3 { grid-template-columns: repeat(3, 1fr); }
.pf-gal figure.pf-wide { grid-column: 1 / -1; }
@media (max-width: 760px) { .pf-gal4, .pf-gal3 { grid-template-columns: repeat(2, 1fr); } }
.pf-gal figure { margin: 0; }
.pf-gal img { width: 100%; border-radius: 6px; margin: 0 !important; }
.pf-gal figcaption { font-size: .88em; color: var(--pf-mute); text-align: center; margin-top: 3px; }
.pf-cols { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
@media (max-width: 760px) { .pf-cols { grid-template-columns: 1fr; } .pf-proj { padding: 14px 12px 8px; } }
.pf h3 { font-size: .95em !important; margin: 10px 0 6px !important; color: var(--pf-mute); text-transform: uppercase; letter-spacing: .04em; }
.pf ul { margin: 0 0 8px; padding-left: 1.2em; }
.pf li { margin: 3px 0; font-size: 1em; }
.pf-note { background: var(--pf-soft); border-left: 3px solid #388bfd; border-radius: 4px; padding: 12px 16px; margin: 8px 0 10px; font-size: 1em; }
.pf-skills { display: grid; grid-template-columns: 150px 1fr; gap: 8px 14px; align-items: start; font-size: 1em; }
@media (max-width: 760px) { .pf-skills { grid-template-columns: 1fr; gap: 2px; } .pf-skills > span { margin-top: 8px; } }
.pf-skills > span, .pf-skills > div { font-size: 1em; line-height: 1.6; }
.pf-skills > span { color: var(--pf-mute); font-weight: 600; }
</style>

<div class="pf">
<div class="pf-hero">
<h1>Xiangyu Miao</h1>
<div class="pf-role">Embedded hardware and firmware</div>
<p>I'm a junior in Electronic Science and Technology at Zhejiang University, working on embedded hardware from the schematic to the firmware. Most of what is on this page I designed, soldered and debugged myself.</p>
<div class="pf-links"><a class="pf-gh-main" href="https://github.com/xiaomiao321"><svg class="pf-ico" viewBox="0 0 16 16" aria-hidden="true"><path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>github.com/xiaomiao321</a><a href="mailto:xiaomiao2026@gmail.com"><svg class="pf-ico" viewBox="0 0 16 16" aria-hidden="true"><path fill="currentColor" d="M1.75 2h12.5c.97 0 1.75.78 1.75 1.75v8.5A1.75 1.75 0 0114.25 14H1.75A1.75 1.75 0 010 12.25v-8.5C0 2.78.78 2 1.75 2zM1.5 5.06v7.19c0 .14.11.25.25.25h12.5c.14 0 .25-.11.25-.25V5.06L8.4 9.03a.75.75 0 01-.8 0L1.5 5.06zm13-1.4V3.75a.25.25 0 00-.25-.25H1.75a.25.25 0 00-.25.25v-.09L8 7.56l6.5-3.9z"/></svg>xiaomiao2026@gmail.com</a></div>
</div>

<div class="pf-grid">
<a class="pf-card" href="#glove"><img src="img/srtp2_stim_real.jpg" alt="Stimulation board"><div><b>Tremor Glove Boards</b><span class="pf-badge pf-ok">v2 bench-tested</span></div></a>
<a class="pf-card" href="#badge"><img src="img/badge_unit.jpg" alt="Assembled voice recorder badge"><div><b>Voice Recorder Badge</b><span class="pf-badge pf-ok">5 units assembled</span></div></a>
<a class="pf-card" href="#breadboard"><img src="img/bb_rows.jpg" alt="Smart breadboard touch screen"><div><b>Smart Breadboard</b><span class="pf-badge pf-ok">Board verified</span></div></a>
<a class="pf-card" href="#lamp"><img src="img/lamp_robot.jpg" alt="Lamp robot"><div><b>Desk Lamp Motor Controller</b><span class="pf-badge pf-ok">Board tested</span></div></a>
<a class="pf-card" href="#temp"><img src="img/temp_v2_display.jpg" alt="Alarm controller"><div><b>PT100 Alarm Controller</b><span class="pf-badge pf-ok">Delivered</span></div></a>
<a class="pf-card" href="#drone"><img src="img/drone.jpg" alt="Quadcopter"><div><b>Quadcopter Flight Controller</b><span class="pf-badge pf-wip">Bench-tested</span></div></a>
<a class="pf-card" href="#clock"><img src="img/clock_front.jpg" alt="ESP32 clock"><div><b>ESP32-C3 IoT Clock</b><span class="pf-badge pf-ok">Completed</span></div></a>
</div>

<div class="pf-proj" id="glove">
<h2>Tremor Assessment and Intervention Glove</h2>
<div class="pf-meta">SRTP research project, <a href="https://person.zju.edu.cn/en/panyun">Prof. Yun Pan's lab</a>, Mar 2026 to present &nbsp; Sole board and firmware designer &nbsp; <span class="pf-badge pf-ok">v2 bench-tested</span> &nbsp; <a class="pf-gh" href="https://github.com/xiaomiao321/SRTP"><svg class="pf-ico" viewBox="0 0 16 16" aria-hidden="true"><path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>Source on GitHub</a></div>
<p>A wearable glove that measures hand tremor and applies transcutaneous electrical stimulation. Two stacked boards connected over SPI. Research prototype, no medical claims.</p>
<div class="pf-chips"><span class="pf-chip">nRF52832 BLE</span><span class="pf-chip">NNC6121</span><span class="pf-chip">4-layer and 6-layer PCB</span><span class="pf-chip">High-voltage layout</span><span class="pf-chip">EasyEDA scripting</span></div>
<h3>Assembled boards, second revision</h3>
<div class="pf-gal">
<figure><img src="img/srtp2_main_real.jpg" alt="Assembled main board"><figcaption>Main board, hand-soldered and bench-tested: nRF52832 in the middle, sensor connectors at the top, USB-C charging and battery connector at the bottom</figcaption></figure>
<figure><img src="img/srtp2_stim_real.jpg" alt="Assembled stimulation board"><figcaption>Stimulation board, hand-soldered and bench-tested: NNC6121 at the top left, boost inductor and electrode jack at the bottom</figcaption></figure>
</div>
<h3>Board renders, second revision</h3>
<div class="pf-gal pf-gal4">
<figure><img src="img/srtp2_main_top.jpg" alt="Main board top"><figcaption>Main board, top</figcaption></figure>
<figure><img src="img/srtp2_main_bottom.jpg" alt="Main board bottom"><figcaption>Main board, bottom, viewed from below</figcaption></figure>
<figure><img src="img/srtp2_stim_top.jpg" alt="Stimulation board top"><figcaption>Stimulation board, top</figcaption></figure>
<figure><img src="img/srtp2_stim_bottom.jpg" alt="Stimulation board bottom"><figcaption>Stimulation board, bottom, viewed from below</figcaption></figure>
</div>
<h3>Stimulation board copper, six layers</h3>
<div class="pf-gal pf-gal3">
<figure><img src="img/srtp2_stim_L1.jpg" alt="Top layer copper"><figcaption>Top layer</figcaption></figure>
<figure><img src="img/srtp2_stim_L2.jpg" alt="Inner layer 1 copper"><figcaption>Inner 1, GND: the split separates the high-voltage ground from the digital ground</figcaption></figure>
<figure><img src="img/srtp2_stim_L3.jpg" alt="Inner layer 2 copper"><figcaption>Inner 2, signals routed mostly horizontally</figcaption></figure>
<figure><img src="img/srtp2_stim_L4.jpg" alt="Inner layer 3 copper"><figcaption>Inner 3, signals routed mostly vertically</figcaption></figure>
<figure><img src="img/srtp2_stim_L5.jpg" alt="Inner layer 4 copper"><figcaption>Inner 4, second GND layer with the same split</figcaption></figure>
<figure><img src="img/srtp2_stim_L6.jpg" alt="Bottom layer copper"><figcaption>Bottom layer</figcaption></figure>
</div>
<p class="pf-meta">Renders and copper layers are generated from the fabrication Gerber files of the second revision; copper layers are viewed from the top.</p>
<div class="pf-cols">
<div>
<h3>Main board</h3>
<ul>
<li>nRF52832 with 2.4 GHz antenna matching network</li>
<li>Eight I2C sensor ports for finger sensors, wrist IMU and magnetometer, with switched sensor power</li>
<li>USB battery charging and battery voltage sensing</li>
<li>BLE firmware on nRF Connect SDK; no packet loss to a phone in bench tests</li>
</ul>
</div>
<div>
<h3>Stimulation board</h3>
<ul>
<li>NNC6121 with on-chip boost up to 55 V, two stimulation channels, electrode-off detection and an e-stop button</li>
<li>Stackup: top, GND, signal, signal, GND, bottom; 0.6 mm clearance rule for all high-voltage nets</li>
<li>High-voltage, analog and digital grounds split and joined at a single point; boost and output stages kept away from the digital area</li>
<li>Python scripts on the EasyEDA API for rule-aware routing and connectivity checks; stackup, rules, part choices and final review done by hand</li>
<li>Firmware on the NNC6121 for stimulation control</li>
</ul>
</div>
</div>
</div>

<div class="pf-proj" id="badge">
<h2>Wearable Voice Recorder Badge</h2>
<div class="pf-meta">Contract project, Oct 2026 to present &nbsp; Team of two &nbsp; My part: hardware, enclosure, firmware and server &nbsp; <span class="pf-badge pf-ok">5 units assembled</span></div>
<p>A badge-sized voice recorder built for a client. An nRF54L15 module runs the recorder and an ESP32-C6 module uploads recordings over Wi-Fi.</p>
<div class="pf-chips"><span class="pf-chip">nRF54L15</span><span class="pf-chip">ESP32-C6</span><span class="pf-chip">nPM1300 PMIC</span><span class="pf-chip">PDM microphones</span><span class="pf-chip">E-paper</span><span class="pf-chip">NFC and Qi charging</span><span class="pf-chip">Opus audio</span><span class="pf-chip">HTTPS upload</span></div>
<div class="pf-gal">
<figure><img src="img/badge_unit.jpg" alt="Assembled badge in its enclosure"><figcaption>Assembled unit in its enclosure, color e-paper display showing a palette test</figcaption></figure>
<figure><img src="img/badge_real.jpg" alt="Assembled badge board, top side"><figcaption>Hand-soldered board, top side: ESP32-C6 module on the left, nRF54L15 module on the right, USB-C and battery pads at the bottom</figcaption></figure>
</div>
<h3>What I did</h3>
<ul>
<li>Chose the parts and drew the schematic, PCB and enclosure</li>
<li>Power: nPM1300 charger and power rails, charging over USB-C or Qi wireless charging</li>
<li>Peripherals: two PDM microphones, IMU, SD NAND, 3.7 inch e-paper display, NFC</li>
<li>Hand-soldered and assembled 5 units into their enclosures</li>
<li>Firmware for both chips: two-channel Opus recording to SD NAND that survives power loss, resumable Wi-Fi upload over HTTPS, USB firmware updates</li>
<li>The server that receives the recordings, and its web page</li>
</ul>
</div>

<div class="pf-proj" id="breadboard">
<h2>Smart Breadboard with Software-Switched Rows</h2>
<div class="pf-meta">Hardware Engineering Intern, PuraZone, Oct 2026 to Dec 2026 &nbsp; Part-time at a hardware startup in Hangzhou &nbsp; My part: hardware and firmware &nbsp; <span class="pf-badge pf-ok">Board built and verified</span></div>
<p>A breadboard whose 16 rows are wired in software. From the touch screen, each row can be left open or connected to GND, 3.3 V, 5 V, an adjustable supply or a signal line, and the board can measure the voltage between any two rows.</p>
<div class="pf-chips"><span class="pf-chip">ESP32-S3</span><span class="pf-chip">CH446Q crosspoint</span><span class="pf-chip">TPS2116 power mux</span><span class="pf-chip">INA219</span><span class="pf-chip">ESP-IDF</span><span class="pf-chip">LVGL</span></div>
<div class="pf-gal">
<figure><img src="img/bb_board.jpg" alt="Assembled breadboard controller board"><figcaption>Assembled board with the display removed; ESP32-S3 module at the lower left</figcaption></figure>
<figure><img src="img/bb_rows.jpg" alt="Row page on the touch screen"><figcaption>Row page: the state of every row is shown on screen and by its LED</figcaption></figure>
<figure><img src="img/bb_power.jpg" alt="Power page on the touch screen"><figcaption>Power page: 5 V, 3.3 V and adjustable rails with current limits and live readings</figcaption></figure>
<figure><img src="img/bb_meter.jpg" alt="Meter page on the touch screen"><figcaption>Meter page: voltage between two rows</figcaption></figure>
</div>
<h3>What I did</h3>
<ul>
<li>Hardware: ESP32-S3, CH446Q crosspoint switch, 16 rows, 4 of them high-current through TPS2116 power muxes</li>
<li>Power and sensing: DAC and op-amp adjustable 0 to 4.6 V supply, INA219 current sensing, current-limited 5 V and 3.3 V rails</li>
<li>ESP-IDF firmware: drivers for the crosspoint switch, current monitors and DAC</li>
<li>LVGL touch-screen interface with row, power, meter and settings pages</li>
<li>Self-test at power-up that checks all 16 rows</li>
</ul>
</div>

<div class="pf-proj" id="lamp">
<h2>Desk Lamp Motor and Lighting Controller</h2>
<div class="pf-meta">Sep 2026 to Nov 2026 &nbsp; Team project &nbsp; Sole designer of the controller hardware and firmware &nbsp; <span class="pf-badge pf-ok">Board tested, firmware running</span> &nbsp; <a class="pf-gh" href="https://github.com/xiaomiao321/taideng"><svg class="pf-ico" viewBox="0 0 16 16" aria-hidden="true"><path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>Source on GitHub</a></div>
<p>Motor and lighting controller for a lamp-shaped companion robot prototype. It takes commands from a Linux main board over UART and drives the robot's joints and lights.</p>
<div class="pf-chips"><span class="pf-chip">STM32F407</span><span class="pf-chip">4-layer PCB</span><span class="pf-chip">Bare-metal C</span><span class="pf-chip">8x H-bridge</span><span class="pf-chip">24 V input</span><span class="pf-chip">EasyEDA Pro</span><span class="pf-chip">Python tools</span></div>
<div class="pf-gal pf-gal3">
<figure class="pf-wide"><img src="img/lamp_robot.jpg" alt="Lamp robot prototype on the bench with both lamp heads on"><figcaption>Team prototype on the bench, 24 V supply. My controller drives the arm joints, the tracks and both lamp heads</figcaption></figure>
<figure><img src="img/lamp_real_top.jpg" alt="Assembled lamp controller, powered on"><figcaption>Assembled board, powered on</figcaption></figure>
<figure><img src="img/lamp_top.jpg" alt="Lamp controller top"><figcaption>Top side, 3D render</figcaption></figure>
<figure><img src="img/lamp_bottom.jpg" alt="Lamp controller bottom"><figcaption>Bottom side, 3D render</figcaption></figure>
</div>
<div class="pf-cols">
<div>
<h3>Hardware</h3>
<ul>
<li>24 V input with fuse, P-MOS reverse-polarity protection and TVS; three buck stages for motors, the Linux board and logic, plus a 3.3 V LDO</li>
<li>8 RZ7899 H-bridge motor channels, 6 potentiometer inputs for joint angle, 7 lamp PWM channels</li>
<li>Stackup: signal, solid GND plane, power plane split into 24 V, 12 V and 5 V regions, signal; motor and lamp power kept to the board edges, away from PWM and feedback lines</li>
</ul>
</div>
<div>
<h3>Firmware and tools</h3>
<ul>
<li>Binary UART protocol to the main board: framing, CRC16, duplicate filtering, timeout and error recovery</li>
<li>Joint calibration stored in on-chip flash and restored at power-up</li>
<li>Watchdog; on fault, e-stop or heartbeat timeout all outputs stop until explicitly re-armed</li>
<li>Protocol and control layers unit-tested on PC with gcc; Python GUI for driving all motors and lights on the bench</li>
</ul>
</div>
</div>
</div>

<div class="pf-proj" id="temp">
<h2>8-Channel PT100 Over-Temperature Alarm Controller</h2>
<div class="pf-meta">Contract project, Jul 2026 to Nov 2026 &nbsp; Sole hardware and firmware designer &nbsp; <span class="pf-badge pf-ok">v1 delivered</span> <span class="pf-badge pf-ok">v2 delivered</span> &nbsp; <a class="pf-gh" href="https://github.com/xiaomiao321/Temperature"><svg class="pf-ico" viewBox="0 0 16 16" aria-hidden="true"><path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>Source on GitHub</a></div>
<p>Fire-protection controller for kitchens and ducts. When any of eight temperature channels passes its threshold, it sounds the alarm, stops the fan, shuts the gas valve and closes the fire damper. Version 1 was delivered to the customer site in July 2026.</p>
<div class="pf-chips"><span class="pf-chip">STM32F103</span><span class="pf-chip">RS485 Modbus RTU</span><span class="pf-chip">Relay control</span><span class="pf-chip">Fail-safe design</span><span class="pf-chip">Orange Pi Linux</span></div>
<div class="pf-gal pf-gal3">
<figure><img src="img/temp_v2_cabinet_open.jpg" alt="v2 system inside the enclosure"><figcaption>v2 system in its enclosure: 24 V supply, Orange Pi gateway, PT100 acquisition module and the controller board, running</figcaption></figure>
<figure><img src="img/temp_v2_cabinet_closed.jpg" alt="Closed enclosure with beacon"><figcaption>Closed enclosure with alarm beacon, reset and status buttons</figcaption></figure>
<figure><img src="img/temp_v2_display.jpg" alt="Assembled v2 board with display boards"><figcaption>v2 board, assembled, with the plug-in 7-segment display boards</figcaption></figure>
<figure><img src="img/temp_v2_photo.jpg" alt="Assembled v2 board without display boards"><figcaption>v2 board with the display boards removed, STM32F103 in the middle</figcaption></figure>
<figure><img src="img/temp_v2.jpg" alt="Version 2 integrated board render"><figcaption>v2 integrated board, 3D render</figcaption></figure>
<figure><img src="img/temp_v1.jpg" alt="Version 1 board"><figcaption>v1 carrier board, 3D render</figcaption></figure>
</div>
<div class="pf-cols">
<div>
<h3>Version 1, delivered</h3>
<ul>
<li>Carrier board for an STM32F103 core module, buck and RS485 modules; 7-segment displays, setting keys, indicators and four relay outputs</li>
<li>Reads a PT100 acquisition card over RS485 Modbus RTU</li>
<li>Alarm latches until manual reset, then a 3-minute hold-off so residual heat at the sensors does not retrigger it</li>
<li>Relays release on power loss and the damper stays open, so a controller failure never blocks other equipment</li>
<li>Installation and maintenance manual for the site electricians</li>
</ul>
</div>
<div>
<h3>Version 2, delivered</h3>
<ul>
<li>Single integrated board: STM32F103, RS485 transceiver, four 250 VAC 10 A relays</li>
<li>Isolation slot between the mains relay area and the low-voltage logic</li>
<li>24 V to 5 V 5 A supply and a UART link for an Orange Pi Linux gateway</li>
<li>Orange Pi Linux gateway uploads data over HTTPS and records video when an alarm fires</li>
<li>Assembled into a wall-mount enclosure; readings, relay outputs, alarm latch and reset, data upload and video recording all verified on the bench; delivered to the customer in November 2026</li>
</ul>
</div>
</div>
</div>

<div class="pf-proj" id="drone">
<h2>STM32 Quadcopter Flight Controller</h2>
<div class="pf-meta">Jan 2026 to Feb 2026 &nbsp; <span class="pf-badge pf-wip">v3 bench-tested, not yet flown</span> &nbsp; <a class="pf-gh" href="https://github.com/xiaomiao321/Drone"><svg class="pf-ico" viewBox="0 0 16 16" aria-hidden="true"><path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>Source on GitHub</a></div>
<p>Team project. Three revisions of a flight controller board: a teammate designed the first, and I designed the second and third. The first two ran ArduPilot on an STM32H743; the third moved to an STM32F103 running FreeRTOS flight control firmware adapted from a course reference design.</p>
<div class="pf-chips"><span class="pf-chip">STM32F103</span><span class="pf-chip">STM32H743</span><span class="pf-chip">FreeRTOS</span><span class="pf-chip">Quaternion attitude</span><span class="pf-chip">Cascaded PID</span></div>
<h3>Photos</h3>
<div class="pf-gal pf-gal4">
<figure><img src="img/drone_v1_photo.jpg" alt="v1 flight controller"><figcaption>v1, STM32H743</figcaption></figure>
<figure><img src="img/drone_v2_photo.jpg" alt="v2 flight controller"><figcaption>v2, STM32H743</figcaption></figure>
<figure><img src="img/drone_fc_v3.jpg" alt="v3 flight controller"><figcaption>v3, STM32F103</figcaption></figure>
<figure><img src="img/drone.jpg" alt="Assembled quadcopter"><figcaption>Assembled quadcopter</figcaption></figure>
</div>
<h3>Board renders</h3>
<div class="pf-gal pf-gal4">
<figure><img src="img/drone_v1_3d.jpg" alt="v1 render"><figcaption>v1, 3D render</figcaption></figure>
<figure><img src="img/drone_v2_3d.jpg" alt="v2 render"><figcaption>v2, 3D render</figcaption></figure>
<figure><img src="img/drone_v3_front.jpg" alt="v3 top"><figcaption>v3, top side</figcaption></figure>
<figure><img src="img/drone_v3_back.jpg" alt="v3 bottom"><figcaption>v3, bottom side</figcaption></figure>
</div>
<ul>
<li>My part: schematic, PCB and assembly of v2 and v3; ArduPilot flashed on v1 and v2</li>
<li>v3 firmware under FreeRTOS, adapted from a course reference design: quaternion attitude estimation, cascaded PID and motor mixing</li>
<li>v3 bench test: firmware running and all four motors driven; not yet flown</li>
</ul>
</div>

<div class="pf-proj" id="clock">
<h2>ESP32-C3 IoT Clock</h2>
<div class="pf-meta">Oct 2025 to Nov 2025 &nbsp; Course project, team of two &nbsp; My part: hardware, firmware and WeChat Mini Program &nbsp; <span class="pf-badge pf-ok">Completed</span> &nbsp; <a class="pf-gh" href="https://github.com/xiaomiao321/Aiot-project-ESP32C3"><svg class="pf-ico" viewBox="0 0 16 16" aria-hidden="true"><path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>Source on GitHub</a></div>
<p>Desktop assistant for an AIoT course. I designed and built the device, wrote all of its firmware, connected it to Huawei Cloud and wrote a WeChat Mini Program to control it remotely. My teammate built the YOLOv5 camera node on an Orange Pi.</p>
<div class="pf-chips"><span class="pf-chip">ESP32-C3</span><span class="pf-chip">PlatformIO</span><span class="pf-chip">FreeRTOS</span><span class="pf-chip">MQTT</span><span class="pf-chip">Huawei Cloud IoTDA</span><span class="pf-chip">WeChat Mini Program</span></div>
<div class="pf-gal pf-gal3">
<figure><img src="img/clock_front.jpg" alt="Clock front"><figcaption>Running clock</figcaption></figure>
<figure><img src="img/clock_back.jpg" alt="Clock back"><figcaption>Back of the board</figcaption></figure>
<figure><img src="img/clock_stocks.jpg" alt="Stock price page on the clock"><figcaption>One of 20 online info pages, stock prices</figcaption></figure>
</div>
<div class="pf-cols">
<div>
<h3>Device</h3>
<ul>
<li>ESP32-C3 with a 1.69 inch TFT, rotary encoder menu, buzzer, WS2812 LEDs, DS18B20 temperature sensor and photoresistor</li>
<li>Wi-Fi setup through a SoftAP web page; NTP time sync, 17 watch faces and weather</li>
<li>20 online info pages from web APIs, including exchange rates, GitHub trending, stock prices and the ISS position</li>
<li>Alarm, countdown, Pomodoro timer and stopwatch; 88 songs on the buzzer with LED effects; four small games</li>
<li>PC monitor showing CPU and GPU temperature and load and RAM usage, streamed from the PC over USB serial</li>
<li>Background FreeRTOS tasks for MQTT, sensor sampling, alarm checks, music playback and the PC data serial link</li>
</ul>
</div>
<div>
<h3>Cloud and app</h3>
<ul>
<li>Temperature, light and PC data reported to Huawei Cloud IoTDA over MQTT</li>
<li>Cloud commands to set LEDs, pick songs and set alarms</li>
<li>WeChat Mini Program that signs in through Huawei Cloud IAM, reads the device shadow and sends commands</li>
</ul>
</div>
</div>
</div>

<div class="pf-proj">
<h2>Skills</h2>
<div class="pf-skills">
<span>PCB</span><div>EasyEDA Pro: schematics, 4 and 6 layer layout, design rules, DRC, Gerber and BOM; Altium Designer</div>
<span>Bench</span><div>Hand soldering and rework, multimeter, oscilloscope, bench supplies, board-level fault isolation</div>
<span>Platforms</span><div>STM32, ESP32, TI MSPM0, FPGA, Raspberry Pi, Orange Pi</div>
<span>Firmware</span><div>C and C++, FreeRTOS, CMake, OpenOCD and gdb, PlatformIO; Python for test tools</div>
<span>Interfaces</span><div>UART, SPI, I2C, RS485 Modbus RTU, USB, BLE, Wi-Fi, MQTT, HTTPS</div>
</div>
</div>
</div>
