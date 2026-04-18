# H2O LLM Studio Docker Setup for RTX 5090 / CUDA 12.8

This repository provides a Docker-based H2O LLM Studio setup for NVIDIA RTX 50-series GPUs, including the RTX 5090 and RTX 5090 Laptop GPU.

The goal is to make H2O LLM Studio easier to run on newer Blackwell GPUs by rebuilding the official H2O LLM Studio image with a PyTorch CUDA 12.8 wheel and adding a Docker Compose configuration with persistent local storage.

## Why This Exists

The out-of-the-box H2O LLM Studio Docker image may ship with a PyTorch build that supports CUDA architectures only up to `sm_90`. On an RTX 5090 Laptop GPU, PyTorch reports the GPU as compute capability `sm_120`.

That mismatch can produce warnings like:

```text
NVIDIA GeForce RTX 5090 Laptop GPU with CUDA capability sm_120 is not compatible with the current PyTorch installation.
The current PyTorch install supports CUDA capabilities sm_50 sm_60 sm_70 sm_75 sm_80 sm_86 sm_90.
```

The H2O LLM Studio web UI can still start, but actual GPU work can fail when PyTorch launches CUDA kernels:

```text
RuntimeError: CUDA error: no kernel image is available for execution on the device
```

This project fixes that by replacing the PyTorch packages inside the H2O LLM Studio container with CUDA 12.8 builds from the official PyTorch wheel index:

```bash
pip install --force-reinstall --no-cache-dir \
  torch torchvision torchaudio \
  --index-url https://download.pytorch.org/whl/cu128
```

As of April 18, 2026, the official PyTorch local installation selector lists CUDA 12.8 as a supported Linux pip compute platform. See the official PyTorch installation page: <https://pytorch.org/get-started/locally/>.

## Features

- H2O LLM Studio container based on `h2oairelease/h2oai-llmstudio-app:latest`
- PyTorch rebuilt to use CUDA 12.8 wheels
- RTX 5090 / Blackwell `sm_120` support path
- Docker Compose service with GPU access enabled
- H2O LLM Studio exposed on `0.0.0.0:10101`
- Persistent local storage for:
  - datasets
  - app database
  - user settings
  - experiment output
  - checkpoints
  - downloadable artifacts
  - Hugging Face cache
  - Triton kernel cache
  - Python keyring config
- Larger shared memory allocation for PyTorch and DeepSpeed workloads
- Healthcheck for the H2O Wave web endpoint
- Keyring backend installed so the UI can save secrets locally when configured

## Repository Files

```text
.
├── Dockerfile.llmstudio-cu128
├── docker-compose.yml
├── config/
│   └── python_keyring/
│       └── keyringrc.cfg
├── .gitignore
└── README.md
```

## Requirements

This setup is intended for Linux or WSL2 with Docker and NVIDIA GPU container support.

Recommended host requirements:

- NVIDIA RTX 50-series GPU, such as RTX 5090 or RTX 5090 Laptop GPU
- Recent NVIDIA driver with CUDA 12.8+ runtime compatibility
- Docker Engine
- Docker Compose v2+
- NVIDIA Container Toolkit
- Sufficient disk space for models, datasets, checkpoints, and Hugging Face cache

Check the host GPU:

```bash
nvidia-smi
```

Check Docker:

```bash
docker --version
docker compose version
```

Check that Docker can see the GPU:

```bash
docker run --rm --gpus all nvidia/cuda:12.8.0-base-ubuntu22.04 nvidia-smi
```

## Quick Start

Clone or copy this repository, then run:

```bash
docker compose up --build
```

For background mode:

```bash
docker compose up --build -d
```

Open H2O LLM Studio:

```text
http://localhost:10101
```

From another machine on the same network:

```text
http://<host-ip-address>:10101
```

## Dockerfile

The Dockerfile starts from the official H2O LLM Studio application image:

```dockerfile
FROM h2oairelease/h2oai-llmstudio-app:latest
```

It then installs pip tooling and replaces PyTorch, torchvision, and torchaudio with CUDA 12.8 wheels:

```dockerfile
RUN /workspace/.venv/bin/python -m pip install --force-reinstall --no-cache-dir \
    torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/cu128
```

It also installs `keyrings.alt` and configures a file-based keyring backend:

```dockerfile
RUN /workspace/.venv/bin/python -m pip install --no-cache-dir keyrings.alt
```

That avoids the common startup warning:

```text
No recommended backend was available.
```

## Docker Compose

The Compose file defines two services:

- `init-permissions`: prepares the host bind-mounted runtime folders and makes them writable by the container user
- `llmstudio`: runs H2O LLM Studio with GPU access

```yaml
services:
  init-permissions:
    user: "0:0"
    command:
      - |
        mkdir -p /mount/data/dbs /mount/data/user /mount/output/download
        chmod -R a+rwX /mount/data /mount/output /mount/huggingface /mount/.triton

  llmstudio:
    image: h2o-llmstudio-cu128:latest
    build:
      context: .
      dockerfile: Dockerfile.llmstudio-cu128
    ports:
      - "0.0.0.0:10101:10101"
    gpus: all
    ipc: host
    shm_size: "16gb"
    depends_on:
      init-permissions:
        condition: service_completed_successfully
```

The service bind-mounts the repository into `/mount`:

```yaml
volumes:
  - type: bind
    source: .
    target: /mount
```

This means H2O LLM Studio state is saved on the host instead of disappearing when the container is removed.

## Persistent Storage Layout

The app writes persistent state under the local repository directory:

```text
data/               H2O LLM Studio datasets, app DB, user settings
output/             experiments, logs, checkpoints, downloads
huggingface/        Hugging Face model and tokenizer cache
.triton/            Triton compiled kernel cache
config/             Python keyring configuration
```

The `.gitignore` intentionally excludes runtime state:

```text
data/
output/
huggingface/
.triton/
config/python_keyring/*
!config/python_keyring/keyringrc.cfg
```

This keeps datasets, model caches, experiment outputs, database files, and tokens out of source control.

## First-Run Directory Setup

If you are starting from an empty clone, Docker Compose will create and fix the runtime folders through the `init-permissions` service.

You can also create them manually:

```bash
mkdir -p data/dbs data/user output/download output/user huggingface .triton/cache config/python_keyring
```

Create the keyring config:

```bash
cat > config/python_keyring/keyringrc.cfg <<'EOF'
[backend]
default-keyring=keyrings.alt.file.PlaintextKeyring
EOF
```

If the container cannot save settings, import datasets, or create experiments, loosen permissions on the runtime folders:

```bash
chmod -R a+rwX data output huggingface .triton config/python_keyring
```

Common symptoms include:

```text
PermissionError: [Errno 13] Permission denied: '/mount/data/dbs/anon.yaml'
PermissionError: [Errno 13] Permission denied: '/mount/data/user/tmp'
PermissionError: [Errno 13] Permission denied: '/mount/data/user/<uploaded-file>'
PermissionError: [Errno 13] Permission denied: '/mount/data/user/<dataset>/__meta_info__*.csv'
```

## Build and Run

Build the image:

```bash
docker compose build
```

Start the service:

```bash
docker compose up -d
```

Follow logs:

```bash
docker compose logs -f
```

Stop the service:

```bash
docker compose down
```

Rebuild after Dockerfile changes:

```bash
docker compose up --build -d
```

## Verify CUDA Support

After the container starts, check the running container:

```bash
docker compose exec llmstudio /workspace/.venv/bin/python - <<'PY'
import torch

print("torch:", torch.__version__)
print("torch cuda:", torch.version.cuda)
print("cuda available:", torch.cuda.is_available())
print("device:", torch.cuda.get_device_name(0))
print("capability:", torch.cuda.get_device_capability(0))
print("arch list:", torch.cuda.get_arch_list())

x = torch.randn(64, 64, device="cuda")
y = x @ x
torch.cuda.synchronize()
print("matmul ok:", float(y[0, 0]))
PY
```

Expected result:

- `torch.cuda.is_available()` is `True`
- device name shows an RTX 50-series GPU
- compute capability is `(12, 0)` for RTX 5090-class Blackwell GPUs
- `torch.cuda.get_arch_list()` includes an architecture compatible with `sm_120`
- the CUDA matrix multiply completes without `no kernel image is available for execution on the device`

## Networking

The Compose file exposes:

```yaml
ports:
  - "0.0.0.0:10101:10101"
```

This makes H2O LLM Studio reachable on all host network interfaces.

Use this only on trusted networks. If you only want local access, change it to:

```yaml
ports:
  - "127.0.0.1:10101:10101"
```

If you want LAN-only access, bind to a specific host IP:

```yaml
ports:
  - "192.168.1.50:10101:10101"
```

## Hugging Face Tokens and Secrets

The Compose file persists Python keyring files under:

```text
config/python_keyring/
```

This helps H2O LLM Studio remember saved secrets across container restarts.

Important security note: this setup uses `keyrings.alt.file.PlaintextKeyring`. That is convenient for local single-user experimentation, but it is not appropriate for shared machines or production environments.

Do not commit token files. The `.gitignore` keeps generated keyring files out of Git while allowing `keyringrc.cfg` to remain as a template.

For a public or shared setup, prefer one of these approaches:

- pass tokens at runtime through environment variables
- use a secrets manager
- use a non-plaintext keyring backend
- keep the service bound to `127.0.0.1`

## Troubleshooting

### PyTorch warns that RTX 5090 is not compatible

Symptom:

```text
CUDA capability sm_120 is not compatible with the current PyTorch installation.
```

Cause: the PyTorch wheel inside the container was built without support for the RTX 50-series architecture.

Fix: rebuild this image so PyTorch is installed from the CUDA 12.8 wheel index.

```bash
docker compose up --build -d
```

### CUDA matmul fails with no kernel image

Symptom:

```text
RuntimeError: CUDA error: no kernel image is available for execution on the device
```

Cause: PyTorch can see the GPU, but does not have compatible compiled CUDA kernels.

Fix: use the CUDA 12.8 PyTorch build in this repository.

### UI crashes when saving settings, importing datasets, or creating experiments

Symptom:

```text
PermissionError: [Errno 13] Permission denied: '/mount/data/dbs/anon.yaml'
PermissionError: [Errno 13] Permission denied: '/mount/data/user/tmp'
PermissionError: [Errno 13] Permission denied: '/mount/data/user/5G_SecOps_Data_100K.parquet'
PermissionError: [Errno 13] Permission denied: '/mount/data/user/oasst/__meta_info__train_full.pq.csv'
```

Cause: the container user cannot write to one or more host bind-mounted runtime directories.

Normally, the `init-permissions` service fixes this before `llmstudio` starts. If you copied files into `data/` after startup or restored files from another machine, rerun:

```bash
docker compose up init-permissions
docker compose restart llmstudio
```

Manual host-side fix:

```bash
mkdir -p data/dbs data/user output/download output/user huggingface .triton/cache config/python_keyring
chmod -R a+rwX data output huggingface .triton config/python_keyring
```

### Docker cannot see the GPU

Symptom:

```text
docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]]
```

Cause: NVIDIA Container Toolkit is not installed or configured.

Fix: install and configure NVIDIA Container Toolkit for your Linux distribution, then restart Docker.

### Port 10101 is already in use

Check what is running:

```bash
docker ps
```

Stop the old container:

```bash
docker stop <container-id>
```

Or change the host port in `docker-compose.yml`:

```yaml
ports:
  - "0.0.0.0:10102:10101"
```

Then open:

```text
http://localhost:10102
```

## Public Repo Hygiene

Before publishing this repository, do not commit local runtime data.

Safe to commit:

```text
Dockerfile.llmstudio-cu128
docker-compose.yml
README.md
.gitignore
config/python_keyring/keyringrc.cfg
```

Do not commit:

```text
data/
data/dbs/anon.env
output/
huggingface/
.triton/
config/python_keyring/* except keyringrc.cfg
```

These folders can contain datasets, experiment outputs, model checkpoints, Hugging Face cache files, local databases, and tokens. In particular, H2O LLM Studio may create `data/dbs/anon.env` after saving Hugging Face or Kaggle secrets through the UI.

## What Changed Compared to the Out-of-the-Box Image

This repository keeps H2O LLM Studio itself based on the official H2O image, but changes the runtime environment:

| Area | Out-of-the-box image | This setup |
| --- | --- | --- |
| Base app | Official H2O LLM Studio app image | Same |
| PyTorch CUDA wheel | May be CUDA 12.6 / architecture-limited for RTX 5090 | CUDA 12.8 PyTorch wheel |
| RTX 5090 support path | Can warn about unsupported `sm_120` | Targets RTX 50-series / Blackwell support |
| Launch method | Manual `docker run` | Reproducible Docker Compose |
| Storage | Depends on manual mount choices | Persistent local bind mount |
| Hugging Face cache | May be ephemeral | Persisted under local `huggingface/` |
| Outputs/checkpoints | May be ephemeral | Persisted under local `output/` |
| Keyring backend | May warn or fail depending on backend | File backend configured for local use |

## LinkedIn Summary

I ran into a practical issue while fine-tuning with H2O LLM Studio on an RTX 5090 Laptop GPU: the app started, but PyTorch inside the container did not support the GPU's `sm_120` CUDA architecture. The result was a CUDA compatibility warning and failed GPU kernels during real workloads.

I created a reproducible Docker Compose setup that rebuilds the official H2O LLM Studio image with PyTorch CUDA 12.8 wheels, enables NVIDIA GPU access, exposes the UI on port 10101, and persists datasets, model cache, settings, checkpoints, and outputs to the local filesystem.

This repo is meant to help other people using RTX 50-series GPUs avoid the same debugging path and get to actual experimentation faster.

## Disclaimer

This is an independent helper setup and is not an official H2O.ai release. H2O LLM Studio belongs to H2O.ai. PyTorch belongs to the PyTorch project. NVIDIA CUDA and RTX are NVIDIA technologies.

Always check the official H2O LLM Studio, PyTorch, Docker, and NVIDIA documentation for production use.
