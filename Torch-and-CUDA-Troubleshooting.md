# Torch and CUDA troubleshooting

We want our installs, both in development and production, to be replicable.
Torch and CUDA, however, chooses to make this very difficult.

---

## TLDR

**WE DESCRIBE OUR SOLUTION TO HAVE TORCH WITH CUDA RUNNING PROPERLY, AS LONG AS
THE HOST MACHINE RUNS A CUDA VERSION COMPATIBLE WITH v.12.6**.

Our solution is to force `torch` to be installed with CUDA runtime libraries
v12.6: `https://download.pytorch.org/whl/cu126`

The solution has been tested with CUDA versions up to 13, and won't work with
CUDA versions 11.x.

---

## Our build setups

The `MODE` env variable allows to define 3 types of builds:

- `local`: local dockerized API
- `prod`: production dockerized API
- `dev`: non-dockerized, development API runs on host.

For the following, let's keep in mind we need to accomodate 2 builds:
- in-docker
- outside of docker (on host)

The dockerized API runs without a Docker-compose and is defined by
[`docker/Dockerfile`](https://github.com/Aikon-platform/aikon-api/blob/main/docker/Dockerfile).

---

## The problem

For `pytorch` to use the GPU, it must also access CUDA. Things get complicated
here:
- a specific `torch` version installs **local CUDA runtime libraries** (at the `.venv` level)
- but `torch` also needs to access **the NVIDIA GPU drivers, installed on host**
    alongside host-level CUDA.

So, there is a mixed situation: **CUDA is local but has a dependency on the
host**. What happens is that:
- the host NVIDIA drivers support a host of CUDA versions
- the torch version you install must be supported by the NVIDIA drivers.

In turn, when installing on different machines, `torch` installation often
causes errors.

---

## Useful commands

To know more about CUDA and the NVIDIA drivers installed on the host.

- get the CUDA **version currently used** on the host:
```bash
nvcc --version
```

- see the **maximum available CUDA version** on the host (on the top-right):
```bash
nvidia-smi
```

If you see anything indicating "CUDA version mismatches", you can look [here](github.com/paulhectork/halp/blob/main/cuda.md)
for solutions.

---

## Our solution

Our solution is to force `torch` to be installed with CUDA runtime libraries
v12.6: `https://download.pytorch.org/whl/cu126`.

### `MODE=dev`: situation with host installs

Your host-level CUDA version should be compatible with the one described in the
`pyproject.toml`. Problems arise rarely.

### `MODE=local || MODE=prod`: situation with docker installs

Things get trickier here in our Dockerfile, we **build AIKON-API with a Ubuntu+CUDA image**:

```dockerfile
FROM nvidia/cuda:12.6.3-cudnn-devel-ubuntu22.04
```

- **the upside**: a host-independent CUDA is aldready bundled with our Ubuntu
    docker image, simplifying Docker builds and augmenting portability
- **the downside**: without specifying which CUDA version to install alongside
    torch, **there will be version mismatches**. This means that either
    `pytorch` install will fail, or that CUDA will be unavailable and `pytorch`
    won't be able to do GPU processing.

### `pyproject.toml`: python dependencies that actually solve the problem

In our `pyproject.toml`, we specify an `index`. It indicates where to download `torch`
from, and **specifies which CUDA runtime version to install**.

```py
dependencies = [
    "torch>=2.2",
    "torchaudio>=2.10.0",
    "torchvision>=0.25.0",
]
[tool.uv.sources]
torch = { index = "pytorch-cu126" }
torchaudio = { index = "pytorch-cu126" }
torchvision = { index = "pytorch-cu126" }

[[tool.uv.index]]
name = "pytorch-cu126"
url = "https://download.pytorch.org/whl/cu126"
explicit = true
```

`https://download.pytorch.org/whl/cu126` indicates that `torch` should
be downloaded with CUDA 12.6. This:
- limits which `torch` versions can be installed
- ensures that the `torch` and its CUDA will be compatible with the Docker image
    (which bundles CUDA 12.6).

**This will work as long as the host runs a CUDA version compatible with
12.6**.

---

## Testing your install

In `aikon-api/scripts`, a script is available to test if `torch` with CUDA was
properly installed on both dockerized builds and local builds.

```bash
# test in docker
$ bash api/scripts/test_torch.sh --docker
  * torch version: 2.14.1+cu126
  * cuda available: True

# test on local
$ bash api/scripts/test_torch.sh
  * torch version: 2.14.1+cu126
  * cuda available: True
```

---

## Evolutions: when `torch` problems come back

**This has been tested and works with CUDA==13.0 running on the host**. When new
CUDA versions that are incompatible with CUDA 12.6, **here are the steps to fix
the problem**:

1. **host-level**: run `nvidia-smi` and `nvcc --version` to get CUDA version
   info on the host machine
2. **`pyproject.toml` level**: define a new `index` for `torch`, and
   maybe upgrade the `torch*` packages: not all torch versions are built with
   all CUDA versions
    ```py
    # change cuXXX to the good CUDA version, depending on
    # - https://pytorch.org/get-started/locally/
    # - https://pytorch.org/get-started/previous-versions/
    [[tool.uv.index]]
    name = "pytorch-cu126"
    url = "https://download.pytorch.org/whl/cu126"
    explicit = true
    ```
3. **`Dockerfile` level**: update the Ubuntu+CUDA image to match the CUDA
   version in `pyproject.toml`:
   ```dockerfile
   FROM nvidia/cuda:12.6.3-cudnn-devel-ubuntu22.04
   ``` 

---

# GOOD LUCK AND HAVE FUN :-)
