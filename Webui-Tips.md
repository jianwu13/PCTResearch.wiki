## stable-diffusion-webui(AUTOMATIC1111)

1. <a href="#webui.folder">folder structure</a>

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
            <td>ControlNet Models https://huggingface.co/webui/ControlNet-modules-safetensors/tree/main/</td>
            <td>.safetensors</td>
            <td>\stable-diffusion-webui\models/ControlNet</td>
        </tr>
        <tr>
            <td>[ControlNet-v1-1](https://huggingface.co/lllyasviel/ControlNet-v1-1/tree/main)</td>
            <td>.pth</td>
            <td>\stable-diffusion-webui\extensions\sd-webui-controlnet\models</td>
        </tr>
    </tbody>
</table>
ControlNet 1.1	旧 ControlNet	モデルファイル
Instruct Pix2Pix	–	control_v11e_sd15_ip2p
Shuffle	–	control_v11e_sd15_shuffle
Tile	–	control_v11f1e_sd15_tile
Inpaint	–	control_v11p_sd15_inpaint
Lineart	–	control_v11p_sd15_lineart
Lineart anime	–	control_v11p_sd15s2_lineart_anime
Canny	Canny	control_v11p_sd15_canny
Depth	Depth	control_v11f1p_sd15_depth
Softedge	HED	control_v11p_sd15_softedge
MLSD	MLSD	control_v11p_sd15_mlsd
Normal	Normal	control_v11p_sd15_normalbae
Openpose	Openpose	control_v11p_sd15_openpose
Scribble	Scribble	control_v11p_sd15_scribble
Segmentaion	Segmentaion	control_v11p_sd15_seg