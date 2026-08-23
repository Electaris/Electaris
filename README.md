<div align="center">

# Electaris

### Interactive election models, historical replay systems, and geographic data visualization

[Presidential Atlas](https://electaris.github.io/election-atlas/election-atlas) · [France Atlas](https://electaris.github.io/election-atlas/france-atlas) · [Canada Atlas](https://electaris.github.io/election-atlas/canada-atlas) · [Sandbox 2.0 Demo](https://electaris.github.io/election-sandbox-demo/)

</div>

<a href="https://electaris.github.io/election-atlas/election-atlas">
  <img alt="Presidential Atlas election-night replay" src="https://raw.githubusercontent.com/Electaris/election-atlas/main/docs/images/us-election-night-2020.png" width="100%" />
</a>

## What I build

Electaris explores elections as geographic systems. The projects here combine official results, explicit modeling assumptions, deterministic replay engines, and editorial data visualization.

The goal is not merely to recolor a map. It is to make the path from local returns to statewide and national outcomes understandable.

## Featured projects

| Project | What it does |
| --- | --- |
| [Presidential Atlas](https://github.com/Electaris/election-atlas) | Interactive 3D election maps and reconstructed election-night experiences for the United States, France, and Canada. |
| [Sandbox 2.0](https://github.com/Electaris/election-sandbox-2) | A precinct-level laboratory for building election counterfactuals and watching those scenarios count through detailed local returns. |
| [Sandbox 2.0 Public Demo](https://github.com/Electaris/election-sandbox-demo) | A lightweight national preview built from the certified 2024 baseline. |

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/Electaris/election-sandbox-2">
        <img alt="Pennsylvania 3D Swingometer laboratory" src="https://raw.githubusercontent.com/Electaris/election-sandbox-2/main/docs/review/v0.19.1-supervisor-review/screenshots/03-pennsylvania-3d-laboratory.png" />
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/Electaris/election-sandbox-2">
        <img alt="Sandbox 2.0 Election Night workspace" src="https://raw.githubusercontent.com/Electaris/election-sandbox-2/main/docs/review/v0.26b-reporting-velocity/screenshots/integrated-election-night-desktop.png" />
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Model the electorate</strong></td>
    <td align="center"><strong>Direct election night</strong></td>
  </tr>
</table>

## Current focus

Sandbox 2.0 currently connects three detailed state foundations to one persistent 3D map:

- explicit turnout, preference, and third-party assumptions;
- exact county and reporting-unit contribution ledgers;
- deterministic precinct, VTD, and ward election-night replay;
- national popular-vote and Electoral College consequences;
- evidence boundaries for residual, unmatched, and off-map votes.

## Working principles

- **Detailed data or no invented return.** Unsupported geography stays unavailable.
- **Votes and chronology remain separate.** User scenarios set the endpoint; candidate-blind schedules determine arrival order.
- **Every number should reconcile.** Local units rebuild counties, states, and the national result.
- **Design should explain the model.** 3D, charts, and editorial typography must earn their space.

## Tools

`TypeScript` · `React` · `deck.gl` · `ECharts` · `GeoJSON` · `TopoJSON` · `Web Workers` · `Playwright`

---

<div align="center">

Building election software that makes the count visible.

</div>
