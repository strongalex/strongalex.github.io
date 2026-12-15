---
layout: project
type: project
parent: fsae
image: img/fsae/pedal-box.jpg
title: "EV27 Pedal Box"
date: "2026"
weight: 3.1
published: true
labels:
  - Formula SAE
  - Mechanical Design
  - CNC Machining
  - SOLIDWORKS
  - FEA
summary: "A smaller, lighter redesign of the EV27 pedal box that is easier to adjust. The pedal slide was the main part of my work."
# Full report button (shown at the end of the page). Use a file in this site (for example
# img/fsae/report.pdf) or a full link, as here. Leave empty to hide the button.
report: "https://drive.google.com/file/d/1NY4Khb5JBtzJENFECw4i1LVWxYvGauaG/view?usp=sharing"
---
<div class="split">
  <div class="split__text">
    <h1 class="subtitle">WPI Formula SAE</h1>
    <p class="meta"><em>2026-2027 season</em></p>

    <h2>Redesigning the pedal box</h2>
    <p>The pedal box is how the driver brakes and accelerates. The accelerator and brake pedals are worked by the right and left foot. Sensors at the accelerator's pivot record its position, and the brake pedal's motion is amplified by the master cylinders, which push fluid through the brake lines to the front and rear brakes. All of it sits on a platform that moves toward or away from the driver to fit different heights.</p>
    <p>The previous car, Moonshine, had its pedal box designed in 2024 and updated in 2025. Its adjustment mechanism was prone to binding, and the pedals and baseplate were bulkier than they needed to be. Those problems, plus EV27's narrower chassis, made this a good opportunity to redesign the whole thing.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1025" height="777" src="../img/fsae/pedal-box.jpg" alt="CAD render of the EV27 pedal box on its slide">
      <figcaption>The EV27 pedal box</figcaption>
    </figure>
    <figure>
      <img width="960" height="747" src="../img/fsae/pedal-box-moonshine.jpg" alt="CAD render of Moonshine's pedal box">
      <figcaption>Moonshine's pedal box</figcaption>
    </figure>
  </div>
</div>

<h2>Choosing a design</h2>
<p>I started by collecting the rules that apply, from the FSAE and Formula Hybrid + Electric 2027 rule sets, and adding requirements of our own. These shaped the design the most.</p>
<table class="spec">
  <thead>
    <tr><th>Requirement</th><th>Target</th></tr>
  </thead>
  <tbody>
    <tr><td>Carry the brake pedal load without failure of the brake system, pedal box, chassis mounting, or pedal adjustment</td><td class="num">2,000 N (FSAE T.3.2.2)</td></tr>
    <tr><td>Fit drivers from a 5th-percentile female to a 95th-percentile male</td><td class="num">200 mm of travel, 25 mm per notch</td></tr>
    <tr><td>Lock positively at every adjustment position</td><td>Team requirement</td></tr>
    <tr><td>Adjust with one person and no tools</td><td class="num">Under 30 s</td></tr>
    <tr><td>Hard stops at both ends of the rail travel, to prevent derailment</td><td>Team requirement</td></tr>
    <tr><td>Room on the carriage for the pedal sensors and a waterproof pedal board</td><td>Team requirement</td></tr>
    <tr><td>Treat every brake fastener as critical</td><td>Grade 5, 8.8, or AN, with positive locking</td></tr>
  </tbody>
</table>
<p>From there I researched ten potential archetypes, including the dovetail rail design on Moonshine. I ruled out a lathe-tailstock-style clamp, a lead screw, and independent left and right pedals because of complexity, packaging, or the lack of a positive lock. The design I picked is close to the existing one, with a few changes.</p>

<div class="split">
  <div class="split__text">
    <h2>How the slide works</h2>
    <p>Four steel tabs are welded to the chassis tubes, and a carrier plate bolts to the tabs. Two igus WS-10 rails mount to the carrier plate, and four stainless steel pillow blocks ride on them. The pedal assembly bolts to a carriage plate on top of the pillow blocks.</p>
    <p>The carrier plate is the biggest change from Moonshine. It lets the pedal box be assembled and checked for binding outside the car. It also keeps the pin holes out of the rails, and the rails no longer depend on precisely placed tabs.</p>
    <p>The fore tabs are 1 x 1 inch steel box tube with 1/8-inch walls, and the aft tabs are 1/8-inch steel plate. The carrier and carriage plates are 1/4-inch 6061-T6 aluminum, and the rails mount to the carrier plate with eight #10-32 bolts and nylock nuts.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1096" height="614" src="../img/fsae/pedal-slide.jpg" alt="CAD render of the pedal slide: carriage plate on rails, with quick-release pins">
      <figcaption>The pedal slide</figcaption>
    </figure>
    <figure>
      <img width="1186" height="732" src="../img/fsae/slide-integration.jpg" alt="CAD render of the slide with the carrier plate and the fore and aft tabs">
      <figcaption>The slide with its carrier plate and tabs</figcaption>
    </figure>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2>Carriage and pins</h2>
    <p>The carriage is the carriage plate, two pin blocks, and the four pillow blocks, with the pedal assembly mounted on top. A slot in the carriage plate works as a handle for pushing it along the rails.</p>
    <p>The pin blocks sit on either side of the carriage and reach around the carrier plate, which puts each pin in double shear and makes it less likely to bind. The pins are 5/16-inch L-handle quick-release pins. They are thicker than Moonshine's and oversized for the job so they last. The pin blocks are machined from 6061-T6 aluminum billet.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1037" height="703" src="../img/fsae/carriage-assembly.jpg" alt="CAD render of the carriage assembly with its slot handle and quick-release pins">
      <figcaption>Carriage assembly</figcaption>
    </figure>
    <figure>
      <img width="955" height="523" src="../img/fsae/pin-block-section.jpg" alt="Section view through the pin blocks showing the pins passing through the carrier plate">
      <figcaption>Section through the pin blocks</figcaption>
    </figure>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2>Working with igus</h2>
    <p>Another change from Moonshine was moving from custom rails to igus rails. We set up a meeting with igus over email, and they sent a free set of rail samples to test.</p>
    <p>The pillow blocks run on self-lubricating polymer liners, so the slide needs no grease and doesn't pick up dirt and debris from drivers' shoes. The liners also tolerate small misalignments and contamination that would make a ball bearing carriage bind or skip, so the adjustment stays smooth. The rails are hard anodized aluminum to keep the weight down, and the pillow blocks are stainless steel so they resist corrosion in the wet.</p>
    <p>Because the system is off the shelf, it has published load ratings. They are 3,800 N in lift-off and compression and lower in the Coz&minus; direction. igus sponsored the rails and pillow blocks, which cut the cost of the slide by about $228.</p>
    <p>We ordered the rails and pillow blocks from igus at the start of B-term. The order included a floating version of the stainless steel pillow blocks, which our igus contact found for us. Over the break between A-term and B-term we presented our critical design review to igus, and they had no major changes for us.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1400" height="1050" src="../img/fsae/igus-samples.jpg" alt="Box of rail samples from igus, opened on a workshop bench">
      <figcaption>Samples from igus</figcaption>
    </figure>
    <figure>
      <img width="1050" height="700" src="../img/fsae/igus-rail.jpg" alt="Close-up of a drylin W single rail">
      <figcaption>drylin W single rail, WS-10</figcaption>
    </figure>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2>Checking the design</h2>
    <p>I checked the slide against the 2,000 N brake pedal load, with hand calculations first and then FEA. The hand calculations covered the igus pillow blocks in the worst case, which is yaw on the carriage from pushing on either pedal.</p>
    <table class="spec">
      <thead>
        <tr><th>Load case</th><th>Rated</th><th>Experienced</th><th>Factor of safety</th></tr>
      </thead>
      <tbody>
        <tr><td>Lift-off / compression</td><td class="num">3,800 N</td><td class="num">1,883.6 N</td><td class="num">2.0</td></tr>
        <tr><td>Block side load, Coz+</td><td class="num">3,800 N</td><td class="num">1,280.8 N</td><td class="num">3.0</td></tr>
        <tr><td>Block side load, Coz&minus;</td><td class="num">950 N</td><td class="num">1,280.8 N</td><td class="num low">0.7</td></tr>
        <tr><td>Pin shear</td><td class="num">64,000 N</td><td class="num">2,000 N</td><td class="num">32.0</td></tr>
      </tbody>
    </table>
    <p>The lowest number is the side load on the pillow blocks in the Coz&minus; direction, at 0.7. That is acceptable because the calculation assumes the pins take none of the load, and only two of the blocks are loaded in that weaker direction.</p>
    <p>I also compared igus rail sizes by their deflection under 1,000 N per rail. Held by the carrier plate over a 50 mm span, a WS-10 rail has a top-to-bottom factor of safety of 152. Across the 450 mm between the tabs it would be 0.21. With the rails tied to the carrier plate, the strength rating of the pillow blocks sets the size. That is why we went with the heavy-duty stainless steel pillow blocks.</p>
    <p>FEA covered the five custom parts. Each study fixed the holes or tube ends that tie a part to the next one and loaded the holes that carry the force. The tab models include a 3 mm fillet weld to the chassis tube. Every part clears yield, and the lowest factor of safety is 2.0, on the fore tabs.</p>
    <table class="spec">
      <thead>
        <tr><th>Part</th><th>Load</th><th>Max displacement</th><th>Min. factor of safety</th></tr>
      </thead>
      <tbody>
        <tr><td>Carriage plate</td><td class="num">4,000 N</td><td class="num">0.01 mm</td><td class="num">11</td></tr>
        <tr><td>Pin block</td><td class="num">2 x 2,000 N</td><td class="num">0.008 mm</td><td class="num">8.8</td></tr>
        <tr><td>Carrier plate</td><td class="num">2,000 N</td><td class="num">0.2 mm</td><td class="num">3.8</td></tr>
        <tr><td>Fore tab</td><td class="num">2,000 N</td><td class="num">0.05 mm</td><td class="num">2.0</td></tr>
        <tr><td>Aft tab</td><td class="num">2,000 N</td><td class="num">0.02 mm</td><td class="num">3.8</td></tr>
      </tbody>
    </table>
  </div>
  <div class="split__media">
    <div class="gallery gallery--stack">
      <figure>
        <img width="1236" height="625" src="../img/fsae/fea-carriage-plate.jpg" alt="FEA factor of safety plot of the carriage plate">
        <figcaption>Carriage plate, minimum factor of safety 11</figcaption>
      </figure>
      <figure>
        <img width="938" height="460" src="../img/fsae/fea-pin-block.jpg" alt="FEA factor of safety plot of a pin block">
        <figcaption>Pin block, 8.8</figcaption>
      </figure>
      <figure>
        <img width="1271" height="746" src="../img/fsae/fea-carrier-plate.jpg" alt="FEA factor of safety plot of the carrier plate">
        <figcaption>Carrier plate, 3.8</figcaption>
      </figure>
      <figure>
        <img width="891" height="622" src="../img/fsae/fea-fore-tab.jpg" alt="FEA factor of safety plot of a fore tab with its weld">
        <figcaption>Fore tab, 2.0</figcaption>
      </figure>
      <figure>
        <img width="1066" height="599" src="../img/fsae/fea-aft-tab.jpg" alt="FEA factor of safety plot of an aft tab with its weld">
        <figcaption>Aft tab, 3.8</figcaption>
      </figure>
    </div>
  </div>
</div>

<h2>The rest of the pedal box</h2>
<p>Around the slide, the team worked out the pedals and brake hardware. Moonshine's drivers liked the gas pedal but wanted a stiffer brake pedal, so EV27's brake pedal ratio dropped from 4.3 to 4.04. The rules require two springs on the accelerator where Moonshine had one gas strut, so the accelerator ratio went from 2.32 to 4.61 to keep the same feel.</p>
<p>Tilton 78-series master cylinders (7/10-inch front, 15/16-inch rear) and a Tilton 900-series balance bar are sized to hit a 65% brake bias. They feed four-piston ISR calipers in front and two-piston ISR calipers in the rear, all with 25 mm pistons. The pedal footprint came down by 0.33 inch so that a 95th-percentile male still fits behind EV27's shorter nose.</p>

<div class="split split--stack">
  <div class="split__text">
    <h2>Lighter pedals and a new hard stop</h2>
    <p>In A-term, FEA at 2,000 N gave minimum factors of safety of 5.42 on the brake pedal and 4.2 on the accelerator pedal. A review in B-term found room to take more weight out, since 4.2 was much higher than necessary. The team cut 3/4-inch slots into the sides of each pedal, away from the bolt holes. That took 0.25 lb off each pedal, or 0.5 lb in total.</p>
    <p>The lightened pedals went back through FEA at the same 2,000 N. The accelerator pedal was loaded against its positive hard stop and came out at 3.7. The brake pedal study included its pivot, face, master cylinders, and balance bar, and came out at 2.3.</p>
    <p>The rules require a hard stop on the accelerator in both directions. The A-term negative hard stop had very little contact with the pedal. That raised concerns about the sensor readings, since one degree of variance can cause an accelerator fault. The new stop is a flat face on the pedal that meets a flat face on the accelerator pivot, with 0.15 inch of contact. In FEA, a 2,000 N load on the heel cup stood in for the driver's heel. The hard stop came out at 1.2.</p>
  </div>
  <div class="split__media">
    <div class="media-row" style="--sum:3.3929">
      <figure style="--ratio:1.0612">
        <img width="1005" height="947" src="../img/fsae/lightened-pedals.jpg" alt="CAD render of the brake and accelerator pedals with slots cut into their sides">
        <figcaption>The lightened pedals</figcaption>
      </figure>
      <figure style="--ratio:1.3205">
        <img width="1236" height="936" src="../img/fsae/fea-accel-pedal.jpg" alt="FEA factor of safety plot of the lightened accelerator pedal">
        <figcaption>Accelerator pedal, 3.7</figcaption>
      </figure>
      <figure style="--ratio:1.0112">
        <img width="816" height="807" src="../img/fsae/fea-brake-pedal.jpg" alt="FEA factor of safety plot of the lightened brake pedal">
        <figcaption>Brake pedal, 2.3</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:4.1636">
      <figure style="--ratio:1.4157">
        <img width="722" height="510" src="../img/fsae/hard-stop-pedal.jpg" alt="CAD close-up of the flat hard stop face on the accelerator pedal">
        <figcaption>Hard stop face on the pedal</figcaption>
      </figure>
      <figure style="--ratio:1.4792">
        <img width="1102" height="745" src="../img/fsae/hard-stop-pivot.jpg" alt="CAD render of the accelerator pivot with its flat hard stop face">
        <figcaption>Hard stop face on the pivot</figcaption>
      </figure>
      <figure style="--ratio:1.2687">
        <img width="1138" height="897" src="../img/fsae/fea-hard-stop.jpg" alt="FEA factor of safety plot of the accelerator pedal against its negative hard stop">
        <figcaption>Negative hard stop, 1.2</figcaption>
      </figure>
    </div>
  </div>
</div>

<div class="split split--stack">
  <div class="split__text">
    <h2 id="manufacturing">Manufacturing</h2>
    <p>In B-term we made the pedal slide. The 6061 billet came from Peterson Steel, and the plate stock and hardware came from McMaster-Carr.</p>
    <p>I machined the pin blocks on a Haas VF-4SS CNC mill from 6061-T6 aluminum billet. Each one took five operations, and the third bored the pin holes to size for a good fit on the pins. These photos and the video follow some of that work, from raw stock to finished pin blocks.</p>
  </div>
  <div class="split__media">
    <div class="media-row" style="--sum:2.6667">
      <figure style="--ratio:1.3333">
        <img width="1400" height="1050" src="../img/fsae/manufacturing/raw-stock.jpg" alt="Two lengths of aluminum billet on a bench">
        <figcaption>Raw billet</figcaption>
      </figure>
      <figure style="--ratio:1.3333">
        <img width="1400" height="1050" src="../img/fsae/manufacturing/stock-squared.jpg" alt="Aluminum billet squared up and held in a vise in the mill">
        <figcaption>Billet squared up in the vise</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:3.1111">
      <figure style="--ratio:1.3333">
        <img width="1400" height="1050" src="../img/fsae/manufacturing/probing.jpg" alt="A touch probe reading the pin block held in the vise">
        <figcaption>Touch probe over the pin block</figcaption>
      </figure>
      <figure style="--ratio:1.7778">
        <video class="loop" muted loop playsinline controls preload="none" poster="../img/fsae/manufacturing/machining.jpg" aria-label="The pin block being probed">
          <source src="../img/fsae/manufacturing/machining.mp4" type="video/mp4">
        </video>
        <figcaption>The pin block being probed</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:4">
      <figure style="--ratio:1.3333">
        <img width="1400" height="1050" src="../img/fsae/manufacturing/pockets.jpg" alt="Aluminum pin block in the vise with three pockets machined">
        <figcaption>Pin block with its pockets machined</figcaption>
      </figure>
      <figure style="--ratio:1.3333">
        <img width="1400" height="1050" src="../img/fsae/manufacturing/finished-in-vise.jpg" alt="Finished aluminum pin block in the vise with two counterbored holes">
        <figcaption>Finished pin block in the vise</figcaption>
      </figure>
      <figure style="--ratio:1.3333">
        <img width="1400" height="1050" src="../img/fsae/manufacturing/finished-parts.jpg" alt="Finished aluminum pin blocks on a bench, one assembled with quick-release pins">
        <figcaption>Finished pin blocks, with quick-release pins fitted</figcaption>
      </figure>
    </div>
  </div>
</div>

<div class="split split--stack">
  <div class="split__text">
    <h2>Rails and plates</h2>
    <p>We machined the three rails ourselves. Pre-drilled rails from igus would have left the hole tolerances out of our control. Each rail took one operation to face the sides and counterbore the bolt holes, and all three took about 30 minutes of machine time.</p>
    <p>The carrier and carriage plates needed tight tolerances and 3D features, so we wanted them on the Haas. Fixturing them and cutting the outer contour there would have been hard with our setup. We cut the blanks on the ShopSabre CNC router instead, then moved them to the Haas for the 3D features and final hole sizes. The carriage plate took one ShopSabre operation and two on the Haas, one for each side. The carrier plate took one of each. Since A-term, the carriage plate has also gained mounting holes for the electrical system.</p>
    <p>After the first assembly it was hard to get all four pins in at once. We slotted the pin holes in the carrier plate to fix this. The pin block geometry let us slot them across the direction of travel without adding slop along it. Re-tramming the plate on the Haas for this took extra time.</p>
  </div>
  <div class="split__media">
    <div class="media-row" style="--sum:2.6652">
      <figure style="--ratio:1.3326">
        <img width="1214" height="911" src="../img/fsae/manufacturing/carriage-shopsabre.jpg" alt="Aluminum plate being cut on a CNC router bed">
        <figcaption>Carriage plate blank on the ShopSabre</figcaption>
      </figure>
      <figure style="--ratio:1.3326">
        <img width="1214" height="911" src="../img/fsae/manufacturing/carriage-finished.jpg" alt="Finished aluminum carriage plate with its handle slot and pocketed underside">
        <figcaption>Finished carriage plate</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:2.6647">
      <figure style="--ratio:1.3326">
        <img width="1214" height="911" src="../img/fsae/manufacturing/carrier-finished.jpg" alt="Finished aluminum carrier plate with triangular lightening pockets">
        <figcaption>Finished carrier plate</figcaption>
      </figure>
      <figure style="--ratio:1.3321">
        <img width="1400" height="1051" src="../img/fsae/manufacturing/carrier-slot.jpg" alt="Carrier plate on the Haas mill bed while its pin holes are slotted">
        <figcaption>Slotting the carrier plate pin holes</figcaption>
      </figure>
    </div>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2>Assembling the slide</h2>
    <p>The order of assembly mattered. The right order made the pins easier to insert and let the slide travel more freely. This is the order we used.</p>
    <ol>
      <li>Leave the slotted pin block and the rails loose.</li>
      <li>Pin the carriage in the close position.</li>
      <li>Tighten the close rail bolts.</li>
      <li>Move the carriage to the far position and insert the pins.</li>
      <li>Tighten the far rail bolts.</li>
      <li>Tighten the pin block bolts.</li>
    </ol>
    <p>The slide moves freely, and the pins are easy to remove and install. It still meets every requirement we set at the start of the project. All that is left on the slide is the tabs and safety wire holes in the bolts.</p>
    <p>The pedal arms and pivots are next. They will be machined in-house from 6061 aluminum over winter break.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1400" height="1129" src="../img/fsae/manufacturing/slide-far.jpg" alt="Assembled pedal slide with the carriage at the far end of the rails">
      <figcaption>The finished pedal slide, far position</figcaption>
    </figure>
    <figure>
      <img width="1400" height="1046" src="../img/fsae/manufacturing/slide-close.jpg" alt="Assembled pedal slide with the carriage at the close end of the rails">
      <figcaption>Close position</figcaption>
    </figure>
  </div>
</div>
