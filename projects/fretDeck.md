---
layout: project
type: project
image: img/fretdeck/fret-deck.jpg
title: "Fret Deck"
date: "2026"
weight: 4
published: true
labels:
  - Mechanism Design
  - 3D Printing
  - Stepper Motors
  - Arduino
  - MIDI
summary: "A self-playing electric guitar that a DJ cues from a controller. A differential pick plucks the strings while six sliders fret along the neck."
report: img/fretdeck/fret-deck-paper.pdf
report_label: "Read the Paper"
---
<div class="split">
  <div class="split__text">
    <h1 class="subtitle">DJ-controlled self-playing guitar</h1>
    <p class="meta"><em>HU 3910 Musical Robotics, B-Term 2026</em></p>

    <p class="lead">Fret Deck puts a live instrument into a DJ set. The DJ presses a sample pad on a standard controller, and a robot mounted on an electric guitar plays the phrase.</p>
    <p>A DJ set is mostly prerecorded tracks and someone behind a console. We wanted an acoustic voice the DJ could cue without bringing a second musician on stage, and one the audience could watch work. So nothing is hidden. The pick, the fret sliders, the motors and the electronics are all in view.</p>
    <p>A belt-driven differential moves the pick across the strings and turns it to pluck. Six sliders, one per string, ride along the neck to set each pitch. Stepper motors drive both, and Arduinos turn the controller's MIDI into motion.</p>
    <p>We built it for HU 3910, Musical Robotics, as a team of four with Sam Jasmin, Josh Buttrick, and Johnathon Smith. I worked on nearly every part of the guitar, from the pick and fret sliders to the electronics.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1400" height="845" src="../img/fretdeck/fret-deck-web.jpg" alt="Fret Deck on a workbench: the pick mechanism over the guitar's strings, six belt-driven fret sliders along the neck, and the motors and wiring mounted on top">
      <figcaption>The finished guitar, with the picking and fretting systems mounted</figcaption>
    </figure>
    <iframe src="https://www.youtube.com/embed/yGLoL0q-_28" title="Fret Deck performance video" loading="lazy" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2 id="differential-pick">The differential pick</h2>
    <p>The pick rides on a carriage above the strings. It has to move from string to string and also rotate to pluck, but a motor on the carriage would add weight and wiring to the part that moves fastest.</p>
    <p>Instead, two belts wrap around a pulley on the carriage, with teeth on its outside face, and both motors sit at one end. Idler pulleys keep the belts tensioned and route them around the carriage pulley.</p>
    <ul>
      <li>When both belts move the same way at the same speed, the carriage slides across the strings.</li>
      <li>When they move the same way at different speeds, the carriage slides and the pick turns.</li>
      <li>When they move in opposite directions, the carriage stays put and only the pick turns.</li>
    </ul>
    <p>Both motors drive the carriage together, so it can move faster than with one motor alone. Turning the pick clear of the strings while it travels keeps it from hitting strings on the way to a non-adjacent one. Pick angle and sweep speed shape how hard each note sounds, and a single sweep across several strings strums a chord.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="877" height="697" src="../img/fretdeck/pick-assembly-cad.jpg" alt="CAD of the differential pick assembly on its baseplate, with both motors at one end and the carriage between them">
      <figcaption>The differential pick assembly</figcaption>
    </figure>
    <figure>
      <img width="779" height="249" src="../img/fretdeck/pick-front-labeled.jpg" alt="Front view diagram of the differential pick with the carriage, pulley, idler bearings and pick labeled">
      <figcaption>Front view of the carriage, pulley, idlers and pick</figcaption>
    </figure>
    <figure>
      <img width="709" height="234" src="../img/fretdeck/belts-translate.jpg" alt="Diagram of both belts moving left at the same speed, sliding the carriage">
      <figcaption>Same direction and speed, so the carriage slides</figcaption>
    </figure>
    <figure>
      <img width="711" height="231" src="../img/fretdeck/belts-translate-rotate.jpg" alt="Diagram of both belts moving left at different speeds, sliding the carriage and turning the pick">
      <figcaption>Different speeds, so it slides and the pick turns</figcaption>
    </figure>
    <figure>
      <img width="713" height="233" src="../img/fretdeck/belts-rotate.jpg" alt="Diagram of the belts moving in opposite directions, turning the pick in place">
      <figcaption>Opposite directions, so the pick turns in place</figcaption>
    </figure>
  </div>
</div>

<div class="media-row" style="--sum:3.5556;--row-h:420px">
  <figure style="--ratio:1.7778">
    <video class="loop" muted loop playsinline controls preload="none" poster="../img/fretdeck/pick-bench.jpg" aria-label="The differential pick on the bench, sliding its carriage along the rods while the pick turns">
      <source src="../img/fretdeck/pick-bench.mp4" type="video/mp4">
    </video>
    <figcaption>The differential on the bench, sliding the carriage and turning the pick</figcaption>
  </figure>
  <figure style="--ratio:1.7778">
    <video controls playsinline preload="none" width="960" height="540" poster="../img/fretdeck/pick-guitar.jpg" aria-label="The pick mounted on the guitar, plucking the strings">
      <source src="../img/fretdeck/pick-guitar.mp4" type="video/mp4">
    </video>
    <figcaption>On the guitar, plucking the strings (sound on)</figcaption>
  </figure>
</div>

<div class="split">
  <div class="split__text">
    <h2 id="fret-sliders">The fret sliders</h2>
    <p>Each string has its own slider that runs along the neck on two fixed rods, which limit it to one direction of travel. A belt clamped to the slider moves it to the fret for the next note.</p>
    <p>The sliders never lift off. Each one presses on its string the whole time and slides between notes, which gives the guitar a sliding sound between pitches. It also means the motors only have to overcome friction, not clamp the string down for every note.</p>
    <p>The tradeoff is that no string can ring open. Six sliders also would not fit side by side over the neck, so we stacked them. That made the mechanism taller and left a few frets out of reach. The sliders can't reach the first fret on the low E string or anything from the 16th fret up.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1200" height="652" src="../img/fretdeck/fret-sliders-cad.jpg" alt="CAD of the six fret sliders riding on rods along the guitar neck">
      <figcaption>The six sliders on the neck</figcaption>
    </figure>
    <figure>
      <img width="894" height="663" src="../img/fretdeck/fret-slider-detail-cad.jpg" alt="CAD close-up of one fret slider on its two guide rods, reaching down to a string">
      <figcaption>One slider on its guide rods</figcaption>
    </figure>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2 id="electronics">Electronics and control</h2>
    <p>Eight NEMA 17 stepper motors run the guitar, two on the pick and six on the sliders. A 24 V, 10 A supply feeds them through a fuse and an E-stop, and a buck converter steps it down for the Arduinos.</p>
    <p>Each stepper takes two pins, so eight of them used every digital pin on one Arduino Uno. We split the work across two boards, which also lets the pick and the sliders run at the same time without waiting on each other.</p>
    <p>Only the pick uses closed-loop steppers, since it changes direction fast and can't skip steps. The sliders run open-loop on A4988 drivers to keep the cost down. Because the sliders only fight friction, we set each of their drivers to about 1 A, which keeps the total draw well under what the supply and breadboard can carry.</p>
    <p>In a set, the DJ's sample pads are mapped through Ableton Live. Pressing a pad sends a phrase to the guitar. The sliders move to their pitches and the pick plucks or strums. With the sliders always on the strings, it suits lead lines and slides over a beat better than open chords.</p>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2 id="build">Building it</h2>
    <p>Most of the structure is 3D printed. A baseplate shaped to the guitar holds the pick assembly over the strings, and it echoes a shape already on the guitar so the instrument still reads as a guitar. A printed support under the neck lets the whole thing lie flat without tipping.</p>
    <p>The pick belt was the hardest part to get right. It flexed under fast direction changes and walked off the differential. We added flanges to keep it on its pulleys, swapped the plain bearings we had used as idlers for proper idler pulleys, and set-screwed every pulley to its shaft so nothing slips under load.</p>
    <p>The pick mount still flexes, so a stiffer mount is the first thing we would change. After that, we would add a way to mute strings and let them ring open, reach more of the neck, and replace the breadboard wiring with a PCB.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1143" height="705" src="../img/fretdeck/pick-carriage-cad.jpg" alt="CAD close-up of the pick carriage riding on rods above the guitar strings, with the pick hanging below it">
      <figcaption>The pick carriage above the strings</figcaption>
    </figure>
  </div>
</div>
