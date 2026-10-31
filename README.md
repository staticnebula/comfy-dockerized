# ComfyUI in Docker

ComfyUI in a locked-down container with NVIDIA GPU access. The host only shares the directories listed below.

## Prerequisites

- Docker with Compose v2
- An NVIDIA driver that supports CUDA 13 (driver 580 or newer) and `nvidia-container-toolkit`

## Usage

```sh
cp .env.example .env      # optional: change UID/GID, port or host paths
docker compose up -d --build
```

Then open http://127.0.0.1:8188. Logs: `docker compose logs -f`. Stop: `docker compose down`.

## Host directories

| Host                | Container             | Purpose                                     |
|---------------------|-----------------------|---------------------------------------------|
| `./models`          | `/data/models`        | Checkpoints, LoRAs, VAEs, etc. (`checkpoints/`, `loras/`, ...) |
| `./output`          | `/data/output`        | Generated images                            |
| `./input`           | `/data/input`         | Uploaded input images                       |
| `./user`            | `/data/user`          | Saved workflows and settings                |
| `./custom_nodes`    | `/data/custom_nodes`  | Custom nodes                                |
| `./python-packages` | `/data/python`        | pip packages that custom nodes need         |

Set `MODELS_DIR`, `OUTPUT_DIR` or `CUSTOM_NODES_DIR` in `.env` to use folders you already have. The model subfolders are mapped in `extra_model_paths.yaml`.

## Custom nodes

Clone a node into `./custom_nodes` on the host. If it has dependencies, turn on internet access, install them from inside the container, then turn it off and restart:

```sh
git clone https://github.com/<author>/<node> custom_nodes/<node>
./internet on
docker compose exec comfyui pip install --user -r /data/custom_nodes/<node>/requirements.txt
./internet off
docker compose restart
```

The image's own site-packages are read-only, so packages go to `./python-packages` and stay there across rebuilds. Delete that folder to reset them.

**Custom nodes run arbitrary Python code.** The container limits what that code can reach, and while internet access is on it can reach the network. It can also read and write every mounted directory, models and outputs included. Only install nodes you trust.

## Isolation

- Runs as an unprivileged user (UID/GID match the host user, so output files belong to you)
- Read-only root filesystem; the ComfyUI code belongs to root and cannot be changed while it runs
- Writes are limited to the mounted directories and a tmpfs at `/tmp`
- All Linux capabilities are dropped and `no-new-privileges` is set
- The port is bound to `127.0.0.1` only
- No internet access by default (see below)
- ComfyUI is pinned to a release tag (`COMFYUI_VERSION` in the `Dockerfile`)

## Internet access

ComfyUI runs on an `internal: true` network with no route out, so it can't reach the internet or your LAN. A small `proxy` container forwards the UI port to it.

Turn access on or off while the container runs, with no restart:

```sh
./internet on      # attach the comfyui-egress network
./internet off     # detach it
./internet         # show the current state
```

Access turns off again whenever the container is recreated, e.g. by `docker compose up` after a config change. While it's off, pip installs, ComfyUI-Manager and nodes that download models on first use won't work.

## Updating

Change `COMFYUI_VERSION` (and `TORCH_INDEX` if you need to) in the `Dockerfile`, then run `docker compose up -d --build`.

## AMD GPUs

Set `TORCH_INDEX` to a ROCm wheel index. In `compose.yaml`, replace the `deploy.resources` block with `devices: [/dev/kfd, /dev/dri]` and `group_add: [video, render]`.
