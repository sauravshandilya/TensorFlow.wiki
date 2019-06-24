# Installation of Tensor Flow

## Tested on:
* Ubuntu 16.04
* Python 3.7

## Installation
1. Download Anaconda (Python 3.7)

[https://www.anaconda.com/distribution/#linux](https://www.anaconda.com/distribution/#linux)

2. Install Anaconda

`bash ./Anaconda3-2019.03-Linux-x86_64.sh`

3.  Create conda virtual environment (TF is installed in virual environment and not system-wide)

`conda create -n TFEnv`

In case conda is not detected as valid command, add it into .bashrc or .zshrc

export PATH=~/anaconda3/bin:$PATH

4. Activate Conda environment

`conda activate TFEnv`

5. Download TF for environment

`pip install --upgrade tensorflow`
`pip install tensorflow-gpu`


6. Start python and import tensorflow


## Reference
[Video link ](https://www.youtube.com/watch?v=Pgu81wbmWNU)