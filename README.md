<div align="center">

# Segmentación de imágenes con SAM

Haz clic sobre un objeto y recórtalo de la imagen, usando el modelo **Segment Anything (ViT-Base)** de Meta AI.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Maxiloxito/Segmentacion-Imagenes-SAM/blob/main/IA2.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?logo=gradio&logoColor=white)

<img src="imagenes/ejemplo-puntos.jpg" alt="Una rana con un caracol encima, seleccionada con dos puntos y recortada del fondo" width="100%">

<sub>Imagen original → puntos marcados → objeto recortado</sub>

</div>

## Qué hace

El notebook abre una pequeña aplicación web en la que puedes:

- Subir una imagen y marcar uno o varios puntos sobre el objeto.
- Obtener el objeto recortado, con el fondo transparente.
- Ver cuántos píxeles se segmentaron.

## Cómo usarlo

1. Abre el notebook con el botón **Open in Colab**.
2. Activa la GPU en *Entorno de ejecución → Cambiar tipo de entorno de ejecución*. También funciona con CPU, pero más lento.
3. Ejecuta todas las celdas. La primera vez se descarga el modelo.
4. Abre el enlace de Gradio que aparece al final.
5. Sube una imagen, haz clic sobre el objeto y pulsa **Segmentar**.

Pulsa **Limpiar** antes de cambiar de imagen, para borrar los puntos anteriores.

## Cómo funciona

<img src="imagenes/arquitectura-sam.png" alt="Arquitectura de SAM: codificador de imagen, codificador de indicaciones y decodificador de máscaras" width="100%">

| Etapa | Qué hace |
|---|---|
| Image encoder | Convierte la imagen en una representación numérica (*embedding*) |
| Prompt encoder | Interpreta las indicaciones; en este proyecto, los puntos marcados |
| Mask decoder | Combina ambas cosas y predice la máscara del objeto |

La aplicación usa esa máscara como canal de transparencia para recortar el objeto.

## Tecnologías

| Herramienta | Uso |
|---|---|
| [facebook/sam-vit-base](https://huggingface.co/facebook/sam-vit-base) | Modelo de segmentación |
| Transformers y PyTorch | Carga y ejecución del modelo |
| Gradio | Interfaz web |
| OpenCV, Pillow y NumPy | Tratamiento de las imágenes |

## Contenido

| Archivo | Descripción |
|---|---|
| [`IA2.ipynb`](IA2.ipynb) | Notebook con la explicación y la aplicación |
| [`imagenes/`](imagenes) | Imágenes de este README |

## Limitaciones

- La aplicación solo acepta puntos. SAM también admite cuadros, como se explica en el notebook.
- Los puntos verdes se dibujan sobre la imagen y quedan visibles en el recorte.

## Referencias

- Kirillov et al., [*Segment Anything*](https://arxiv.org/abs/2304.02643), 2023. El diagrama de la arquitectura proviene de este artículo.
- [Repositorio oficial de Segment Anything](https://github.com/facebookresearch/segment-anything)
