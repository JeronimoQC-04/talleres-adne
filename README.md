# Talleres · Análisis de Datos No Estructurados

Maestría en Ingeniería Eléctrica, Universidad Tecnológica de Pereira · Jerónimo Quintero Clavijo

| Taller | Cuaderno | Tema |
|---|---|---|
| 1 | `taller-1-texto/taller_1_texto.ipynb` | Procesamiento de texto: ¿se puede distinguir una columna de opinión de una noticia? (MLSUM-es, El País) |
| 2 | `taller-2-audio-imagenes/taller_2_audio.ipynb` | Audio: descriptores acústicos de instrumentos de cuerda y animales, y reconocimiento de habla con Whisper |
| 2 | `taller-2-audio-imagenes/taller_2_imagenes.ipynb` | Imágenes: filtros, ecualización y descriptores en radiografías de tórax (normal vs. neumonía) |

Cada cuaderno sigue la estructura: introducción, objetivos, descripción de los datos, metodología, resultados y análisis, conclusiones, recomendaciones y trabajo futuro. Los cuadernos se entregan con sus salidas.

## Datos

Los datos usados están incluidos en la carpeta `data/` de cada taller, con rutas relativas al cuaderno.

- **Taller 1:** particiones de validación y prueba de MLSUM-es (Scialom et al., 2020).
- **Taller 2, audio:** clips de perro y gato de ESC-50 (Piczak, 2015), notas de violín y chelo de [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments) (CC-BY 3.0) y tres frases grabadas por el autor (`data/asr/`).
- **Taller 2, imágenes:** 60 radiografías de *Chest X-Ray Images (Pneumonia)* (Kermany et al., 2018), del espejo [probml/chest_xray_kaggle](https://github.com/probml/chest_xray_kaggle) (CC BY 4.0); la selección está en `data/xray/manifest.csv`.

## Ejecución

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download es_core_news_md
```

La primera ejecución descarga además el modelo de sentimientos de pysentimiento (taller 1) y el modelo `medium` de Whisper, de unos 1.5 GB (taller 2, audio).
