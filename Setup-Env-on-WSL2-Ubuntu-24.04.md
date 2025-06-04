## Setup Dev Environment on WSL2 Ubuntu 24.04

The original project dependencies are outdated and incompatible with WSL2 running Ubuntu 24.04 (Python 3.12). Therefore, we aim to rebuild a compatible and up-to-date development environment. Additionally, several code adjustments are required to ensure compatibility and functionality with the latest package versions.

### How to install CUDA dev tools

TensorFlow requires system-level CUDA support. Therefore, the CUDA development tools and cuDNN should be installed on the WSL system itself, rather than within a Python virtual environment.

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda-toolkit
sudo apt-get -y install cudnn
```

### Python environment

It's recommended to use a clean Python virtual environment. PyTorch may conflict with TensorFlow, so it's best not to install them at the system level. Instead, use separate virtual environments for each framework to avoid compatibility issues.

```bash
pip3 install -y tensorflow gpflow numpy scipy scikt-learn quandl empyrical-reloaded
```

* The original empyrical package is no longer maintained and is incompatible with the latest Python versions. As an alternative, use [empyrical-reloaded](https://github.com/stefan-jansen/empyrical-reloaded), a community-maintained fork that supports modern Python environments.

### Code Adjustments

* Pandas: [Issue #2](https://github.com/zhanghc24ucl/trading-momentum-transformer/issues/2)