# noetix_sdk_boomy
noetix robot Boomy sdk.

### Prebuild environment
* OS  (Ubuntu 22.04 LTS)
* CPU  (aarch64 and x86_64)
* Compiler  (gcc version 11.4.0)

### Environment Setup

Before building or running the SDK, ensure the following dependencies are installed:

- CMake (version 3.3 or higher)
- GCC (version 11.4.0)
- Make

You can install the required packages on Ubuntu 22.04 with:

```bash
apt-get update
apt-get install -y cmake g++ build-essential libyaml-cpp-dev libeigen3-dev libboost-all-dev libfmt-dev pybind11-dev nlohmann-json3-dev
```

### Build examples

To build the examples inside this repository:

```bash
./build.sh
```

### Notice
For more reference information, please go to [Noetix Document Center](https://web.noetixrobotics.com/docs/en/%E9%80%9A%E7%94%A8%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA/Boomy%20%E7%BB%BC%E5%90%88%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3/).
