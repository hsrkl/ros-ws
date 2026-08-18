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
# Reuse the base image's uid/gid 1000 user (ubuntu) and rename it to dev so the
# devcontainer's remoteUser + host UID/GID matching work out of the box.
ARG USERNAME=dev
ARG USER_UID=1000
ARG USER_GID=1000

RUN usermod -l $USERNAME ubuntu 2>/dev/null \
    && groupmod -n $USERNAME ubuntu 2>/dev/null \
    || true \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME \
    && usermod -aG sudo $USERNAME \
    && usermod -d /home/$USERNAME -m $USERNAME \
    && chown -R $USERNAME:$USERNAME /home/$USERNAME

USER $USERNAME
WORKDIR /home/$USERNAME/ws

RUN echo "source /opt/ros/jazzy/setup.bash" >> /home/$USERNAME/.bashrc \
    && echo "source /usr/share/gazebo/setup.bash" >> /home/$USERNAME/.bashrc 2>/dev/null || true
