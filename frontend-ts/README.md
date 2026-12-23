# frontend-ts

The ScaFi Web frontend: a TypeScript application built with [Vite](https://vite.dev), with
[CodeMirror](https://codemirror.net) as its editor and no UI framework.

## Commands

```bash
npm ci               # install the dependencies
npm run dev          # start the development server
npm test             # run the unit tests
npm run build        # type-check and build into dist/
npm run lint         # check the code with ESLint
npm run format       # format the code with Prettier
npm run precompile   # precompile the examples and embeds through Scastie
```

You can also start the development server from the root of the repository. The script installs the dependencies if they
are missing and picks a free port:

```bash
./run-frontend-ts.sh
HOST=0.0.0.0 PORT=4174 ./run-frontend-ts.sh   # change host and port
```

## How a program runs

1. The program and the world description are wrapped in the
   [runtime template](../standalone-runtime/src/main/template/ScafiStandaloneRuntime.template.scala).
2. Scastie compiles the result to JavaScript. A cached or precompiled result is used instead, when there is one.
3. The JavaScript is loaded in a Web Worker, or in the page if that fails, and exposes the `scafiStandalone` API.
4. The state of the simulation is converted into a graph snapshot, which the renderer draws.

## Structure

| Path | Content |
| --- | --- |
| `src/domain/contracts.ts` | Types shared by all the layers |
| `src/services/scastie/` | Source wrapping, compilation through Scastie, mapping of errors to the user's code |
| `src/services/standalone/` | Runtime loading, simulation session, conversion of the state into a graph |
| `src/services/serialization/` | Serialization of the runtime configuration |
| `src/services/config/` | World description, and persistence of the configuration and of the editor content |
| `src/services/examples/` | Loading of the examples, with a cached fallback |
| `src/state/` | Application store and typed event bus |
| `src/app/composition-root.ts` | Creation and wiring of the services |
| `src/app/scafi-web-app.ts` | Application facade used by the UI |
| `src/app/*-shell.ts`, `src/app/embed-generator.ts` | The three pages: playground, embed (`?embed`) and embed generator (`?generator`) |
| `src/app/components/`, `src/app/renderer/` | UI components and simulation renderers |
| `public/config/examples.json` | The built-in examples |
| `scripts/precompiled-embeds.txt` | Extra embeds to precompile when the site is deployed |

Tests live next to the code they cover, as `*.test.ts`.
