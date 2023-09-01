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
    1. <a href="#install.xformers"><tt>Installing xFormers</tt></a>
    1. <a href="#install.diffusers "><tt>Installing diffusers</tt></a>

diffusers Installation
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





```xml
<dependency>
    <groupId>com.netflix.hystrix</groupId>
    <artifactId>hystrix-core</artifactId>
    <version>x.y.z</version>
</dependency>
```
and for Ivy:

```xml
<dependency org="com.netflix.hystrix" name="hystrix-core" rev="x.y.z" />
```

If you need to download the jars instead of using a build system, create a Maven pom file like this with the desired version:

```xml
<?xml version="1.0"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.netflix.hystrix.download</groupId>
	<artifactId>hystrix-download</artifactId>
	<version>1.0-SNAPSHOT</version>
	<name>Simple POM to download hystrix-core and dependencies</name>
	<url>http://github.com/Netflix/Hystrix</url>
	<dependencies>
		<dependency>
			<groupId>com.netflix.hystrix</groupId>
			<artifactId>hystrix-core</artifactId>
			<version>x.y.z</version>
			<scope/>
		</dependency>
	</dependencies>
</project>
```

Then execute:

```
mvn -f download-hystrix-pom.xml dependency:copy-dependencies
```

It will download hystrix-core-*.jar and its dependencies into ./target/dependency/.

You need Java 6 or later.

<a name="hello" />

## Hello World!

The simplest use of Hystrix is as follows:

```java
public class CommandHelloWorld extends HystrixCommand<String> {

    private final String name;

    public CommandHelloWorld(String name) {
        super(HystrixCommandGroupKey.Factory.asKey("ExampleGroup"));
        this.name = name;
    }

    @Override
    protected String run() {
        // a real example would do work like a network call here
        return "Hello " + name + "!";
    }
}
```
[View Source](../blob/master/hystrix-examples/src/main/java/com/netflix/hystrix/examples/basic/CommandHelloWorld.java)

This command could be used like this:

```java
String s = new CommandHelloWorld("Bob").execute();
Future<String> s = new CommandHelloWorld("Bob").queue();
Observable<String> s = new CommandHelloWorld("Bob").observe();
```

More examples and information can be found in the [[How To Use]] section.

Example source code can be found in the [hystrix-examples](../tree/master/hystrix-examples/src/main/java/com/netflix/hystrix/examples) module.

<a name="building" />

## Building

To checkout the source and build:

```
$ git clone git@github.com:Netflix/Hystrix.git
$ cd Hystrix/
$ ./gradlew build
```

To do a clean build:

```
$ ./gradlew clean build
```

A build should look like this:

```
$ ./gradlew build
:hystrix-core:compileJava
:hystrix-core:processResources UP-TO-DATE
:hystrix-core:classes
:hystrix-core:jar
:hystrix-core:sourcesJar
:hystrix-core:signArchives SKIPPED
:hystrix-core:assemble
:hystrix-core:licenseMain UP-TO-DATE
:hystrix-core:licenseTest UP-TO-DATE
:hystrix-core:compileTestJava
:hystrix-core:processTestResources UP-TO-DATE
:hystrix-core:testClasses
:hystrix-core:test
:hystrix-core:check
:hystrix-core:build
:hystrix-examples:compileJava
:hystrix-examples:processResources UP-TO-DATE
:hystrix-examples:classes
:hystrix-examples:jar
:hystrix-examples:sourcesJar
:hystrix-examples:signArchives SKIPPED
:hystrix-examples:assemble
:hystrix-examples:licenseMain UP-TO-DATE
:hystrix-examples:licenseTest UP-TO-DATE
:hystrix-examples:compileTestJava
:hystrix-examples:processTestResources UP-TO-DATE
:hystrix-examples:testClasses
:hystrix-examples:test
:hystrix-examples:check
:hystrix-examples:build

BUILD SUCCESSFUL

Total time: 30.758 secs
```

On a clean build you will see the unit tests be run and look something like this:

```
> Building > :hystrix-core:test > 147 tests completed
```

# Basic writing and formatting syntax
[Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

# Organizing information with tables
Cells can vary in width and do not need to be perfectly aligned within columns. There must be at least three hyphens in each column of the header row.
| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

Formatting content within your table
You can use formatting such as links, inline code blocks, and text styling within your table:
| Command | Description |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |

You can align text to the left, right, or center of a column by including colons : to the left, right, or on both sides of the hyphens within the header row.
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |

To include a pipe | as content within your cell, use a \ before the pipe:
| Name     | Character |
| ---      | ---       |
| Backtick | `         |
| Pipe     | \|        |

```
> [!NOTE]
> Highlights information that users should take into account, even when skimming.

> [!IMPORTANT]
> Crucial information necessary for users to succeed.

> [!WARNING]
> Critical content demanding immediate user attention due to potential risks.
```

> [!NOTE]
> Highlights information that users should take into account, even when skimming.

> [!IMPORTANT]
> Crucial information necessary for users to succeed.

> [!WARNING]
> Critical content demanding immediate user attention due to potential risks.

# Footnotes
```
Here is a simple footnote[^1].

A footnote can also have multiple lines[^2].

[^1]: My reference.
[^2]: To add line breaks within a footnote, prefix new lines with 2 spaces.
  This is a second line.
```
Here is a simple footnote[^1].

A footnote can also have multiple lines[^2].

[^1]: My reference.
[^2]: To add line breaks within a footnote, prefix new lines with 2 spaces.
  This is a second line.
  
# Task lists
```
- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:
```

- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:

Images
```
![Screenshot of a comment on a GitHub issue showing an image, added in the Markdown, of an Octocat smiling and raising a tentacle.](https://myoctocat.com/assets/images/base-octocat.svg)
```
![Screenshot of a comment on a GitHub issue showing an image, added in the Markdown, of an Octocat smiling and raising a tentacle.](https://myoctocat.com/assets/images/base-octocat.svg)
