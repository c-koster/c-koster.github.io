---
title: Introducing Ride Vibe 
date: 2026-04-09T15:55:38-04:00
lastmod: 2026-04-09T15:55:38-04:00
author: c-koster
# avatar: /img/author.jpg
# authorlink: https://author.site
cover: images/ridevibe-cover.jpg
# covercaption: a description of the cover image
# images:
#   - /img/cover.jpg
categories:
  - category1
tags:
  - tag1
  - tag2
# nolastmod: true
# math: true
draft: false
---

Ride Vibe is a crowd forecasting app for the NYC subway: search for a station, see how busy it will be now, later today, and across the week, much like how commuters check the weather. Built for riders deciding how to plan their route around crowding and safety concerns.

<!--more-->

[demo embed]
The app is built around one hierarchical forecasting model, which is a standard time-series model (LightGBM regressor over rolling averages, station metadata, and weather, wrapped in a portable scikit-learn pipeline). It could run as real-time inference behind a Python backend, but because of cost concerns (a static site is free and does not expose me to DDOS attacks) and a preference for simplicity with batch inference, I connected to the backend only at build time. Data freshness is resolved by rebuilding the site every day.
I encoded the same crowd size information in several ways to minimize cognitive load. Namely, the station page includes a heuristic isotype indicator (rows of person icons), period-to-period comparisons ("21.70% higher than last week"), and multi-day forecasts. Also, all plots share a single color scale so a commuter doesn't have to learn a new encoding for different stations.

Code not yet public. More details are on the about page.