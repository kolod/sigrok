FROM mcr.microsoft.com/devcontainers/cpp:1-debian-11

# Install sigrok dependencies
RUN apt-get update && apt-get install -y \
    autoconf \
    automake \
    libtool \
    pkg-config \
    libglib2.0-dev \
    libzip-dev \
    libserialport-dev \
    libusb-1.0-0-dev \
    python3 \
    python3-pip \
    python3-setuptools \
    qtbase5-dev \
    qttools5-dev-tools \
    libboost-all-dev \
    libqt5svg5-dev

# Clean up APT when done
RUN apt-get clean
