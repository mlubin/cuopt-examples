# syntax=docker/dockerfile:1
# SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
# SPDX-License-Identifier: Apache-2.0

# Grid Science on GPUs: tutorial image for NVIDIA Brev (or any machine with an NVIDIA GPU).
# Uses a multi-stage build on the nvidia/cuda base image so build-only files
# (uv download cache, uv binary, git, curl, Julia and SuiteSparse sources) stay in the build stages.
#
# Julia is built from source with USE_GPL_LIBS=0, and only the permissive SuiteSparse parts
# (BSD-3-Clause) are built. The runtime image contains no GPL-only library.
#
# Build: docker build -t grid-science-tutorial .
# Run:   docker run --rm --gpus all -p 127.0.0.1:8888:8888 grid-science-tutorial
# Open the URL with the token JupyterLab prints, then start with notebooks/00_setup.ipynb.
#
# The host needs an NVIDIA driver for CUDA 13 (driver 580 or newer).

ARG CUDA_VER=13.4.2
ARG LINUX_VER=24.04
ARG JULIA_VER=1.11.9
ARG JULIA_SHA256=3c73d9612ee5bbd9d73b9eee26937c970bea37f51dc24aa23fd4b232539eb7d8
ARG SUITESPARSE_VER=7.7.0
ARG SUITESPARSE_SHA512=aa62dae81ae423ce7162ae83b46e5cf606d95482e6c6bb7ae6d61e15987761119d9418ef3a96648e6ba2327871a2847eef8ace197aa375279d71c80329d6f451

# Permissive SuiteSparse parts only: suitesparse_config, AMD, CAMD, COLAMD, CCOLAMD (all BSD-3-Clause).
FROM nvidia/cuda:${CUDA_VER}-base-ubuntu${LINUX_VER} AS suitesparse-build
ARG SUITESPARSE_VER
ARG SUITESPARSE_SHA512
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && apt-get install -y --no-install-recommends build-essential cmake curl ca-certificates libopenblas-dev \
 && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL -o /tmp/suitesparse.tar.gz \
      "https://github.com/DrTimothyAldenDavis/SuiteSparse/archive/v${SUITESPARSE_VER}.tar.gz" \
 && echo "${SUITESPARSE_SHA512}  /tmp/suitesparse.tar.gz" | sha512sum -c - \
 && mkdir -p /usr/src/suitesparse \
 && tar -xzf /tmp/suitesparse.tar.gz -C /usr/src/suitesparse --strip-components=1 \
 && rm /tmp/suitesparse.tar.gz

WORKDIR /usr/src/suitesparse
RUN cmake -S . -B build \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/usr/local \
      -DSUITESPARSE_ENABLE_PROJECTS="suitesparse_config;amd;camd;colamd;ccolamd" \
      -DSUITESPARSE_DEMOS=OFF \
      -DSUITESPARSE_USE_CUDA=OFF \
      -DSUITESPARSE_USE_FORTRAN=OFF \
      -DSUITESPARSE_USE_OPENMP=OFF \
 && cmake --build build -j"$(nproc)" \
 && cmake --install build \
 && ldconfig \
 && ls /usr/local/lib | grep -E "suitesparseconfig|amd|camd|colamd" \
 && if ls /usr/local/lib | grep -E "umfpack|cholmod|spqr|klu|ldl|btf|rbio"; then echo "unexpected GPL/LGPL library built" && exit 1; fi

# Julia 1.11.9 built from the official source tarball without GPL libraries.
FROM nvidia/cuda:${CUDA_VER}-base-ubuntu${LINUX_VER} AS julia-build
ARG JULIA_VER
ARG JULIA_SHA256
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential gfortran cmake curl ca-certificates git m4 patch python3 \
 && rm -rf /var/lib/apt/lists/*

COPY --from=suitesparse-build /usr/local/lib/ /usr/local/lib/
COPY --from=suitesparse-build /usr/local/include/ /usr/local/include/
RUN ldconfig

RUN curl -fsSL -o /tmp/julia.tar.gz \
      "https://github.com/JuliaLang/julia/releases/download/v${JULIA_VER}/julia-${JULIA_VER}.tar.gz" \
 && echo "${JULIA_SHA256}  /tmp/julia.tar.gz" | sha256sum -c - \
 && mkdir -p /usr/src/julia \
 && tar -xzf /tmp/julia.tar.gz -C /usr/src/julia --strip-components=1 \
 && rm /tmp/julia.tar.gz

WORKDIR /usr/src/julia
# libgit2 is GPL-2.0 (with linking exception) and must not share the process with NVIDIA
# libraries. The stdlib LibGit2_jll stub dlopens it in __init__, which runs whenever Pkg is
# loaded; LibGit2 itself names the library in every ccall, so dropping the eager dlopen
# defers loading to the first git operation.
RUN sed -i -e '/global libgit2_handle = dlopen(libgit2)/d' \
           -e '/global libgit2_path = dlpath(libgit2_handle)/d' \
           -e '/LIBPATH\[\] = dirname(libgit2_path)/d' \
           -e '/push!(LIBPATH_list, LIBPATH\[\])/d' \
      stdlib/LibGit2_jll/src/LibGit2_jll.jl \
 && ! grep -q "dlopen" stdlib/LibGit2_jll/src/LibGit2_jll.jl
# Portable CPU targets (same list as the Julia packages stage below). The default "native" target
# makes the stdlib precompile fail on the build host's CPU features.
ENV JULIA_CPU_TARGET="generic;sandybridge,-xsaveopt,clone_all;haswell,-rdrnd,base(1);x86-64-v4,-rdrnd,base(1)"
# Install straight into the path juliapkg checks first (prefix/bin/julia), so the
# setup step does not download the official Julia binary.
RUN make -j"$(nproc)" USE_GPL_LIBS=0 prefix=/opt/venv/julia-runtime install \
 && /opt/venv/julia-runtime/bin/julia --version \
 && /opt/venv/julia-runtime/bin/julia --startup-file=no -e 'using SparseArrays; println("SparseArrays OK")'

FROM nvidia/cuda:${CUDA_VER}-base-ubuntu${LINUX_VER} AS builder

ENV DEBIAN_FRONTEND=noninteractive \
    UV_LINK_MODE=copy \
    UV_COMPILE_BYTECODE=0 \
    UV_PROJECT_ENVIRONMENT=/opt/venv \
    UV_PYTHON_INSTALL_DIR=/opt/python \
    UV_PYTHON_PREFERENCE=only-managed

RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*

COPY --from=ghcr.io/astral-sh/uv:0.14.0 /uv /usr/local/bin/

WORKDIR /workspace

# 1. Python packages, exactly as locked in uv.lock (nvmath-python 0.9 and cuOpt 26.10 share cuDSS 0.7).
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-install-project --python 3.13.18

# SuiteSparse and the GPL-free Julia runtime, built in the stages above. This must follow uv sync,
# which refuses to create the venv in a directory that already has other files.
COPY --from=julia-build /opt/venv/julia-runtime /opt/venv/julia-runtime
COPY --from=suitesparse-build /usr/local/lib/ /usr/local/lib/
RUN ldconfig

# 2. Julia packages, exactly as pinned in julia/Manifest.toml (ExaModels, MadNLP, CUDA.jl, CUDSS.jl 1.0.0).
#    This also writes julia/LocalPreferences.toml, which the runtime stage copies.
#    The default "native" target ties the precompiled caches to the build machine's CPU, so the
#    image would recompile on other hosts; this is the multi-target list of Julia's release builds.
ENV JULIA_CPU_TARGET="generic;sandybridge,-xsaveopt,clone_all;haswell,-rdrnd,base(1);x86-64-v4,-rdrnd,base(1)"
COPY julia/ julia/
COPY docker/prepare_julia.py docker/
RUN /opt/venv/bin/python docker/prepare_julia.py --docker

# Packages are installed above, so the runtime image needs neither libgit2 nor the GPL-3
# iconv executable from the Libiconv_jll artifact (only libiconv itself, LGPL, is used).
RUN rm -f /opt/venv/julia-runtime/lib/julia/libgit2.so* \
 && rm -f /opt/venv/julia-depot/artifacts/*/bin/iconv \
 && find /opt/venv -name "libgit2*" \
 && ! find /opt/venv -name "libgit2*.so*" | grep -q .
# Precompile every project package now, as root, so the runtime (which may run as a non-root
# user with a read-only depot) finds valid caches and never has to write to the depot.
RUN cd /workspace \
 && JULIA_DEPOT_PATH=/opt/venv/julia-depot JULIA_CONDAPKG_BACKEND=Null \
    JULIA_PYTHONCALL_EXE=/opt/venv/bin/python \
    /opt/venv/julia-runtime/bin/julia --project=/workspace/julia --startup-file=no \
      -e 'import Pkg; Pkg.precompile()'

FROM nvidia/cuda:${CUDA_VER}-base-ubuntu${LINUX_VER}

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    NVIDIA_VISIBLE_DEVICES=all \
    NVIDIA_DRIVER_CAPABILITIES=compute,utility

# libgomp1: cuDSS's threading layer dlopens libgomp.so.1 (NVIDIA/cuopt#1670).
# The upgrade picks up OS security fixes (the Python packages load the system libssl).
# apt itself is not needed at runtime, so it is removed once the packages are installed.
RUN apt-get update \
 && apt-get upgrade -y \
 && apt-get install -y --no-install-recommends ca-certificates libgomp1 \
 && rm -rf /var/lib/apt/lists/* \
 && dpkg --purge apt libapt-pkg6.0t64

WORKDIR /workspace

# The venv's python links to the uv-managed interpreter, and the Julia kernel spec uses
# absolute paths, so both must keep the same locations as in the builder stage.
COPY --from=builder /opt/python /opt/python
COPY --from=builder /opt/venv /opt/venv
COPY --from=builder /usr/local/lib/ /usr/local/lib/
RUN ldconfig
COPY --from=builder /workspace/julia julia/

COPY utils/ utils/
COPY data/ data/
COPY notebooks/ notebooks/
COPY README.md ./
COPY THIRD-PARTY.txt ./

ENV PATH=/opt/venv/bin:$PATH \
    JUPYTER_PORT=8888

EXPOSE 8888
CMD ["sh", "-c", "exec jupyter lab --ip=0.0.0.0 --port=\"${JUPYTER_PORT}\" --no-browser --allow-root --ServerApp.root_dir=/workspace"]
