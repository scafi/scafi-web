# ScaFi Web

[![DOI](https://zenodo.org/badge/340867650.svg)](https://zenodo.org/badge/latestdoi/340867650)
[![CI](https://github.com/scafi/scafi-web/actions/workflows/frontend-deploy.yml/badge.svg?branch=master)](https://github.com/scafi/scafi-web/actions/workflows/frontend-deploy.yml)

ScaFi Web is an online playground for [ScaFi](https://scafi.github.io/), a Scala toolkit for Aggregate Programming.
Write an aggregate program in the browser, run it on a simulated network of devices, and watch the collective
behaviour emerge.

**[Open the playground](https://scafi.github.io/web/)** · **[Watch the demo](https://youtu.be/E-EoFmm5tuc)**

[![The ScaFi Web playground running the Gradient example](docs/images/playground.png)](https://scafi.github.io/web/)

> [!NOTE]
> The project is under development: both its API and its features may change.

## Features

- **Nothing to install**: programs are compiled to JavaScript by [Scastie](https://scastie.scala-lang.org) and
  simulated in the browser.
- **Scala 2 and Scala 3**, with a *Basic* mode for writing just the aggregate program and an *Advanced* mode for full
  Scala code.
- **Built-in examples**, from `rep` and `nbr` to gradients, channels, movement and the SCR pattern.
- **Configurable world**: describe the network, the sensors and their initial values in the *World* tab.
- **Custom rendering**: change how nodes and edges are drawn with JavaScript in the *Renderer* tab.
- **Sharing**: save programs in the browser, or share them as a link.
- **Embedding**: put a running program in any web page.

## Usage

1. Choose an example, or write your own program.
2. Press **Load** to compile and start it.
3. Use **Stop**, **Tick** and **Start** to control the simulation.
4. Press **Select** and choose some nodes, then **Show inspector** to read their values and change their sensors.

For example, this program computes the distance of each device from the nearest source:

```scala
//using StandardSensors
rep(Double.PositiveInfinity) { distance =>
  mux(sense[Boolean]("source")) { 0.0 } { minHoodPlus(nbr(distance) + nbrRange()) }
}
```

Every device shows `Infinity` until there is a source: toggle the `source` sensor of a node in the inspector, and the
distances spread through the network.

### Embedding a program

The [embed generator](https://scafi.github.io/web/?generator) builds an `<iframe>` snippet for you. You can also write
the URL by hand:

```html
<iframe src="https://scafi.github.io/web/?embed=true&example=Gradient&grid=5x5" width="100%" height="500"></iframe>
```

| Parameter | Values | Default |
| --- | --- | --- |
| `example` | Name of a built-in example | |
| `code`, `code_b64` | The program, as plain text or Base64 | |
| `world`, `world_b64` | The world description, as plain text or Base64 | |
| `renderer`, `renderer_b64` | The renderer, as plain text or Base64 | |
| `mode` | `full-scala` for full Scala code | easy Scala |
| `scala` | `2` or `3` | last version used |
| `grid` | Grid size, as `<rows>x<cols>` | `10x10` |
| `theme` | `dark`, `light` | `dark` |
| `layout` | `split-h`, `split-v`, `sim-only`, `code-only` | `split-h` |
| `controls`, `editable` | `false` to hide the controls or lock the editor | `true` |

## Development

You need [Node.js](https://nodejs.org) 20.19 or later.

```bash
cd frontend-ts
npm ci
npm run dev
```

Then open <http://localhost:4173/web/>. Compiling a program needs an internet connection, because it goes through
Scastie.

| Path | Content |
| --- | --- |
| [`frontend-ts/`](frontend-ts/README.md) | The web application, in TypeScript |
| `standalone-runtime/` | The Scala template wrapped around each program before it is compiled |
| `.github/workflows/` | Continuous integration, and deployment to GitHub Pages |

Before opening a pull request, run the checks that CI enforces, from `frontend-ts/`:

```bash
npm run format:check && npm run lint && npm test && npm run build
```

Commits follow [Conventional Commits](https://www.conventionalcommits.org).

Pushing a tag deploys the site to [scafi.github.io/web](https://scafi.github.io/web/).

## License

Released under the [Apache License 2.0](LICENSE).
