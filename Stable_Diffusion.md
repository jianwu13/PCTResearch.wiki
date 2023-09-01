## Stable Diffusion
1. <a href="#win11installation">Windows11 Installation</a>

<a name="win11installation" />

## Windows11 Installation
1. <a href="#prerequisites">Prerequisites</a>
    1. <a href="#git"><tt>git</tt></a>
    1. <a href="#python3.10.6"><tt>python3.10.6</tt></a>
    1. <a href="#anaconda3"><tt>Anaconda3</tt></a>
1. <a href="#make.conda.env">Make conda environment</a>
1. <a href="#download.and.installation">download & installation</a>
    1. <a href="#stablediffusion"><tt>Installing stablediffusion</tt></a>
    1. <a href="#install.nvidia.cuda"><tt>Installing NVIDIA CUDA Toolkit</tt></a>
    1. <a href="#install.pytorch"><tt>Installing PyTorch</tt></a>
    1. <a href="#install.xformers"><tt>Installing xFormers</tt></a>
    1. <a href="#install.diffusers "><tt>Installing diffusers</tt></a>
1. <a href="#operation.confirmation">operation confirmation</a>
    1. <a href="#txt2img"><tt>scripts/txt2img.py</tt></a>
    1. <a href="#img2img"><tt>scripts/img2img.py</tt></a>

<a name='prerequisites'/>

### Prerequisites

<a name='git'/>

#### git
[Git for Windows](https://gitforwindows.org/)

[TortoiseGit](https://tortoisegit.org/download/)\(optional)

<a name='python3.10.6'/>

#### python3.10.6
[https://www.python.org/](https://www.python.org/)
> [!WARNING]
> python3.10.6 is strongly recommended, other versions of python may cause some problems.

<a name='anaconda3'/>

#### Anaconda3
[Anaconda](https://www.anaconda.com/download)

<a name='make.conda.env'/>

### Make conda environment for stable diffusion
Here we use environment name 'diffusion_env'.
```
E:\> conda create --name diffusion_env python==3.10
```
Location of envs are
```
C:\Users\%USERNAME%\anaconda3\envs
```

activate env
```
E:\> conda activate diffusion_env
```
install and update conda
```
(diffusion_env) E:\> conda install conda
(diffusion_env) E:\> conda update conda
```

<a name='download.and.installation'/>

### download & installation

<a name='stablediffusion'/>

#### installing stablediffusion
```
(diffusion_env) E:\> mkdir stable_diffusion
(diffusion_env) E:\> cd stable_diffusion
(diffusion_env) E:\stable_diffusion> git clone https://github.com/Stability-AI/stablediffusion.git
(diffusion_env) E:\stable_diffusion> cd stablediffusion
(diffusion_env) E:\stable_diffusion> pip install -r requirements.txt
...
Successfully built stable-diffusion tokenizers
```
> [!WARNING]
> if you got following error 
> ```
> ...
>       running build_rust
>       error: can't find Rust compiler
> ...
> ```
> You need to Install Rust from
> [rust-lang.org](https://www.rust-lang.org/tools/install)

<a name='install.nvidia.cuda'/>

#### Installing NVIDIA CUDA Toolkit
[NVIDIA CUDA Toolkit downloads](https://developer.nvidia.com/cuda-downloads)

maybe 11.8 is recommended

[CUDA Toolkit 11.8 Downloads](https://developer.nvidia.com/cuda-11-8-0-download-archive)

<a name='install.pytorch'/>

#### Installing PyTorch
There are two method.
- Method 1: Installing PyTorch with Conda
- Method 2: Installing PyTorch with Pip

Both methods are straightforward and can be done.

But pytorch.org says Anaconda is our recommended package manager since it installs all dependencies.

so here we use Method 1

check [pytorch.org](https://pytorch.org/get-started/locally/)
Select your preferences and run the install command.

![Screenshot of a pytorch.org](images/pytorch_dif_py310.png)

It says

conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia

but describes from stablediffusion/environment.yaml
```
pytorch=1.12.1
torchvision=0.13.1
```
So here we alternatively run the following more specific install command.
```
(diffusion_env) E:\stable_diffusion> conda install pytorch==1.12.1 torchvision==0.13.1 torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia
```
> [!IMPORTANT]
> This is one of the most important checkpoints. 
> At this point torch.cuda should be available. 
> Check it!
> ```
> (diffusion_env) E:\stable_diffusion> python
> >>> import torch
> >>> print(torch.__version__)
> 2.0.1
> >>> torch.cuda.is_available()
> True

<a name='install.xformers'/>

#### Installing xFormers
Installation needs a somewhat recent version of nvcc and gcc/g++
```
(diffusion_env) E:\stable_diffusion> conda install -c "conda-forge/label/gcc7" go_win-64
```
then
```
(diffusion_env) E:\stable_diffusion> pip install git+https://github.com/facebookresearch/xformers
```
Upon successful installation, the code will automatically default to memory efficient attention for the self- and cross-attention layers in the U-Net and autoencoder.

<a name='install.diffusers '/>

#### diffusers Installation
```
(diffusion_env) E:\stable_diffusion> pip install git+https://github.com/huggingface/transformers
```
Check if 🤗 Transformers has been properly installed by running the following command:
```
python -c "from transformers import pipeline; print(pipeline('sentiment-analysis')('I love you'))"
```

<a name='operation.confirmation'/>

### Operation Confirmation

<a name='txt2img'/>

#### txt2img.py

<a name='img2img.py'/>

#### img2img.py
