---
title: 'MAPS: Multimodal Analysis Port Simulation'
layout: maps
url: /MAPS/
description: MAPS (Multimodal Analysis Port Simulation) simulates multimodal ports. Try the demo, get the code, and read the documentation and paper.
---

MAPS simulates a port as one integrated system: the anchorage, the navigation channel, the container, liquid bulk, and dry bulk terminals, and the trucks, trains, and pipelines that serve them. With it, you can run base and expanded channel scenarios, simulate disruptions such as fog, tropical storms, and hurricanes, perform what-if analysis, and identify bottlenecks across the port.

- **Experience a demo.** Watch 30 days of simulated operations at a generic port, right in your browser. [[Open the demo]](https://debojjalb.github.io/uploads/port-replay.html)

- **Star the repo.** The code is open source. If you find MAPS useful, a star on GitHub helps others find it. [[Code on GitHub]](https://github.com/spartalab/port-simulation)

- **Read the documentation.** The simulation manual covers the scope of the simulation, input data, and example outputs. [[Manual]](https://github.com/spartalab/port-simulation/raw/main/simulation_documentation/Simulation_Manual.pdf)

- **Read the paper.** A Simulation Framework for Evaluating Impacts of Expansion Projects on Multimodal Port System Capacity and Resilience. We use MAPS to study a channel expansion at the Port of Houston, the largest U.S. port by waterborne tonnage. [[Preprint]](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7447899)

## Demo features

<figure class="figure-large">
  <a href="https://debojjalb.github.io/uploads/port-replay.html"><img src="/images/research/maps-demo.jpg" alt="Screenshot of the MAPS demo: vessels waiting in the anchorage, a channel divided into ten sections, and container, dry bulk, and liquid bulk terminals"></a>
  <figcaption>The MAPS demo: vessels wait in the anchorage (left), transit the shared channel, and are served at the terminals. Click the picture to open the demo.</figcaption>
</figure>

Press play and watch vessels arrive, wait in the anchorage, sail through the channel, and load or unload at the terminals. Then try clicking on things:

- **Click a vessel** to see its full timeline: when it arrived, how long it waited, when it entered each channel section, when it docked, and when it departed. You can also see its size, pilots, tugs, and cargo progress, and click any event to jump to that moment.

- **Click a section of the channel** to see its width, how much of that width is in use, how many vessels are inside, and the time gap between the last vessels that entered.

- **Click a terminal** to see its berths, how full its storage is, and its truck and rail queues.

- **Look for red vessels.** They are held back by a channel restriction or waiting at their berth to depart. If a restriction is holding a vessel, click it to see which one.

- **See the performance plots** below the map: the anchorage queue, channel utilization, berth and storage utilization at each terminal, and truck and rail queues. Click anywhere on a plot to jump to that time.

<figure class="figure-large">
  <a href="https://debojjalb.github.io/uploads/port-replay.html"><img src="/images/research/maps-demo-plots.jpg" alt="Plots from the MAPS demo: number of vessels in the anchorage queue and percentage of channel sections in use over 30 days"></a>
  <figcaption>Two of the performance plots: vessels in the anchorage queue (top) and share of channel sections in use (bottom). Click the picture to open the demo.</figcaption>
</figure>

You can also search for a vessel by its ID, speed up the replay, or jump to any hour. The demo is about 80 MB, so it is best opened on a computer.

## Connect with me

**Debojjal Bagchi**, PhD Candidate  
The University of Texas at Austin  
Email: [debojjalb@utexas.edu](mailto:debojjalb@utexas.edu)  
[[Website]](https://debojjalb.github.io/) [[LinkedIn]](https://www.linkedin.com/in/debojjal-bagchi)

MAPS is joint work with Kyle Bathgate, Kenneth N. Mitchell, Magdalena I. Asborno, Marin M. Kress, and Stephen D. Boyles. See [the paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7447899) for details.

This work was partially funded through U.S. Army Engineer Research and Development Center (ERDC) contract #W912HZ23C0052, “Data-Driven, Multimodal Freight Modeling for Waterways and Ports.” This work was also partially supported by the University Transportation Center National Center for Understanding Future Travel Behavior and Demand. The findings of this study reflect the authors’ work and are not official policies or standards of the U.S. Army Corps of Engineers.
