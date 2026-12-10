---
layout: project
type: project
image: img/gompei/charging-rack.jpg
title: "Gompei Power"
date: "2026"
weight: 2.9
published: true
labels:
  - Soldering
  - Component Selection
  - PCB Design
  - KiCad
  - Graphic Design
summary: "A battery monitor for FRC Team 190's pit. Lightbars on the charging rack show each battery's charge and which one goes on the robot next."
---
<div class="split">
  <div class="split__text">
    <h1 class="subtitle">Battery charge monitor for an FRC pit</h1>
    <p class="meta"><em>FRC Team 190, 2026</em></p>

    <p class="lead">Gompei Power is a battery monitor I designed and built for FRC Team 190's pit. It watches every battery in our charging rack and lights a bar on each bay, so anyone walking up can tell which battery goes on the robot next.</p>
    <p>Our pit runs five NOCO GEN5X3 chargers feeding a fifteen-bay battery rack in a WCP SuperPit. The chargers' own status lights are not visible from where they are mounted. They also can't say which full battery has rested longest or which one the drive team already used.</p>
    <p>The monitor sits in the pit case. It measures each bay's charge current and drives the lights, and a companion app on the pit laptop logs every charge and plans batteries against our match schedule.</p>
    <p>Right now the hub runs on the bench with four of its five sensor pods, and it hasn't been to a live event yet.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1651" height="1239" src="../img/gompei/charging-rack.jpg" alt="Batteries in a red fifteen-bay charging rack inside a pit case, with vertical lightbars glowing green and yellow between the columns of bays">
      <figcaption>The charging rack, with a lightbar beside each column of bays</figcaption>
    </figure>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2 id="hardware">Hardware</h2>
    <p>The NOCO chargers have no data output, so the monitor measures each charger lead directly. An INA260 sensor sits in the positive wire between each charger bank and its battery and reports charge current and battery voltage. The monitor never controls charging. If it loses power, every battery keeps charging normally.</p>
    <p>For now the parts are off-the-shelf boards. An Arduino Nano reads the sensors, keeps time with a DS3231 clock, writes a log to an OpenLog microSD card and drives a NeoPixel stick on each bay. One 5 V supply powers the hub and all the lights.</p>
    <p>The INA260 only offers four I2C addresses, so each charger gets a pod of three sensors on its own channel of a TCA9548A mux.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1651" height="1239" src="../img/gompei/hub-bench.jpg" alt="A 3D-printed gray case with a black lid showing the Gompei Power logo, a goat's head over a battery gauge, standing on a workbench in front of the red battery rack with wires running between them">
      <figcaption>The hub in its printed case, on the bench in front of the rack</figcaption>
    </figure>
  </div>
</div>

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
    <tr><td>Design</td><td>The Gompei Power logo, lightbar states, battery patterns and stickers, and LED panel layouts</td></tr>
  </tbody>
</table>
