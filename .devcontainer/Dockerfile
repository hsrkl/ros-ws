FROM osrf/ros:jazzy-desktop-full

# Gazebo Harmonic is the version paired with Jazzy — installed via ros-gz bridge
RUN apt-get update && apt-get install -y \
    ros-jazzy-ros-gz \
    ros-jazzy-ros-gz-sim \
    ros-jazzy-ros-gz-bridge \
    ros-jazzy-xacro \
    python3-colcon-common-extensions \
    python3-pip \
    git curl sudo \
    && rm -rf /var/lib/apt/lists/*

# Non-root user matching your host UID so X11/file permissions don't break
ARG USERNAME=dev
ARG USER_UID=1000
ARG USER_GID=1000

RUN groups

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd -s /bin/bash --uid $USER_UID --gid $USER_GID -m $USERNAME \
    && echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers || true

USER $USERNAME
WORKDIR /home/$USERNAME/ws

RUN echo "source /opt/ros/jazzy/setup.bash" >> /home/$USERNAME/.bashrc \
    && echo "source /usr/share/gazebo/setup.bash" >> /home/$USERNAME/.bashrc 2>/dev/null || true
