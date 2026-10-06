# Docker usage

---

## Prerequisites

On your host machine:
0. Have Python >= 3.10 installed on your machine
1. install [Docker](https://docs.docker.com/engine/install/)
2. to use the GPU, install [CUDA](https://developer.nvidia.com/cuda-downloads).
   The CUDA version you install **must be compatible** with:
   - your GPU drivers
   - the CUDA image in the Dockerfile
   - the torch version installed in the API's `pyproject.toml`. See the [Torch
       and CUDA troubleshooting docs](https://github.com/Aikon-platform/aikon-api/wiki/Torch-and-CUDA-Troubleshooting) for more info
   - as of writing, any **CUDA version between 12.6 and 13.0 should be fine**
3. to use with a GPU, install the [Nvidia container toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). After installing, run the following commands to connect `nvidia-ctk` to Docker:
```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

---

## Building a Docker image

Once you have cloned the AIKON-api repo and are at the root of it:

```py
python install.py --mode [dev|local|prod]
```

Where:
- `dev` runs on the host (MacOS and Debian-based Linux only)
- `local` runs a localhost version of the app, in a full dockerized environment
- `prod` runs a production version of the app, with extra settings for HTTP and
    domain names.

About the **GPU-related environment variables**:
- `DEVICE_NB` is the GPU you want to connect to the app. It's the GPU number
    displayed by `nvidia-smi`. Use `all` to use all GPUs. Other frequent values
    are `1` or `2`.
- `CUDA_HOME` is the value of `CUDA_HOME` on your host machine.

---

## Running the app

Once build step has completed, you can just run the image with:

```bash
python run.py
```

And stop it with:

```bash
python run.py down
```

---

## Dockerfile

The Dockerfile can be found in [`docker/Dockerfile`](https://github.com/Aikon-platform/aikon-api/blob/main/docker/Dockerfile).

It is pretty straightforward, but **here are some things worth noting**.

### 1. Base image

We use an official CUDA image:

```dockerfile
FROM nvidia/cuda:12.6.2-cudnn-devel-ubuntu22.04 AS aikonapi
```

**NOTES**
- **we use the `cudnn-devel` image and not `cudnn-runtime`**: `devel` is necessary to
have the CUDA compilation tools, needed to compile CUDA operators in order to
use DINO-based architectures.
- **CUDA version is `12.6.2`**. This must be compatible with the torch version
installed and its index URL specified in `pyproject.toml`, as well as with
the CUDA on your host machine. For more info, see [the relevant docs](https://github.com/Aikon-platform/aikon-api/wiki/Torch-and-CUDA-Troubleshooting)

### 2. Dependencies caching 

Torch and CV librairies take forever to install. To optimize this, we use `RUN
--mount` so that the dependencies installation is cached on the host machine.

```dockerfile
# install python deps (putting this to the bottom of the file can speedup iterative builds)
RUN uv python install 3.11
RUN --mount=type=cache,target=${UV_CACHE_DIR},id=uv-cache \
    uv sync --locked --group=prod
```

### Notes

A further optimization would be a 3 step build:
1. install dependencies using a minimal python image and `uv`, plus caching
2. compile CUDA operators in the API, using a `cudnn-devel` image
3. copy both the app with compiled operators and the python deps installed by
   `uv`, on a lighter `cudnn-runtime` image

We tried a 2-step build with `1` and `3` (deps installed in a 1st step, then
copied to the final image), but setting permisions and resolving symlinks
between python deps is hell.

---

## Troubleshooting

See this documentation, fruit of our suffering when compiling torch in
a docker: [Torch and CUDA troubleshooting](https://github.com/Aikon-platform/aikon-api/wiki/Torch-and-CUDA-Troubleshooting)

