# Why an alternative Dockerfile?

WARNING: UNTESTED

Well... while the IBM Dockerfile works well for building, it doesn't work well for developing.
For instance, whenever we create a file inside the Docker container, in the host machine this is reflected as a file owned by root. (At least under our settings).
Therefore, we are adding another USER here...

and maybe run using this command:

```bash
docker build --build-arg USER_ID=`id -u $USER` --build-arg GROUP_ID=`id -g $USER` -t erick -f Dockerfile .
```

```Dockerfile
# Copyright (c) 2017, 2018 IBM Corp. and others
#
# This program and the accompanying materials are made available under
# the terms of the Eclipse Public License 2.0 which accompanies this
# distribution and is available at https://www.eclipse.org/legal/epl-2.0/
# or the Apache License, Version 2.0 which accompanies this distribution and
# is available at https://www.apache.org/licenses/LICENSE-2.0.
#
# This Source Code may also be made available under the following
# Secondary Licenses when the conditions for such availability set
# forth in the Eclipse Public License, v. 2.0 are satisfied: GNU
# General Public License, version 2 with the GNU Classpath
# Exception [1] and GNU General Public License, version 2 with the
# OpenJDK Assembly Exception [2].
#
# [1] https://www.gnu.org/software/classpath/license.html
# [2] http://openjdk.java.net/legal/assembly-exception.html
#
# SPDX-License-Identifier: EPL-2.0 OR Apache-2.0 OR GPL-2.0 WITH Classpath-exception-2.0 OR LicenseRef-GPL-2.0 WITH Assembly-exception

# To use this docker file:
#   docker build -t=openj9 .
#   docker run -it openj9

FROM ubuntu:16.04

# This section:
# - Gets the prerequisites for the add-apt-repository
# - Adds the apt-get repository containing openjdk7
# - Installs the required OS tools.
RUN apt-get update \
  && apt-get install -qq -y --no-install-recommends \
    software-properties-common \
    python-software-properties \
  && add-apt-repository ppa:openjdk-r/ppa \
  && apt-get update \
  && apt-get install -qq -y --no-install-recommends \
    autoconf \
    ca-certificates \
    ccache \
    cmake \
    cpio \
    file \
    g++-4.8 \
    gcc-4.8 \
    git \
    git-core \
    libasound2-dev \
    libcups2-dev \
    libdwarf-dev \
    libelf-dev \
    libfontconfig \
    libfontconfig1-dev \
    libfreetype6-dev \
    libnuma-dev \
    libx11-dev \
    libxext-dev \
    libxrender-dev \
    libxt-dev \
    libxtst-dev \
    make \
    nasm \
    openjdk-7-jdk \
    pkg-config \
    realpath \
    ssh \
    unzip \
    wget \
    zip \
  && rm -rf /var/lib/apt/lists/*

# Install optional tools
RUN apt-get update \
  && apt-get install -qq -y --no-install-recommends \
    vim \
  && rm -rf /var/lib/apt/lists/*

# Create links for c++,g++,cc,gcc
RUN ln -s g++ /usr/bin/c++ \
  && ln -s g++-4.8 /usr/bin/g++ \
  && ln -s gcc /usr/bin/cc \
  && ln -s gcc-4.8 /usr/bin/gcc

ARG USER_ID
ARG GROUP_ID

RUN if [ ${USER_ID:-0} -ne 0] && [ ${GROUP_ID:-0} -ne 0 ] ; then \
  groupadd -g ${GROUP_ID} developer && \
  useradd -l -u ${USER_ID} -g developer developer && \
  install -d -m 0755 -o developer -g developer /home/developer; \
  else \
  useradd -ms /bin/bash developer \
;fi

USER developer

# https://stackoverflow.com/questions/18136389/using-ssh-keys-inside-docker-container
# maybe this is useful, haven't tried it.
# RUN  echo "    IdentityFile ~/.ssh/id_rsa" >> /etc/ssh/ssh_config

# Download and setup freemarker.jar to /root/freemarker.jar
RUN cd /home/developer \
  && wget https://sourceforge.net/projects/freemarker/files/freemarker/2.3.8/freemarker-2.3.8.tar.gz/download -O freemarker.tgz \
  && tar -xzf freemarker.tgz freemarker-2.3.8/lib/freemarker.jar --strip=2 \
  && rm -f freemarker.tgz

WORKDIR /home/developer
```