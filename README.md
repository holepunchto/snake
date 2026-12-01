# Snake

> P2P multiplayer snake, built on Electron with [pear-runtime](https://github.com/holepunchto/hello-pear-electron)

As made in [Pear Workshop](https://github.com/holepunchto/pear-workshop).

## Architecture

The app runs as a standard Electron application. Peer-to-peer networking via [Hyperswarm](https://github.com/holepunchto/hyperswarm) runs inside an embedded [Bare](https://github.com/nicolo-ribaudo/bare) worker spawned by `pear-runtime` — keeping Node APIs out of the sandboxed renderer process. The renderer communicates with the worker over a simple JSON IPC protocol bridged through the Electron main process.

```
renderer (sandboxed)
  └─ window.bridge (IPC via contextBridge)
       └─ electron main process
            └─ pear-runtime
                 └─ bare worker  ←→  Hyperswarm (P2P)
```

**IPC protocol**

| Direction         | Message                             | Meaning                                     |
| ----------------- | ----------------------------------- | ------------------------------------------- |
| renderer → worker | `{ type: 'join', topic }`           | Join or create a game (null topic = create) |
| renderer → worker | `{ type: 'send', data }`            | Broadcast game state to peers               |
| renderer → worker | `{ type: 'metrics', enabled }`      | Opt in to or out of metrics                 |
| worker → renderer | `{ type: 'ready', id, topic }`      | Game can start while announcing its topic   |
| worker → renderer | `{ type: 'flushed', topic }`        | Topic announced and ready to share          |
| worker → renderer | `{ type: 'connected', id }`         | Peer joined                                 |
| worker → renderer | `{ type: 'disconnected', id }`      | Peer dropped                                |
| worker → renderer | `{ type: 'data', id, payload }`     | Game state from a peer                      |
| worker → renderer | `{ type: 'update', connections }`   | Peer count changed                          |
| worker → renderer | `{ type: 'metricsSample', sample }` | A metrics sample, while opted in            |

## Development

```sh
npm install
```

```sh
npm start
```

`npm start` runs with `--no-updates` so OTA updates are disabled in development.

Start a second instance:

```sh
npm start -- --storage /tmp/second-instance
```

## Metrics

[pear-metrics](https://github.com/probe-lab/pear-metrics) samples the game swarm, the updater swarm and the worker's event loop. It is off until you tick **Collect network metrics**. The choice is saved, so it stays on after a restart until you untick the box. Once a minute it stores a sample, sealed so that only the collector can read it, and sends it to the blind peers in the app token. One sample is also logged to the developer tools console of the window.

Metrics need the app token from `pear-metrics-collector --init` in `metrics.token` in `package.json`. Without a token the checkbox does nothing.

Unticking the checkbox deletes the samples that are stored on this device. Closing the app keeps them.

The samples go over the DHT node of the updater swarm, so the sending does not show in the game swarm's numbers. Each sample says which node sends. The blind peers must be reachable on the public DHT.

## Releases

Run **Build Snake Desktop** in [pear-snake-ci-build Actions](https://github.com/holepunchto/pear-snake-ci-build/actions). Select the source ref and platforms; enable `run-stage` to stage Pear updates, or `stage-dry-run` with it to preview staging. Update the version in `package.json` before building a new release.

CI uses the shared `make-pear-app` action to run this repository's package and make commands without release credentials. It signs the resulting artifacts on separate runners and handles Pear staging. Signing credentials belong only in the CI repository's protected `release` environment.

To compile locally, run the matching command on each platform:

| Platform | Command                       | Unsigned output                     |
| -------- | ----------------------------- | ----------------------------------- |
| macOS    | `npm run package`             | `out/Snake-darwin-<arch>/Snake.app` |
| Linux    | `npm run make:linux:appimage` | AppImage under `out/make`           |
| Windows  | `npm run make:win32`          | MSIX under `out/make`               |

### Provisioning and multisig

Provisioning and multisig remain separate production operations. See [Provision](https://github.com/holepunchto/hello-pear-electron#provision) and [Multisig](https://github.com/holepunchto/hello-pear-electron#multisig) for their setup and usage.
