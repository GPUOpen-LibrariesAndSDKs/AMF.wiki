# Development Package Installation Linux

## Table of Contents

- [Install](#install)
  - [Package Manager](#install)
  - [Header-Only Tarball](#header-only-tarball)
  - [Full Repo](#full-repo)
- [Uninstall](#uninstall)

## Install

Starting with Linux driver version 25.30, the AMF development package is available to install. This is the recommended method for obtaining the headers, however, other methods are available.

### Package Manager
The recommended method is to install the AMF development package through the package manager for your supported Linux distro.
   
1. Download the package corresponding to your supported Linux distribution and AMF driver version from [repo.radeon.com/amf](https://repo.radeon.com/amf).

    ```bash
    wget https://repo.radeon.com/amf/<DRIVER VERSION>/<DISTRO>/pool/main/<CODE NAME>/amf-amdgpu-pro_<DRIVER VERSION>.<BUILD>-<PACKAGE REVISION>_<PACKAGE ARCHITECTURE>.<PACKAGE FORMAT>

    # for example, AMF v1.5.1 headers for use with the 25.30 AMD GPU driver on an Ubuntu25.10 system:
    wget https://repo.radeon.com/amf/25.30/ubuntu/pool/main/questing/amf-amdgpu-pro-dev_25.30.420-1_amd64.deb
    ```

2. Install the downloaded package.

    ```bash
    # for example, using apt
    sudo apt install ./amf-amdgpu-pro-dev_25.30-420-1_amd64.deb
    ```
  
3. Observe the installed headers.

    ```bash
    # for example, on an Ubuntu25.10 system:
    /usr/include/AMF/
    ├── components
    │   ├── Ambisonic2SRenderer.h
    │   ├── AMFXInput.h
    │   ├── ...
    │   └── ZCamLiveStream.h
    └── core
        ├── AudioBuffer.h
        ├── Buffer.h
        ├── ...
        └── VulkanAMF.h
    ```

### Header-Only Tarball

Each AMF release published on GPUOpen starting with AMF v1.4.33 has an attached tarball in the "Assets" section of the release. This tarball contains just the AMF development package.

1. Download the tarball.

    ```bash
    wget https://github.com/GPUOpen-LibrariesAndSDKs/AMF/releases/download/v<AMF VERSION>/AMF-headers-v<AMF VERSION>.tar.gz

    # for example, the AMF v1.5.0 headers
    wget https://github.com/GPUOpen-LibrariesAndSDKs/AMF/releases/download/v1.5.0/AMF-headers-v1.5.0.tar.gz
    ```

2. Extract the tarball.

    ```bash
    tar -xzf <tarball>

    # for example, the AMF v1.5.0 headers tarball
    tar -xzf AMF-headers-v1.5.0.tar.gz
    ```

3. Observe the installed headers.

    ```bash
    amf-headers-v1.5.0/
    └── AMF
        ├── components
        │   ├── Ambisonic2SRenderer.h
        │   ├── AMFXInput.h
        │   ├── ...
        │   └── ZCamLiveStream.h
        └── core
            ├── AudioBuffer.h
            ├── Buffer.h
            ├── ...
            └── VulkanAMF.h
    ```

### Full Repo

Alternatively, the full AMF repo containing the headers, samples, and documentation can be cloned or downloaded as a zip file.

1. Clone the AMF repo using Git.

   ```bash
   git clone git@github.com:GPUOpen-LibrariesAndSDKs/AMF.git
   ```

2. Or download the AMF repo as a zip.

   ```bash
   wget https://github.com/GPUOpen-LibrariesAndSDKs/AMF/archive/refs/heads/master.zip
   ```



## Uninstall

1. If the AMF development package was installed via package manager, it can be uninstalled in a similar way using the package manager.

    ```bash
    # for example, using apt
    sudo apt remove amf-amdgpu-pro-dev
    ```