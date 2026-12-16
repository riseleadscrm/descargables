---
layout: default
title: Crea videos con IA gratis con Wan 2.2
description: Cómo usar Wan, el modelo de video de código abierto de Alibaba, y cómo poner a Claude de director.
palabra: WAN
permalink: /wan/
logo: /assets/logos/wan.png
logo_oscuro: true
---

## Links oficiales

- **Repositorio oficial en GitHub:** [github.com/Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2)
- **Modelo TI2V-5B en Hugging Face:** [huggingface.co/Wan-AI/Wan2.2-TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)
- **Página oficial para probarlo online:** [wan.video](https://wan.video)

## Qué es

Wan es la familia de modelos de video de Alibaba. La versión 2.2 es de **código abierto**: la descargas de GitHub y la usas en tu propio equipo, sin créditos ni mensualidades.

- **Texto a video:** escribes lo que quieres ver y lo genera.
- **Imagen a video:** subes una foto de tu producto y la convierte en video.
- Videos en 720p a 24 cuadros por segundo, horizontales o verticales.
- Licencia Apache 2.0: libre para usar, incluso en proyectos comerciales.

## Tres formas de usarlo

1. **Probarlo online.** En [wan.video](https://wan.video) o en demos de Hugging Face. Es lo más fácil para empezar, pero tiene límites, filas de espera o créditos.
2. **En tu computador.** Con ComfyUI o desde la terminal. Necesitas una tarjeta gráfica potente: el modelo TI2V-5B pide al menos **24 GB de memoria de video** (por ejemplo, una RTX 4090).
3. **Rentar una GPU en la nube.** Si no tienes la tarjeta, rentas una GPU por horas, instalas Wan ahí y pagas solo el tiempo que la usas.

> ¿Empiezas de cero? Prueba primero online. Cuando sepas qué videos quieres hacer, pasa a tu computador o a una GPU rentada.

## Instalarlo paso a paso

Para la opción 2 o 3. Si no te sientes cómodo con la terminal, pídele a Claude Code que lo haga contigo.

```bash
# 1. Descarga el proyecto
git clone https://github.com/Wan-Video/Wan2.2.git
cd Wan2.2

# 2. Instala lo necesario (PyTorch 2.4 o más nuevo)
pip install -r requirements.txt

# 3. Descarga el modelo TI2V-5B
pip install "huggingface_hub[cli]"
huggingface-cli download Wan-AI/Wan2.2-TI2V-5B --local-dir ./Wan2.2-TI2V-5B

# 4. Genera tu primer video vertical
python generate.py --task ti2v-5B --size 704*1280 \
  --ckpt_dir ./Wan2.2-TI2V-5B --offload_model True \
  --convert_model_dtype --t5_cpu \
  --prompt "tu prompt aquí"
```

## Pon a Claude de director

Copia este prompt en Claude y cambia lo que está entre corchetes:

> "Eres director de video para redes sociales. Quiero un reel vertical de [15 segundos] para [producto o negocio], dirigido a [cliente ideal].
> 1. Escribe el guion en 3 a 5 escenas de máximo 5 segundos.
> 2. Para cada escena dame un prompt en inglés para Wan 2.2 con: sujeto, acción, lugar, movimiento de cámara, luz y estilo.
> 3. Indica si la escena es texto a video o imagen a video (y qué foto debo subir).
> 4. Al final, sugiere el texto en pantalla y la música para editar."

Wan responde mejor a prompts en inglés, aunque el guion esté en español.

## Prompts listos

Fórmula: **sujeto + acción + lugar + cámara + luz + estilo**.

- **Producto en la playa:** `A [product] on the sand at sunset, waves in the background, slow dolly-in, golden hour light, cinematic, shallow depth of field`
- **Detalle de producto:** `Extreme close-up of [product] rotating slowly on a marble table, soft studio light, clean minimal background, commercial style`
- **Escena de tu local:** `Inside a cozy [coffee shop], customers smiling, handheld camera walking forward, warm natural light, realistic`
- **Foto a video:** sube la foto de tu producto y escribe `subtle camera push-in, light reflections moving across the surface, premium commercial look`

## Antes de empezar

- El software es gratis, pero necesitas una GPU potente o pagar por horas una en la nube.
- Los modelos de 14B piden GPUs de al menos 80 GB: para empezar usa el TI2V-5B.
- No uses la cara ni la voz de personas reales sin su permiso, ni marcas o logos de terceros.
