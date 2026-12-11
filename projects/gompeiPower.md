---
layout: project
type: project
image: img/gompei/battery-rack.jpg
title: "Gompei Power"
date: "2026-2027"
weight: 6
published: true
labels:
  - Soldering
  - Component Selection
  - PCB Design
  - KiCad
  - CAD
  - 3D Printing
summary: "A battery monitor for FRC Team 190's pit. Lightbars on the charging rack show each battery's charge and which one goes on the robot next."
---
<div class="split">
  <div class="split__text">
    <h1 class="subtitle">Battery charge monitor for an FRC pit</h1>
    <p class="meta"><em>FRC Team 190, 2026-2027</em></p>

    <p class="lead">Gompei Power is a battery monitor I designed and built for FRC Team 190's pit. It watches every battery in our charging rack and lights a bar on each bay, so anyone walking up can tell which battery goes on the robot next.</p>
    <p>Our pit runs five NOCO GEN5X3 chargers feeding a fifteen-bay battery rack in a WCP SuperPit. The chargers' own status lights are not visible from where they are mounted. They also can't say which full battery has rested longest or which one the drive team already used.</p>
    <p>The monitor sits in the pit case. It measures each bay's charge current and drives the lights, and a companion app on the pit laptop logs every charge and plans batteries against our match schedule.</p>
    <p>Right now the hub runs on the bench with four of its five sensor pods, and it hasn't been to a live event yet.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="2000" height="1815" src="../img/gompei/battery-rack.jpg" alt="Fifteen batteries in a red charging rack, most labeled with a hand-written name on red tape, with lightbars glowing mostly green between the columns of bays">
      <figcaption>The charging rack, with a lightbar beside each column of bays</figcaption>
    </figure>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2 id="hardware">Hardware</h2>
    <p>The NOCO chargers have no data output, so the monitor measures each charger lead directly. An INA260 sensor sits in the positive wire between each charger bank and its battery and reports charge current and battery voltage. The monitor never controls charging. If it loses power, every battery keeps charging normally.</p>
    <p>For now the parts are off-the-shelf boards. An Arduino Nano reads the sensors, keeps time with a DS3231 clock, writes a log to an OpenLog microSD card and drives a NeoPixel stick on each bay. One 5 V supply powers the hub and all the lights.</p>
    <p>I modeled and 3D printed the lightbars, the sensor pod cases and the electronics box that holds the hub.</p>
    <p>The INA260 only offers four I2C addresses, so each charger gets a pod of three sensors on its own channel of a TCA9548A mux.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1651" height="1239" src="../img/gompei/hub-bench.jpg" alt="The 3D-printed gray electronics box with a black lid showing the Gompei Power logo, a goat's head over a battery gauge, standing on a workbench in front of the red battery rack with wires running between them">
      <figcaption>The electronics box, on the bench in front of the rack</figcaption>
    </figure>
  </div>
</div>

<figure class="diagram">
  <svg class="diagram__wide" viewBox="-2 -2 1124 538" role="img" aria-labelledby="dg-wide-title" style="--dg-title:19px;--dg-sub:16px;--dg-label:15px"><title id="dg-wide-title">Gompei Power hardware: the chargers feed the battery rack through sensor pods, which report over I2C through a mux to an Arduino Nano. A clock feeds the Nano, and the Nano drives the lightbars, logs to a microSD card over serial and talks to an optional pit laptop over USB.</title><path class="dg-line" d="M330 42 L388 42"/><polygon class="dg-head" points="395,42 387,46.5 387,37.5"/><path class="dg-line" d="M725 42 L783 42"/><polygon class="dg-head" points="790,42 782,46.5 782,37.5"/><path class="dg-line" d="M560 84 L560 143"/><polygon class="dg-head" points="560,150 555.5,142 564.5,142"/><path class="dg-line" d="M560 234 L560 293"/><polygon class="dg-head" points="560,300 555.5,292 564.5,292"/><path class="dg-line" d="M330 192 L362 192 L362 342 L388 342"/><polygon class="dg-head" points="395,342 387,346.5 387,337.5"/><path class="dg-line" d="M725 342 L783 342"/><polygon class="dg-head" points="790,342 782,346.5 782,337.5"/><path class="dg-line" d="M480 384 L480 492 L337 492"/><polygon class="dg-head" points="330,492 338,487.5 338,496.5"/><path class="dg-line" d="M640 384 L640 492 L783 492"/><polygon class="dg-head" points="790,492 782,496.5 782,487.5"/><g class="dg-node"><rect class="dg-box" x="0" y="0" width="330" height="84"/><text class="dg-title" x="165" y="36">Chargers</text><text class="dg-sub" x="165" y="62">5 NOCO GEN5X3, 3 banks each</text></g><g class="dg-node"><rect class="dg-box" x="395" y="0" width="330" height="84"/><text class="dg-title" x="560" y="36">Sensor pods</text><text class="dg-sub" x="560" y="62">INA260 on each charger lead</text></g><g class="dg-node"><rect class="dg-box" x="790" y="0" width="330" height="84"/><text class="dg-title" x="955" y="36">Battery rack</text><text class="dg-sub" x="955" y="62">15 bays in a WCP SuperPit</text></g><g class="dg-node"><rect class="dg-box" x="0" y="150" width="330" height="84"/><text class="dg-title" x="165" y="186">DS3231 clock</text><text class="dg-sub" x="165" y="212">timestamps and outage length</text></g><g class="dg-node"><rect class="dg-box" x="395" y="150" width="330" height="84"/><text class="dg-title" x="560" y="186">TCA9548A mux</text><text class="dg-sub" x="560" y="212">one channel per pod</text></g><g class="dg-node dg-node--hub"><rect class="dg-box" x="395" y="300" width="330" height="84"/><text class="dg-title" x="560" y="336">Arduino Nano</text><text class="dg-sub" x="560" y="362">reads every bay 4 times a second</text></g><g class="dg-node"><rect class="dg-box" x="790" y="300" width="330" height="84"/><text class="dg-title" x="955" y="336">Lightbars</text><text class="dg-sub" x="955" y="362">one NeoPixel stick per bay</text></g><g class="dg-node"><rect class="dg-box" x="0" y="450" width="330" height="84"/><text class="dg-title" x="165" y="486">OpenLog microSD</text><text class="dg-sub" x="165" y="512">a log that needs no laptop</text></g><g class="dg-node"><rect class="dg-box" x="790" y="450" width="330" height="84"/><text class="dg-title" x="955" y="486">Pit laptop, optional</text><text class="dg-sub" x="955" y="512">desktop app over USB</text></g><text class="dg-label" x="362.5" y="32" text-anchor="middle">+ lead</text><text class="dg-label" x="572" y="122" text-anchor="start">I2C</text><text class="dg-label" x="572" y="272" text-anchor="start">I2C</text><text class="dg-label" x="492" y="443" text-anchor="start">serial</text><text class="dg-label" x="652" y="443" text-anchor="start">USB</text></svg>
  <svg class="diagram__tall" viewBox="-2 -2 364 644" role="img" aria-labelledby="dg-tall-title" style="--dg-title:15px;--dg-sub:13px;--dg-label:12.5px"><title id="dg-tall-title">Gompei Power hardware: the chargers feed the battery rack through sensor pods, which report over I2C through a mux to an Arduino Nano. A clock feeds the Nano, and the Nano drives the lightbars, logs to a microSD card over serial and talks to an optional pit laptop over USB.</title><path class="dg-line" d="M160 38 L193 38"/><polygon class="dg-head" points="200,38 192,42.5 192,33.5"/><path class="dg-line" d="M320 76 L320 113"/><polygon class="dg-head" points="320,120 315.5,112 324.5,112"/><path class="dg-line" d="M230 76 L230 98 L80 98 L80 113"/><polygon class="dg-head" points="80,120 75.5,112 84.5,112"/><path class="dg-line" d="M80 196 L80 353"/><polygon class="dg-head" points="80,360 75.5,352 84.5,352"/><path class="dg-line" d="M280 316 L280 353"/><polygon class="dg-head" points="280,360 275.5,352 284.5,352"/><path class="dg-line" d="M80 418 L80 455"/><polygon class="dg-head" points="80,462 75.5,454 84.5,454"/><path class="dg-line" d="M280 418 L280 455"/><polygon class="dg-head" points="280,462 275.5,454 284.5,454"/><path class="dg-line" d="M180 418 L180 611 L193 611"/><polygon class="dg-head" points="200,611 192,615.5 192,606.5"/><g class="dg-node"><rect class="dg-box" x="0" y="0" width="160" height="76"/><text class="dg-title" x="80" y="25">Chargers</text><text class="dg-sub" x="80" y="45">5 NOCO GEN5X3,</text><text class="dg-sub" x="80" y="61">3 banks each</text></g><g class="dg-node"><rect class="dg-box" x="200" y="0" width="160" height="76"/><text class="dg-title" x="280" y="25">Sensor pods</text><text class="dg-sub" x="280" y="45">INA260 on each</text><text class="dg-sub" x="280" y="61">charger lead</text></g><g class="dg-node"><rect class="dg-box" x="0" y="120" width="160" height="76"/><text class="dg-title" x="80" y="145">TCA9548A mux</text><text class="dg-sub" x="80" y="165">one channel per pod</text></g><g class="dg-node"><rect class="dg-box" x="200" y="120" width="160" height="76"/><text class="dg-title" x="280" y="145">Battery rack</text><text class="dg-sub" x="280" y="165">15 bays in a</text><text class="dg-sub" x="280" y="181">WCP SuperPit</text></g><g class="dg-node"><rect class="dg-box" x="200" y="240" width="160" height="76"/><text class="dg-title" x="280" y="265">DS3231 clock</text><text class="dg-sub" x="280" y="285">timestamps and</text><text class="dg-sub" x="280" y="301">outage length</text></g><g class="dg-node dg-node--hub"><rect class="dg-box" x="0" y="360" width="360" height="58"/><text class="dg-title" x="180" y="385">Arduino Nano</text><text class="dg-sub" x="180" y="405">reads every bay 4 times a second</text></g><g class="dg-node"><rect class="dg-box" x="0" y="462" width="160" height="76"/><text class="dg-title" x="80" y="487">Lightbars</text><text class="dg-sub" x="80" y="507">one NeoPixel stick</text><text class="dg-sub" x="80" y="523">per bay</text></g><g class="dg-node"><rect class="dg-box" x="200" y="462" width="160" height="76"/><text class="dg-title" x="280" y="487">OpenLog microSD</text><text class="dg-sub" x="280" y="507">a log that needs</text><text class="dg-sub" x="280" y="523">no laptop</text></g><g class="dg-node"><rect class="dg-box" x="200" y="582" width="160" height="58"/><text class="dg-title" x="280" y="607">Pit laptop, optional</text><text class="dg-sub" x="280" y="627">desktop app over USB</text></g><text class="dg-label" x="180" y="30" text-anchor="middle">+ lead</text><text class="dg-label" x="155" y="92" text-anchor="middle">I2C</text><text class="dg-label" x="90" y="282" text-anchor="start">I2C</text><text class="dg-label" x="290" y="444" text-anchor="start">serial</text><text class="dg-label" x="172" y="564" text-anchor="end">USB</text></svg>
  <figcaption>One Arduino Nano reads all fifteen bays and drives their lightbars</figcaption>
</figure>

<div class="split">
  <div class="split__text">
    <h2 id="lightbars">Reading the rack at a glance</h2>
    <p>Each bay has an eight-pixel lightbar. The chargers have no data output, so the monitor works out the charge phase from current and voltage alone.</p>
    <table class="spec">
      <thead>
        <tr><th>What the bar shows</th><th>What it means</th></tr>
      </thead>
      <tbody>
        <tr><td>Yellow meter filling, top pixel blinking</td><td>Bulk charging</td></tr>
        <tr><td>Whole bar slow-blinking orange</td><td>Current tapering, nearly done</td></tr>
        <tr><td>Solid green</td><td>Full</td></tr>
        <tr><td>Red, blinking after five minutes</td><td>Battery plugged in but the charger isn't charging it</td></tr>
        <tr><td>Light blue top pixel</td><td>Use this battery next</td></tr>
        <tr><td>Purple top pixel</td><td>Already used today</td></tr>
        <tr><td>Steady white top pixel</td><td>A backup that stays on the cart</td></tr>
        <tr><td>Dim red and white pattern</td><td>This bay's battery is out, and the pattern matches its sticker</td></tr>
        <tr><td>Blinking magenta pixel</td><td>Sensor not answering</td></tr>
        <tr><td>White light climbing the bar</td><td>Our match is coming and this is the battery to take</td></tr>
      </tbody>
    </table>
    <p>The rack also dims itself overnight and plays a crimson celebration across every bar when we win a match.</p>
  </div>
  <div class="split__media">
    <figure style="--ratio:2.3931">
      <video class="loop loop--wide" muted loop playsinline controls preload="none" poster="../img/gompei/lightbar-legend.jpg" aria-label="Seven lightbars cycling through their states: charging, almost full, full, use next, new battery, not charging and empty bay">
        <source src="../img/gompei/lightbar-legend.mp4" type="video/mp4">
      </video>
      <video class="loop loop--tall" style="--ratio:0.6925" muted loop playsinline controls preload="none" poster="../img/gompei/lightbar-legend-tall.jpg" aria-label="Seven lightbars cycling through their states: charging, almost full, full, use next, new battery, not charging and empty bay">
        <source src="../img/gompei/lightbar-legend-tall.mp4" type="video/mp4">
      </video>
      <figcaption>The lightbar states</figcaption>
    </figure>
    <figure style="--ratio:0.5625">
      <video class="loop" muted loop playsinline controls preload="none" poster="../img/gompei/lightbar-states.jpg" aria-label="A lightbar on the bench rack, its bays changing color">
        <source src="../img/gompei/lightbar-states.mp4" type="video/mp4">
      </video>
      <figcaption>A lightbar running on the bench rack</figcaption>
    </figure>
    <figure>
      <img width="1206" height="951" src="../img/gompei/lightbar-cad.jpg" alt="CAD of a long black lightbar housing with five groups of LEDs, resting in a red channel">
      <figcaption>The lightbar in CAD</figcaption>
    </figure>
  </div>
</div>

<div class="split split--stack">
  <div class="split__text">
    <h2 id="app">The pit app</h2>
    <p>The app on the pit laptop mirrors the rack. Its Rack screen draws every bay as a card with the same lightbar beside the battery's name, status and readings, under a strip that names the battery to use next.</p>
    <p>TV mode turns the laptop into the pit's main display. The event livestream takes most of the screen. Beside it, a card in our bumper color shows our next match, with its place in the queue in the largest type on the screen. Below that sits the battery to grab, drawn with its lightbar, and a strip under the stream counts the matches until ours.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="2000" height="814" src="../img/gompei/app-rack.jpg" alt="The app's Rack screen: fifteen dark bay cards in three columns, each with a small lightbar beside the battery's name, its status and its voltage, current and amp-hours, under a Use Next strip and status counts">
      <figcaption>The Rack screen, with each bay's lightbar beside its battery</figcaption>
    </figure>
    <div class="media-row" style="--sum:1.6835;--row-h:560px">
      <figure style="--ratio:1.6835">
        <img width="2000" height="1188" src="../img/gompei/app-tv.jpg" alt="TV mode: a livestream area on the left, a blue card on the right reading Qual 27, Blue bumpers, On deck, a card below it naming battery 24-A in bay 1 with its lightbar, and a queue timeline and pit announcements along the bottom">
        <figcaption>TV mode, running on a sample event</figcaption>
      </figure>
    </div>
  </div>
</div>

<h2 id="stickers">Battery patterns and stickers</h2>
<p>The system knows a battery by the bay it lives in, so a battery has to go back to its own bay. To make that easy, every battery gets its own pattern of red and white lights. While a battery is out, its empty bay shows that pattern, dimmed so it reads as empty.</p>
<p>Each battery carries a matching sticker, 1 7/8 inches square with just the battery's name and a drawing of its pattern. Whoever brings a battery back from the field matches the sticker to the bar and finds the bay without asking.</p>
<p>Simple patterns come first, and the first ten each differ from one another in at least three lights. Every pattern keeps at least two red and two white lights, so none of them can be mistaken for a bar that is just red.</p>

<div class="split">
  <div class="split__text">
    <h2 id="debugging">Debugging the sensor bus</h2>
    <p>The hardest problem so far was the I2C bus. On the bench, sensor pods would drop out at random. Sometimes plugging in a single pod stopped the whole bus from answering. A scan could see the sensors while the monitor still marked their bays as faults, and the bars didn't match what the app showed.</p>
    <p>I traced it to loose contacts in the hand-wired pods. Reseating one channel fixed it, and taking another pod apart and checking that each board saw 5 V brought it back too. A pod with a bad connection could hold the data line low and take every other pod down with it.</p>
    <p>The real fix is custom boards. Until then, the firmware rides through brief glitches and keeps a pod that is holding the bus off it while the others carry on.</p>
    <p>A second bug came from the SD logger. Its baud rate kept resetting itself, which turned the log into garbage. The OpenLog does an emergency reset to its default 9600 baud when its receive line sits low at power-up, which can happen while the Nano is still starting. Running the link at 9600 and turning the emergency reset off in the logger's config file fixed it.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1651" height="1239" src="../img/gompei/sensor-pod.jpg" alt="A 3D-printed sensor pod on a workbench: a gray box with three connector openings and a black lid printed with I2C addresses, with a four-wire cable coming out of the top">
      <figcaption>A sensor pod, with each sensor's I2C address printed on the lid</figcaption>
    </figure>
  </div>
</div>

<h2 id="next">What's next</h2>
<p>The next step is a second controller for the pit. I've specced an ESP32 that would drive a HUB75 LED matrix with match info and battery status, so the pit has a display that needs no laptop. It would also read our EcoFlow DELTA 3 Max Plus power station over USB, since we use it as a UPS for the pit, and show its charge and whether it is on wall power. FRC rules ban team Wi-Fi networks at events, so everything stays wired. I've prototyped animations for the panel, including a queue countdown, a scrolling Nexus alert and a celebration for wins.</p>
<p>On the hardware side, the loose breakout boards will become two custom PCBs I'm designing in KiCad, my first boards. One is a sensor pod with three INA260 chips and a keyed connector. The other is a hub for the Nano, mux, clock and logger. I also still need to model printed mounts that hold each lightbar on the rack's rails, and to run the whole system through a full event.</p>

<h2 id="tools">Tools and skills</h2>
<table class="spec">
  <thead>
    <tr><th>Area</th><th>Used</th></tr>
  </thead>
  <tbody>
    <tr><td>Soldering</td><td>The hand-wired sensor pods and the hub's breakout boards</td></tr>
    <tr><td>Component selection</td><td>INA260 current sensors, a TCA9548A I2C mux, a DS3231 clock, an OpenLog microSD logger, WS2812 lightbars and one 5 V supply for all of it</td></tr>
    <tr><td>PCB design</td><td>Two custom boards in KiCad, a three-sensor pod and a hub, in progress</td></tr>
    <tr><td>CAD and 3D printing</td><td>The lightbars, the sensor pod cases and the electronics box</td></tr>
    <tr><td>Design</td><td>Lightbar states, battery patterns and stickers, and LED panel layouts</td></tr>
  </tbody>
</table>
