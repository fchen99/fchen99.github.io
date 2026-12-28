---
layout: research
published: false
title: Optimization under uncertainty
section: Research
topic: uncertainty
permalink: /research/optimization-under-uncertainty/
description: Robust, stochastic, and chance-constrained planning for EV charging and grid resilience.
---
A charging station or a storage unit is placed years before anyone knows how it will be used, or which lines the next storm will break. I study how to make these decisions so they still hold up when the forecast is wrong.

**Planning EV charging.** I simulate where and when drivers charge, accounting for travel behavior, temperature, and congestion. I then choose station locations with a robust model that allows for both uncertain demand and stations going out of service. The model covers the traffic and power networks together and is solved with a column-and-constraint generation algorithm.

**Preparing for extreme weather.** EVs and mobile storage can feed power back when lines are down. I use stochastic and chance-constrained models to decide where to build chargers, where to position storage before a storm, and how to reward private EV owners for helping. Related work selects tree removal, pole elevation, and undergrounding on a limited budget.

**Methods:** robust optimization, two-stage decomposition, stochastic programming, chance constraints, conic relaxation, Monte Carlo simulation. My [slides on robust optimization](https://drive.google.com/file/d/1uiFb2wZwL6lsC_WhWhIocgfKQUOp_eOm/view) are a short introduction.
