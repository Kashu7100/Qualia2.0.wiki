## Requirements

* [NVIDIA CUDA GPU](https://developer.nvidia.com/cuda-gpus): Compute Capability of the GPU must be at least 3.0.
* [CUDA Toolkit](https://developer.nvidia.com/cuda-zone): Supported Versions: 8.0, 9.0, 9.1, 9.2, 10.0, and 10.1.

    (*Note: Qualia2.0 can be used without GPU*)
* [Python 3.6+](https://www.python.org/)

## Installation
Upgrade of setuptools and pip is recommended before the installation:
```bash
$ pip install -U setuptools pip
```
CUDA Toolkit version can be found by:
```bash
$ nvcc --version
```
Depending on the CUDA version you have installed on your host, choose the best option from following.
```bash
(For CUDA 8.0)
$ python setup.py install --cuda 80
(For CUDA 9.0)
$ python setup.py install --cuda 90
(For CUDA 9.1)
$ python setup.py install --cuda 91
(For CUDA 9.2)
$ python setup.py install --cuda 92
(For CUDA 10.0)
$ python setup.py install --cuda 100
(For CUDA 10.1)
% python setup.py install --cuda 101
(For without CUDA)
$ python setup.py install
```

## Supplemental Information
For the installation on windows, there might be an error installing `fastrlock`. 
If that is the case, use wheel from the following link:
[fastrlock](https://www.lfd.uci.edu/~gohlke/pythonlibs/#fastrlock)

Note that you do need to install the wheel package first:
```bash
$ pip install wheel
```
Then,
```bash
$ pip install /path/to/the/wheel_file.whl
```

In order to utilize the full environment, `atari-py`, `box2d`, and `mujoco-py` should be installed.
```bash
$ pip install atari-py box2d
```
In case pip from the source did not work, use the wheel files from the following links:
* [ atari-py](https://github.com/Kojoley/atari-py/releases)
* [ box2d](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pybox2d)

```bash
$ git clone https://github.com/openai/mujoco-py.git
$ cd mujoco-py
$ pip install -r requirements.txt
$ pip install -r requirements.dev.txt
$ python setup.py install
```
To run `mujoco-py`, [MuJoCo](http://www.mujoco.org/index.html) needs to be installed on the machine.
