---
title: Reachwell county & school district analysis
date: 2026-04-09T15:06:59-04:00
lastmod: 2026-04-09T15:06:59-04:00
author: c-koster
# avatar: /images/headshot-square.jpg
# authorlink: https://author.site
cover: /images/reachwell-map.jpg
# covercaption: a description of the cover image
# images:
#   - /img/cover.jpg
categories:
  - category1
tags:
  - tag1
# nolastmod: true
# math: true
draft: false
---
I developed a likely buyers model and interactive map for Reachwell, a nonprofit running multilingual communication tools in US schools. The project has a live demo, a 3D choropleth ranking US counties by their predicted need for the service.

<!--more-->

[demo embed / screenshot. Note: the live demo omits customer predictions and client info for confidentiality, but you can toggle through the underlying Census indicators]
The core task was binary classification on US Census indicators. Counties already using Reachwell or a competitor were coded as positive examples, else negative. Notably though, I defined my optimization objective as precision@500 since the output isn't a yes/no prediction but a ranked list. This yielded a nicely interpretable metric: what percent of the first 500 titles are customer hits?

Predictions are visualized using deck.gl, with a 3D polygon layer to encode two variables at once. Polygon height represents numerically valued indicators (total households or median income), while color represents the selected percentage indicator (percent limited-English, likely-customer probability, percent school-age children in private school, etc). This lets someone scan for a high population and a target variable in a single view instead of toggling between maps. 

School districts were originally in scope but I dropped them from the final map. The polygons overlap (school district boundaries can actually overlap) and the resulting choropleth looked a little messy.
