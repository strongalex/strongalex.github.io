---
layout: project
type: project
parent: fsae
image: img/fsae/glv-box.jpg
title: "EV27 GLV Box"
date: "2026"
weight: 3.2
published: true
labels:
  - Formula SAE
  - Enclosure Design
  - Onshape
  - 3D Printing
  - Prototyping
summary: "The enclosure for EV27's low voltage electronics, from quick sketches and cartoon CAD to printed sealing tests."
# Full report button (shown at the end of the page). Use a file in this site (for example
# img/fsae/report.pdf) or a full link. Leave empty to hide the button.
report: ""
---
<div class="split">
  <div class="split__text">
    <h1 class="subtitle">WPI Formula SAE</h1>
    <p class="meta"><em>2026-2027 season</em></p>

    <h2>Designing the GLV box</h2>
    <p>The grounded low voltage (GLV) box holds the low voltage electronics on EV27. That means the GLV main board, the GLV battery, the driverless board, and the Jetson computer for the driverless system. Each of these belongs to a different member of the electrical team, and all of them were still changing while we designed the box. It had to keep the electronics dry and rigidly mounted and still let the team reach them quickly at competition.</p>
    <p>On Moonshine, the GLV box was packaged with the HV box as one assembly on top of the tractive battery. A new FSAE rule says the GLV system has to work with the tractive battery out of the car, and the driverless system adds more low voltage parts. Both led us to split the two boxes. The HV box stays on the tractive battery, and the GLV box sits directly behind it, above the inverters.</p>
    <p>Moonshine's boxes were waterproofed with tape, hot glue, silicone, and prayers. Their lids were polycarbonate bent into a U. Taking a lid off gave 180 degrees of access, and the clear lid made the inside easy to see. The bends were never consistent, though, so the lids had no chance of sealing against the boxes.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1200" height="631" src="../img/fsae/glv-box.jpg" alt="Cartoon CAD of the GLV box in the chassis, with a colored block for each board inside the enclosure">
      <figcaption>The current layout, funkless suburbia</figcaption>
    </figure>
    <figure>
      <img width="1200" height="563" src="../img/fsae/glv/placement.jpg" alt="Side view of the EV27 frame and driver model with the GLV box highlighted behind the driver">
      <figcaption>The GLV box, in orange, on EV27</figcaption>
    </figure>
  </div>
</div>

<h2>Requirements</h2>
<p>We pulled the rules for the box from the 2027 FSAE and Formula Hybrid + Electric rule sets and added needs of our own.</p>
<table class="spec">
  <thead>
    <tr><th>Requirement</th><th>Target</th></tr>
  </thead>
  <tbody>
    <tr><td>The GLV system is low voltage, grounded to the chassis, and runs with the tractive battery removed</td><td>FSAE EV.4.4.1</td></tr>
    <tr><td>Grounded parts of the car stay under the resistance limit to GLV ground</td><td>FSAE EV.7.7.2</td></tr>
    <tr><td>Low voltage batteries mount securely inside the chassis, below the shoulder belt mount</td><td>FSAE T.9.2.1</td></tr>
    <tr><td>A firewall separates the driver from any lithium battery</td><td>FSAE T.1.8.1</td></tr>
    <tr><td>Keep water out</td><td class="num">IP65</td></tr>
    <tr><td>Open the box with minimal tools, with the cables still plugged in</td><td class="num">Under 60 s</td></tr>
    <tr><td>Fit all of the electronics, with room for wiring</td><td>Team requirement</td></tr>
    <tr><td>Mount rigidly to the chassis</td><td>Team requirement</td></tr>
    <tr><td>See inside the box while it is in the car</td><td>Team requirement</td></tr>
  </tbody>
</table>
<p>We also wanted access from more than one side and a layout we could rearrange as boards and connectors changed. The mounting bolts had to be reachable from outside so the box could come out of the car with the boards still in it. Last, we wanted the connectors on the port and starboard faces.</p>

<div class="split split--stack">
  <div class="split__text">
    <h2>Archetypes</h2>
    <p>We started with ten quick sketches of how the box could open. We judged each one on how many sides it opened to, how many faces we would need to seal, and whether it fit around the chassis.</p>
    <p>In the board slides, the electronics slide out and the box stays put. In the enclosure slides, the whole enclosure moves. Every board slide moved the connectors relative to the car. The hotdog board slide needed extra cable length and hit a chassis beam, and the hamburger versions hit the rear shocks when slid out. The double and triple hotdog layouts couldn't open while the GLV battery was plugged into the main board. The enclosure slides kept the boards fixed but were hard to seal along the slide.</p>
    <p>For the lid, the trunk only opened to two sides and had a corner that was hard to seal. The podium had no top access and put the connectors on the top face. Separate removable panels would each need their own seal. That left peekaboo, which opens to four sides with one sealing face, and the diagonal cut, which opens two full sides and two half sides, also with one sealing face.</p>
  </div>
  <div class="split__media">
    <div class="media-row" style="--sum:4.5000">
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/slide-hotdog-board.jpg" alt="Top-view sketch of the hotdog board slide archetype">
        <figcaption>Hotdog board slide</figcaption>
      </figure>
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/slide-hamburger-board.jpg" alt="Top-view sketch of the hamburger board slide archetype">
        <figcaption>Hamburger board slide</figcaption>
      </figure>
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/slide-double-hotdog.jpg" alt="Top-view sketch of the double hotdog archetype">
        <figcaption>Double hotdog</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:4.5000">
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/slide-triple-hotdog.jpg" alt="Top-view sketch of the triple hotdog board slide archetype">
        <figcaption>Triple hotdog board slide</figcaption>
      </figure>
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/slide-hotdog-enclosure.jpg" alt="Top-view sketch of the hotdog enclosure slide archetype">
        <figcaption>Hotdog enclosure slide</figcaption>
      </figure>
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/slide-hamburger-enclosure.jpg" alt="Top-view sketch of the hamburger enclosure slide archetype">
        <figcaption>Hamburger enclosure slide</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:6.0000">
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/lid-trunk.jpg" alt="Side-view sketch of the trunk archetype">
        <figcaption>Trunk</figcaption>
      </figure>
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/lid-peekaboo.jpg" alt="Side-view sketch of the peekaboo archetype">
        <figcaption>Peekaboo</figcaption>
      </figure>
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/lid-podium.jpg" alt="Side-view sketch of the podium archetype">
        <figcaption>Podium</figcaption>
      </figure>
      <figure style="--ratio:1.5000">
        <img width="900" height="600" src="../img/fsae/glv/lid-diagonal.jpg" alt="Side-view sketch of the diagonal cut archetype">
        <figcaption>Diagonal cut</figcaption>
      </figure>
    </div>
  </div>
</div>

<div class="split split--stack">
  <div class="split__text">
    <h2>Cartoon CAD</h2>
    <p>Next we modeled the candidates as cartoon CAD in the chassis. Each component was a simple block, so we could see right away when a layout hit the frame or another part. The models were quick to make, so we could try odd layouts without losing much time when one didn't work. Detailed CAD waited for the design we picked.</p>
    <p>Gross funkery was the first concept, with windows in the lid and side wall. Its main problem was getting the battery out, since a diagonal frame member left little room to slide it out the side of the car. Elite funkery kept the same layout with more accurate connector placement and lid attachment.</p>
    <p>With a concept picked, we iterated on the layout inside. Saddle put the battery between two main board stacks, which was impractical. It also added a pocket below the main shelf for the remote e-stop receiver, which we nicknamed the gross funk. Split ranch split the main board across the shelf and the pocket, and high rise used tall main boards with the battery in the pocket. Suburbia put the battery and Jetson in the pocket with a short main board. It also moved the diagonal cut to the front of the box and added our first latches. Elite suburbia added better latches, a lid overhang, and space claims for every connector.</p>
    <p>On November 30 we decided to move the remote e-stop receiver to a separate container, if we use it at all. That removed the pocket and gave us funkless suburbia, the current layout.</p>
  </div>
  <div class="split__media">
    <div class="media-row" style="--sum:5.6992">
      <figure style="--ratio:1.8987">
        <img width="1200" height="632" src="../img/fsae/glv/concept-hamburger.jpg" alt="Cartoon CAD of a hamburger board slide concept in the chassis">
        <figcaption>Hamburger board slide</figcaption>
      </figure>
      <figure style="--ratio:1.8987">
        <img width="1200" height="632" src="../img/fsae/glv/concept-diagonal.jpg" alt="Cartoon CAD of a diagonal cut lid concept in the chassis">
        <figcaption>Diagonal</figcaption>
      </figure>
      <figure style="--ratio:1.9017">
        <img width="1200" height="631" src="../img/fsae/glv/concept-peekaboo.jpg" alt="Cartoon CAD of a peekaboo lid concept in the chassis">
        <figcaption>Peekaboo</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:3.8035">
      <figure style="--ratio:1.9017">
        <img width="1200" height="631" src="../img/fsae/glv/concept-gross-funkery.jpg" alt="Cartoon CAD of the gross funkery concept with windows in the lid and side wall">
        <figcaption>Gross funkery</figcaption>
      </figure>
      <figure style="--ratio:1.9017">
        <img width="1200" height="631" src="../img/fsae/glv/concept-elite-funkery.jpg" alt="Cartoon CAD of the elite funkery concept">
        <figcaption>Elite funkery</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:5.6992">
      <figure style="--ratio:1.8987">
        <img width="1200" height="632" src="../img/fsae/glv/layout-saddle.jpg" alt="Cartoon CAD layout with the battery between two main board stacks">
        <figcaption>Saddle</figcaption>
      </figure>
      <figure style="--ratio:1.9017">
        <img width="1200" height="631" src="../img/fsae/glv/layout-split-ranch.jpg" alt="Cartoon CAD layout with the main board split across the shelf and the pocket">
        <figcaption>Split ranch</figcaption>
      </figure>
      <figure style="--ratio:1.8987">
        <img width="1200" height="632" src="../img/fsae/glv/layout-high-rise.jpg" alt="Cartoon CAD layout with tall main boards">
        <figcaption>High rise</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:5.6992">
      <figure style="--ratio:1.8987">
        <img width="1200" height="632" src="../img/fsae/glv/layout-suburbia.jpg" alt="Cartoon CAD layout with the battery and Jetson in the pocket">
        <figcaption>Suburbia</figcaption>
      </figure>
      <figure style="--ratio:1.8987">
        <img width="1200" height="632" src="../img/fsae/glv/layout-elite-suburbia.jpg" alt="Cartoon CAD layout with latches and a lid overhang">
        <figcaption>Elite suburbia</figcaption>
      </figure>
      <figure style="--ratio:1.9017">
        <img width="1200" height="631" src="../img/fsae/glv-box.jpg" alt="Cartoon CAD of the current layout with no pocket">
        <figcaption>Funkless suburbia</figcaption>
      </figure>
    </div>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2>Inside the box</h2>
    <p>We laid the physical boards out on a cardboard outline of the box, which made it quick to test arrangements. The GLV main board is built as two board stacks and takes up about 200 x 150 x 80 mm. The Jetson is 110 x 110 x 70.5 mm.</p>
    <p>The electrical architecture was in flux for most of the design. Inside the box, the GLV battery powers both the main board and the driverless system, and those two talk to each other. Their outside connections were easiest to route with the main board on the port side and the driverless system on the starboard side. So the main board takes about a third of the box on the port side and the battery tucks into the front starboard corner. The driverless system, Jetson included, fills most of the rest.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="1200" height="754" src="../img/fsae/glv/cardboard.jpg" alt="GLV and driverless circuit boards and the Jetson laid out on a cardboard outline of the box">
      <figcaption>The GLV and driverless boards on a cardboard template</figcaption>
    </figure>
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2>Enclosure</h2>
    <p>We did the quick prototype CAD in Onshape, and the final enclosure will be designed in SOLIDWORKS. A bent sheet metal plate forms the front and bottom of the box. The side walls will likely be 3D printed panels with insets for aluminum connector panels, which are easier to make and swap in-house.</p>
    <p>The lid is a single bent polycarbonate panel epoxied into a 3D printed frame. The frame absorbs any error in the bend, so the sealing surface stays consistent around the box's odd shape. One gasket runs around the whole perimeter between the lid and the base.</p>
    <p>We first planned on a laser cut rubber gasket and estimated how many latches it would take to compress it about 10%. At around 100 psi of clamping pressure we would need about ten latches. The best seal could take as much as 250 psi, which would mean about 25. That estimate ignores the lid flexing between latches, so we treated it as a rough bound. Closed cell foam compresses much more easily than rubber, and we are leaning toward foam with rigid latches.</p>
  </div>
  <div class="split__media">
    <figure>
      <img width="879" height="407" src="../img/fsae/glv/cad.jpg" alt="CAD of the GLV box from the front of the car, with connector panel holes and an orange seal line between lid and base">
      <figcaption>The GLV box CAD, with the seal in orange</figcaption>
    </figure>
  </div>
</div>

<h2>Mounting and manufacturing</h2>
<p>The GLV box sits above the firewall so it is easy to reach on track days. We want the firewall as low as possible for airflow, so the top of it was the place the box could stay accessible. The box will bolt straight to the firewall, and the firewall will bolt to the frame. Cooling the Jetson is the main worry. The plan is to heat sink it to the bottom of the box, which should be well bonded to the firewall and have enough thermal mass to handle it.</p>
<p>Most of the box is 3D printed parts and flat shapes, so we plan to make most of it in-house. We will order the two large bent sheet parts, the polycarbonate lid and the bottom plate. The connector plates can be cut on a waterjet and finished with engraved labels on a router. The flat side windows can be laser cut on FRC Team 190's laser cutter, which has fume extraction for polycarbonate. The printed parts are too big for any one printer we have, so we still need to decide how to split them.</p>

<div class="split split--stack">
  <div class="split__text">
    <h2>Sealing tests</h2>
    <p>In A-term we tried to keep the access and looks of Moonshine's U-shaped lid with a better sealing interface, made by a more accurate process and epoxied to the bent polycarbonate. A scale 3D printed model with one continuous O-ring around the whole U leaked, and an O-ring would be hard to scale up as a single printed part. We then kept just one bend, which leaves most of the seal as two flat faces that a single gasket can seal. A test of the curved section let water in, but we suspect it came through the seams of the test piece and not the seal.</p>
    <p>In B-term we printed a test piece for each sealing feature and checked it for water. The window passed a splash test and held water on top for about two hours without leaking. The water evaporated before it reached the indicator sticker. The first slant test failed, since we could see light between the gasket and the sealing surface at the bends. Slant test 2 had revised geometry and let in no water, and a version with teeth also passed. The latch test, with a McMaster-Carr metal latch, let in no water.</p>
    <p>Closed cell foam compresses more easily than rubber, so we tested it next with a full printed box and a foam strip to seal the lid. The lid overhang shed the water, and nothing got in. Upside down, against the overhang, water leaked in. We traced the leak to a printing mistake. The groove for the foam came out too deep, so the lid never compressed it. A new closed cell foam clamped between two clear plastic sheets was a simple test, but it confirmed the foam holds back water.</p>
  </div>
  <div class="split__media">
    <div class="media-row" style="--sum:4.0000">
      <figure style="--ratio:1.3333">
        <img width="1200" height="900" src="../img/fsae/glv/seal-window-splash.jpg" alt="Printed window test piece wet after a splash test">
        <figcaption>Window splash test</figcaption>
      </figure>
      <figure style="--ratio:1.3333">
        <img width="1200" height="900" src="../img/fsae/glv/seal-window-result.jpg" alt="Inside of the window test piece with a dry water indicator sticker">
        <figcaption>Window test result</figcaption>
      </figure>
      <figure style="--ratio:1.3333">
        <img width="1200" height="900" src="../img/fsae/glv/seal-slant-cad.jpg" alt="CAD of the slant test piece with its gasket groove">
        <figcaption>Slant test CAD</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:4.0000">
      <figure style="--ratio:1.3333">
        <img width="1200" height="900" src="../img/fsae/glv/seal-slant-gaps.jpg" alt="Printed slant test piece with an orange gasket that gaps at the bends">
        <figcaption>Gasket gaps in the first slant test</figcaption>
      </figure>
      <figure style="--ratio:1.3333">
        <img width="1200" height="900" src="../img/fsae/glv/seal-slant2-teeth.jpg" alt="Printed slant test 2 piece with a gasket and a water indicator sticker">
        <figcaption>Slant test 2 with teeth</figcaption>
      </figure>
      <figure style="--ratio:1.3333">
        <img width="1200" height="900" src="../img/fsae/glv/seal-latch.jpg" alt="Printed test piece clamped shut with metal latches">
        <figcaption>Latch test</figcaption>
      </figure>
    </div>
    <div class="media-row" style="--sum:4.0000">
      <figure style="--ratio:1.3333">
        <img width="1200" height="900" src="../img/fsae/glv/seal-foam-box.jpg" alt="Printed test box under a running faucet">
        <figcaption>Foam box test</figcaption>
      </figure>
      <figure style="--ratio:1.3333">
        <img width="1200" height="900" src="../img/fsae/glv/seal-foam-box-flipped.jpg" alt="Printed test box upside down under a running faucet">
        <figcaption>Foam box test, upside down</figcaption>
      </figure>
      <figure style="--ratio:1.3333">
        <img width="1200" height="900" src="../img/fsae/glv/seal-foam-clamp.jpg" alt="Closed cell foam clamped between two clear plastic sheets">
        <figcaption>New foam clamp test</figcaption>
      </figure>
    </div>
  </div>
</div>
