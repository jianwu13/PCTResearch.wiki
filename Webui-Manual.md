## stable-diffusion-webui(AUTOMATIC1111)

1. <a href="#webui.folder">folder structure</a>

<a name="webui.folder" />

### folder structure
|Type|Extension|Placing Location|
| :---         |     :---      |          :--- |
|Base Models | .ckpt or .safetensors | \stable-diffusion-webui\models\Stable-diffusion|
|LoRA |.safetensors |\stable-diffusion-webui\models\Lora|
|LyCORIS |.safetensors |\stable-diffusion-webui\models\LyCORIS (A1111 version < 1.5)
| | |\stable-diffusion-webui\models\Lora (A1111 version >= 1.5) |
|Textual Inversion | .safetensors or .pt or .bin | \stable-diffusion-webui\embeddings|
|Upscaler |.pth |\stable-diffusion-webui\models\ESRGAN|
|VAE | .safetensors | \stable-diffusion-webui\models\VAE|


