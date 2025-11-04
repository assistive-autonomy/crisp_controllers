# --- Build args ---
# heavy vibe coding here
ARG ROS_DISTRO=humble
ARG DRAKE_VERSION=1.30.0

# --- Base image ---
FROM ghcr.io/peterdavidfagan/panda_control:humble

LABEL maintainer="Aditya Kamireddypalli <kamireddypalliaditya@gmail.com>"
ENV DEBIAN_FRONTEND=noninteractive

# --- Refresh APT keys & repos for ROS + Drake (robust to stale entries) ---
RUN set -eux; \
    # 1) Temporarily comment out any ROS repo lines so first update works even if key is expired
    for f in /etc/apt/sources.list /etc/apt/sources.list.d/*.list; do \
      if [ -f "$f" ]; then sed -i 's|^\s*deb .*packages\.ros\.org.*|# &|g' "$f" || true; fi; \
    done; \
    \
    # 2) Update and install base tools
    apt-get update; \
    apt-get install -y --no-install-recommends ca-certificates curl gnupg lsb-release wget python3-pip; \
    \
    # 3) Remove any old ROS list files and add fresh key+repo with signed-by
    find /etc/apt/sources.list.d -maxdepth 1 -type f -name '*ros*.list' -exec rm -f {} + || true; \
    curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
      | gpg --dearmor -o /usr/share/keyrings/ros-archive-keyring.gpg; \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" \
      > /etc/apt/sources.list.d/ros2.list; \
    \
    # 4) Add Drake key+repo with signed-by
    curl -sSL https://drake-apt.csail.mit.edu/drake.asc \
      | gpg --dearmor -o /usr/share/keyrings/drake-archive-keyring.gpg; \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/drake-archive-keyring.gpg] https://drake-apt.csail.mit.edu/$(. /etc/os-release && echo $UBUNTU_CODENAME) $(. /etc/os-release && echo $UBUNTU_CODENAME) main" \
      > /etc/apt/sources.list.d/drake.list; \
    \
    # 5) Final update now that keys/sources are good
    apt-get update; \
    \
    # 6) Install Python tool and Drake (pin if desired), then clean
    pip3 install --no-cache-dir pre-commit; \
    # To pin Drake exactly: replace next line with "apt-get install -y --no-install-recommends drake-dev=${DRAKE_VERSION}"
    apt-get install -y --no-install-recommends drake-dev; \
    apt-get clean; rm -rf /var/lib/apt/lists/*

# --- ROS package you wanted ---
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends ros-${ROS_DISTRO}-realtime-tools ros-${ROS_DISTRO}-pinocchio; \
    apt-get clean; rm -rf /var/lib/apt/lists/*

# --- Workspace & shell conveniences ---
WORKDIR /root/panda_ws
RUN echo "source /sbin/ros_entrypoint.sh" >> /root/.bashrc
ENTRYPOINT ["/sbin/ros_entrypoint.sh"]
