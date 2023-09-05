## stable-diffusion-webui(AUTOMATIC1111)

https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Command-Line-Arguments-and-Settings#all-command-line-arguments

1. <a href="#webui.command.line.arguments">All command line arguments</a>
1. <a href="#styles.csv">Filename and location to use for styles</a>
1. <a href="#webui.folder">folder structure</a>
1. <a href="#controlnet">ControlNet</a>
    1. <a href="#controlnet.difference"><tt>Deffernce between ControlNet and ControlNet 1.1</tt></a>
<!--    1. <a href="#single.image.tab"><tt>Single Image tag</tt></a> -->
1. <a href="#Adetailer">Adetailer</a>

<a name="webui.command.line.arguments" />

### All command line arguments
[All command line arguments](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Command-Line-Arguments-and-Settings#all-command-line-arguments)

<a name="styles.csv" />

### Filename and location to use for styles
<tt>stable-diffusion-webui\styles.csv</tt>

You can chage this filename with COMMANDLINE_ARGS in webui_user.bat
```
@echo off

set PYTHON=
set GIT=
set VENV_DIR=
set XFORMERS_PACKAGE=xformers==0.0.20
set COMMANDLINE_ARGS=--xformers --styles-file styles2.csv

call webui.bat
```
<a name="webui.folder" />

### folder structure
<table>
    <thead>
        <tr>
            <th>Type</th>
            <th>Extension</th>
            <th>Placing Location</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Base Models</td>
            <td>.ckpt or .safetensors</td>
            <td>\stable-diffusion-webui\models\Stable-diffusion</td>
        </tr>
        <tr>
            <td>LoRA</td>
            <td>.safetensors</td>
            <td>\stable-diffusion-webui\models\Lora</td>
        </tr>
        <tr>
            <td rowspan=2>LyCORIS</td>
            <td rowspan=2>.safetensors</td>
            <td>\stable-diffusion-webui\models\LyCORIS (A1111 version < 1.5)</td>
        </tr>
        <tr>
            <td>\stable-diffusion-webui\models\Lora (A1111 version >= 1.5)</td>
        </tr>
        <tr>
            <td>Textual Inversion(Easy Negative,Bad Prompts v2,charturnerv2)</td>
            <td>.safetensors or .pt or .bin</td>
            <td>\stable-diffusion-webui\embeddings</td>
        </tr>
        <tr>
            <td>Upscaler</td>
            <td>.pth</td>
            <td>\stable-diffusion-webui\models\ESRGAN</td>
        </tr>
        <tr>
            <td>VAE</td>
            <td>.safetensors</td>
            <td>\stable-diffusion-webui\models\VAE</td>
        </tr>
        <tr>
            <td><a href="https://huggingface.co/webui/ControlNet-modules-safetensors/tree/main">ControlNet Models</a></td>
            <td>.safetensors</td>
            <td>\stable-diffusion-webui\models/ControlNet</td>
        </tr>
        <tr>
            <td><a href="https://huggingface.co/lllyasviel/ControlNet-v1-1/tree/main">ControlNet-v1-1</a></td>
            <td>.pth</td>
            <td>\stable-diffusion-webui\extensions\sd-webui-controlnet\models</td>
        </tr>
        <tr>
            <td><a href="https://github.com/Bing-su/adetailer">Adetailer</a> (**You DON'T need to download any model from huggingface,now.except additional model like <a href="https://github.com/ultralytics/ultralytics">ultralytics</a>( yolo model)</td>
            <td>.pt</td>
            <td>\stable-diffusion-webui\models\adetailer</td>
        </tr>
    </tbody>
</table>

<a name="controlnet" />

### ControlNet

<a name="controlnet.difference" />

#### Deffernce between ControlNet and ControlNet 1.1

    1. <a href="#controlnet.difference"><tt>Difference between ControlNet and ControlNet 1.1</tt></a>

ControlNet can install from [webui]->[extensions]->[install form URL]

https://github.com/Mikubill/sd-webui-controlnet.git

ControlNet-v1-1 is updated from [webui]->[extensions]->[installed]->[Check for update]

Check [txt2img]or[img2img]->[<tt>ControlNet v1.1.XXX</tt>]

if it says ControlNet v1.1.XXX then updated.

<table>
    <thead>
        <tr>
            <th>ControlNet 1.1</th>
            <th>ControlNet</th>
            <th>model files</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Instruct Pix2Pix</td>
            <td>-</td>
            <td>control_v11e_sd15_ip2p</td>
        </tr>
        <tr>
            <td>Shuffle</td>
            <td>-</td>
            <td>control_v11e_sd15_shuffle</td>
        </tr>
        <tr>
            <td>Tile</td>
            <td>-</td>
            <td>control_v11f1e_sd15_tile</td>
        </tr>
        <tr>
            <td>Inpaint</td>
            <td>-</td>
            <td>control_v11p_sd15_inpaint</td>
        </tr>
        <tr>
            <td>Lineart	</td>
            <td>-</td>
            <td>control_v11p_sd15_lineart</td>
        </tr>
        <tr>
            <td>Lineart anime</td>
            <td>-</td>
            <td>control_v11p_sd15s2_lineart_anime</td>
        </tr>
        <tr>
            <td>Canny</td>
            <td>Canny</td>
            <td>control_v11p_sd15_canny</td>
        </tr>
        <tr>
            <td>Depth</td>
            <td>Depth</td>
            <td>control_v11f1p_sd15_depth</td>
        </tr>
        <tr>
            <td>Softedge</td>
            <td>HED</td>
            <td>control_v11p_sd15_softedge</td>
        </tr>
        <tr>
            <td>MLSD</td>
            <td>MLSD</td>
            <td>control_v11p_sd15_mlsd</td>
        </tr>
        <tr>
            <td>Normal</td>
            <td>Normal</td>
            <td>control_v11p_sd15_normalbae</td>
        </tr>
        <tr>
            <td>Openpose</td>
            <td>Openpose</td>
            <td>control_v11p_sd15_openpose</td>
        </tr>
        <tr>
            <td>Scribble</td>
            <td>Scribble</td>
            <td>control_v11p_sd15_scribble</td>
        </tr>
        <tr>
            <td>Segmentaion</td>
            <td>Segmentaion</td>
            <td>control_v11p_sd15_seg</td>
        </tr>
    </tbody>
</table>

<!--

<a name="single.image.tab" />

#### Single Image tag

If there isn't Single Image tab in ControlNet(v1.1.40),check gradio version.

```
conda list |findstr gradio
gradio                    3.13.2                   pypi_0    pypi
```
```
pip install --upgrade gradio
```
```
conda list |findstr gradio
gradio                    3.42.0                   pypi_0    pypi
gradio-client             0.5.0                    pypi_0    pypi
```
![Single Image tab](images/SingleImageTab.png)

--->

<a name="Adetailer" />

### Adetailer
1.<tt>Increse model tabs</tt>

stable-diffusion-webui\extensions\adetailer\scripts

!adetailer.py

```
@@ -117,7 +117,10 @@ class AfterDetailerScript(scripts.Script):
         return scripts.AlwaysVisible

     def ui(self, is_img2img):
-        num_models = opts.data.get("ad_max_models", 2)
+# mod start kan 2023/0904
+#        num_models = opts.data.get("ad_max_models", 2)
+        num_models = opts.data.get("ad_max_models", 3)
+# mod end kan 2023/0904
         ad_model_list = list(model_mapping.keys())
         sampler_names = [sampler.name for sampler in all_samplers]
         webui_info = WebuiInfo(
@@ -673,7 +676,10 @@ def on_ui_settings():
     shared.opts.add_option(
         "ad_max_models",
         shared.OptionInfo(
-            default=2,
+# mod start kan 2023/09/04
+#            default=2,
+            default=3,
+# mod end kan 2023/09/04
             label="Max models",
             component=gr.Slider,
             component_args={"minimum": 1, "maximum": 10, "step": 1},
```

