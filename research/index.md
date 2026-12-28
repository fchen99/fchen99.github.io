---
layout: research
published: false
title: Research
section: Research
permalink: /research/
description: Feng Chen's research on optimization under uncertainty, system coordination, and decentralized control for power systems.
---
I build optimization models for power systems whose inputs are uncertain: demand, weather, equipment failures, and what other operators will do. Most of my work uses robust, stochastic, and distributed optimization, and I increasingly combine these with learned constraints.

## Topics

<ul class="entries">
{% for r in site.data.research %}{% if r.topic %}
<li><a href="{{ r.url | relative_url }}">{{ r.title }}</a><p>{{ r.summary }}</p></li>
{% endif %}{% endfor %}
</ul>

## Projects

### TSO-DSO coordination with DER aggregators

Comparing ways for transmission and distribution system operators (TSOs and DSOs) to coordinate, and developing a new framework that fits practical market rules.

*Colorado State University, since Oct 2025. Supported by ISO New England. Advised by Prof. Zongjie Wang.*

### Wind Impact Study for Power Resilience (WISPR)

Choosing where to cut trees, raise poles, or move lines underground to reduce outages caused by falling trees.

*University of Connecticut, Jan to Aug 2025. Supported by the U.S. Department of Energy. Advised by Prof. Zongjie Wang.*

### Convex relaxations for optimal power flow

Studying second-order cone, semidefinite, and global optimization methods for security-constrained AC optimal power flow, as a research intern in the solver development group. Slides: [part I](https://drive.google.com/file/d/15c6zr7rQxl0TJokWHBCq31DkRMxpLoVQ/view), [part II](https://drive.google.com/file/d/14nF-SICr-mi43OLiPw_sftBPsPayF9Xa/view).

*Shenzhen Research Institute of Big Data, Jun to Sep 2023. Advised by Dr. Akang Wang.*

### Robust planning of EV charging stations

My master's thesis, on placing charging stations across coupled traffic and power networks. It includes STEP-TV, an [open-source simulator](https://github.com/fengchen1999/Charging_demand_simulation_STEP-TV) of charging demand.

*South China University of Technology, Jan 2022 to Jun 2024. Advised by Prof. Shaofeng Lu.*
