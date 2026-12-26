# The MIT License (MIT)
# Copyright (c) 2025 Mateusz Pusz

# Basic Ubuntu Docker image

# Ubuntu 26.10 (stonking), not the 26.04 LTS: these images always carry the newest RELEASED
# compilers, never a trunk snapshot. 26.04's g++-16 is a GCC 16 trunk snapshot
# (16.0.1 20260322, "experimental"); 26.10 packages the release, 16.2.0.
ARG UBUNTU_BASE=stonking

FROM ubuntu:${UBUNTU_BASE}

ENV DOCKER_USER_NAME=ubuntu
ENV HOME=/home/${DOCKER_USER_NAME}
ENV WORKSPACES=/workspaces

ARG DEBIAN_FRONTEND=noninteractive
COPY install-packages /usr/bin
RUN install-packages \
    # Archive utilities for handling compressed files
    zip \
    unzip \
    # Enhanced bash shell with completion
    bash-completion \
    # Essential compilation tools (gcc, make, etc.)
    build-essential \
    # Version control
    git \
    git-lfs \
    # System administration
    sudo \
    # Network tools for downloading
    wget \
    curl \
    # Verification of HTTPS servers and signed apt repositories
    ca-certificates \
    gnupg \
    # Python virtual environment support
    python3-venv


# passwordless sudo for users in the 'sudo' group
RUN echo '%sudo ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/nopasswd \
    && chmod 0440 /etc/sudoers.d/nopasswd \
    && visudo -cf /etc/sudoers.d/nopasswd

USER ${DOCKER_USER_NAME}

# configure git-lfs
RUN git lfs install --system

# Create workspaces directory and set permissions
RUN sudo mkdir -p ${WORKSPACES} && sudo chown -R ${DOCKER_USER_NAME}:${DOCKER_USER_NAME} ${WORKSPACES}

# custom Bash prompt; the base image's ~/.bashrc is empty, so nothing else loads __git_ps1
RUN { echo && echo ". /usr/lib/git-core/git-sh-prompt" && echo "PS1='\[\033[01;32m\]\u\[\033[00m\] \[\033[01;34m\]\w\[\033[00m\]\$(__git_ps1 \" (%s)\") $ '" ; } >> ~/.bashrc

WORKDIR ${WORKSPACES}
