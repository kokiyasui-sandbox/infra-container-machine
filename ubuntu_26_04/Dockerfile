FROM ubuntu:26.04

ENV container container

# Install required packages and utility tools in a single layer to minimize image size
RUN apt-get update && \
    apt-get install -y \
    # ------------------------------------------
    # Required for Container Machine & systemd
    # ------------------------------------------
    systemd \
    systemd-sysv \
    dbus \
    # ------------------------------------------
    # Utility tools for development & operation
    # ------------------------------------------
    openssh-server \
    sudo \
    curl \
    wget \
    vim-tiny \
    net-tools \
    iproute2 \
    iputils-ping \
    man \
    unminimize \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* && \
    yes | unminimize

# Initialize machine-id to prevent conflicts across multiple machine instances
RUN >/etc/machine-id && >/var/lib/dbus/machine-id

# Optimize systemd services for container environment
RUN systemctl set-default multi-user.target && \
    systemctl mask \
    dev-hugepages.mount \
    sys-fs-fuse-connections.mount \
    systemd-update-utmp.service \
    systemd-tmpfiles-setup.service \
    console-getty.service
# Disable SSH locale acceptance to prevent encoding warnings during remote access
RUN sed -i -e 's/^AcceptEnv LANG LC_\*$/#AcceptEnv LANG LC_*/' /etc/ssh/sshd_config

CMD ["/sbin/init"]
