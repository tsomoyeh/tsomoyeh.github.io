---
name: BFRO Bigfoot Sightings
tools: [Altair, vega-lite, Python, pandas]
image: https://raw.githubusercontent.com/UIUC-iSchool-DataViz/is445_data/main/bfro_reports_fall2022.csv
description: Two Altair/vega-lite visualizations of the BFRO Bigfoot sighting reports dataset.
custom_js:
   - https://cdn.jsdelivr.net/npm/vega@5
   - https://cdn.jsdelivr.net/npm/vega-lite@5
   - https://cdn.jsdelivr.net/npm/vega-embed@6
external_url:
---

# BFRO Bigfoot Sightings in the US

The Bigfoot Field Researchers Organization (BFRO) maintains a database of Bigfoot ("Sasquatch") sighting reports submitted by the public across the United States. This project uses the BFRO dataset to answer two basic questions: **where** are reports most concentrated, and **when** and in what **type** are reports made?

## Plot 1: Top 20 US States by Number of Bigfoot Reports

<div id="chart1" style="width: 100%; min-height: 500px;"></div>

This horizontal bar chart shows the twenty US states with the most BFRO reports filed. I used a **nominal (N)** encoding on the state axis (states are discrete categories with no inherent order) and a **quantitative (Q)** encoding on the horizontal axis for the report count. I sorted bars descending by count so the most-reported states sit at the top of the chart, which is easier to scan than alphabetical order. For color, I used a sequential green scheme tied to the same count field. Green feels natural for a "woodland cryptid" dataset and the sequential scale double-encodes the quantity — darker green bars draw the eye to the states with the most reports (Washington, California, Florida). On the analysis side, I grouped the dataset by `state` in pandas, counted each group, sorted descending, and took the top 20, which keeps the chart readable rather than cramming all 49 states in.

## Plot 2: Reports Over Time by BFRO Classification

<div id="chart2" style="width: 100%; min-height: 450px;"></div>

The BFRO classifies each report as **Class A** (clear visual sighting), **Class B** (sounds, tracks, or other indirect evidence), or **Class C** (secondhand, e.g. a story from someone else). This line chart shows the yearly count of reports for each class from 1960 to 2018. On the x-axis, year is encoded as an **ordinal (O)** type so each year is its own tick — the data is discrete yearly counts, not a continuous time series. The y-axis is **quantitative (Q)** for the report count, and class is encoded with the categorical `category10` color scheme because the three classes are unordered categories; `category10` gives three clearly distinct hues without implying a ranking.

For interactivity, I added a **dropdown binding** that lets the viewer pick which classification to focus on. The selected class is drawn with a thick line, while the other two classes fade to 25% opacity in the background. This goes beyond the built-in pan/zoom: it lets the viewer isolate one class at a time (so they can see, for example, that Class A sightings peaked around 2004 and have since declined) while still keeping the other classes visible for comparison. A simple filter would hide the context entirely; using opacity instead keeps the full picture on-screen.

<p>
<a href="https://github.com/UIUC-iSchool-DataViz/is445_data/blob/main/bfro_reports_fall2022.csv" class="btn btn-outline-primary" target="_blank">The Data</a>
<a href="https://github.com/tsomoyeh/tsomoyeh.github.io/blob/main/python_notebooks/Workbook.ipynb" class="btn btn-outline-primary" target="_blank">The Analysis</a>
</p>

<script>
  document.addEventListener("DOMContentLoaded", function() {
    vegaEmbed('#chart1', '/assets/json/bfro_states.json').catch(console.error);
    vegaEmbed('#chart2', '/assets/json/bfro_timeline.json').catch(console.error);
  });
</script>
