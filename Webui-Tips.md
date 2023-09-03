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
            <td>ControlNet Models</td>
            <td>.safetensors</td>
            <td>\stable-diffusion-webui\extensions\sd-webui-controlnet\models</td>
        </tr>
        <tr>
            <td>ControlNet Models https://huggingface.co/webui/ControlNet-modules-safetensors/tree/main/</td>
            <td>.safetensors</td>
            <td>\stable-diffusion-webui\models/ControlNet</td>
        </tr>
    </tbody>
</table>
