---
layout: project
type: project
image: img/groupIQP.png
weight: 8
title: "Optimizing the Honolulu bike share System for First/Last Mile Infrastructure"
date: "2025"
published: true
labels:
  - ArcGIS Pro
  - GIS Analysis
  - Survey Design
  - Data Analysis
  - Technical Writing
summary: "An IQP with Secure Bike Share in Honolulu. We used GIS suitability models and a rider survey to plan where the network should grow."
---
<div class="split">
  <div class="split__text">
    <h1 class="subtitle">Interactive Qualifying Project</h1>
    <p class="meta"><em>Secure Bike Share, Honolulu, HI &middot; Aug. to Dec. 2025</em></p>

    <p class="lead">My team spent a term in Honolulu with Secure Bike Share, which runs the city's bike share system. We studied where the network should grow and why ridership was lower than it could be.</p>

    <h2>What is an IQP?</h2>
    <p>The Interactive Qualifying Project is a nine-credit-hour degree requirement at WPI. Students work in teams with classmates outside their major on a problem where technology meets society. Sustainability is a common theme. Projects run on campus, in local communities, or at project centers around the world, and ours took us to Honolulu. <a href="https://www.wpi.edu/project-based-learning/project-based-education/interactive-qualifying-project">WPI describes the IQP in more detail here.</a></p>

    <h2>Where the stations should go</h2>
    <p>I built suitability models in ArcGIS Pro that layered census demographics, transit access, and existing bike lanes into one continuous map of Honolulu. Warmer areas score higher. In those areas, the demand and infrastructure to support a station are already there.</p>
    <p>With the current network laid on top, the map shows high-scoring areas that have no station nearby. It also shows existing stations that sit in low-scoring areas.</p>
    <p>From that map I made a shortlist of intersections for the operator to evaluate. A ranking of existing stations, weighted by ridership, flagged the ones to consider moving. Each site on the list comes with the reasoning behind it.</p>
  </div>
  <div class="split__media">
    <img width="754" height="566" src="../img/groupIQP-web.jpg" alt="IQP team in Honolulu">
    <img width="453" height="480" src="../img/classes/suitibilty_map-web.jpg" alt="ArcGIS Pro suitability surface for Honolulu with existing bike facilities and station locations overlaid">
    <img width="945" height="946" src="../img/classes/bikinewlocations-web.jpg" alt="Close-up maps of four recommended station siting areas in Honolulu with numbered candidate locations">
  </div>
</div>

<div class="split">
  <div class="split__text">
    <h2>Asking the riders</h2>
    <p>We designed a demographically conditioned survey and sent it out through the operator's 20,000-person mailing list under IRB approval. The 233 responses pointed to two main barriers.</p>
    <p>Lack of bike-friendly infrastructure was 38.2% of responses and bike shortages at stations were 34.2%. Together they made up about three quarters of all reported barriers. Station findability, brand awareness, and transit connection each landed in the single digits. The client had expected pricing and the app to rank higher, so the results changed where spending would do the most for ridership.</p>
    <p>Comparing bike share use against bus use showed that people who avoid the bus are just as likely to prefer biking as people who ride it regularly. Bike share draws riders whether or not they use transit. That supports using bus stops to reach new riders.</p>
  </div>
  <div class="split__media">
    <img width="906" height="315" src="../img/classes/bikigraph2.png" alt="Pie chart of reported barriers to bike share ridership">
    <img width="906" height="561" src="../img/classes/bikigraph.png" alt="Bar chart cross-tabulating bike share usage against bus usage">
  </div>
</div>

<h2>Deliverables</h2>
<p>I wrote the team's final technical report and the improvement plan for the client. The plan includes a matched control-group method for testing whether QR way-finding signs increase bus-to-bike transfers. With it, the operator can measure the effect before committing to a full rollout.</p>

<p class="doc-links">
  <a href="../img/classes/IQP%20Report_%20Full%20Draft.pdf">Read the Full Report</a>
  <a href="../img/classes/Prioritized%20Improvement%20Plan%20_3.pdf">Read the Prioritized Improvement Plan</a>
</p>
