# clasificador-imagenes

Clasificador de imágenes en tres clases hecho en Google Colab con TensorFlow. Usa transferencia de aprendizaje con MobileNetV2 preentrenada en ImageNet, a la que se le agregó una capa final para las clases del proyecto.

## Clases

- Billete
- Llave
- Moneda

## Número de fotos

| Clase   | Fotos |
|---------|-------|
| Billete | 30    |
| Llave   | 30    |
| Moneda  | 30    |
| Total   | 90    |

Del total, 72 fotos (80%) se usaron para entrenamiento y 18 (20%) para validación.

Además se probaron 11 fotos nuevas que no estaban en el dataset: 5 de billetes, 3 de monedas y 3 de llaves. Entre ellas se incluyó un billete de 100, una denominación que el modelo no había visto en el entrenamiento.

## Exactitud final

| Conjunto      | Exactitud |
|---------------|-----------|
| Entrenamiento | 100%      |
| Validación    | 100% (18 de 18) |
| Prueba        | 100% (11 de 11) |

El modelo se entrenó durante 8 épocas. Las 11 fotos de prueba se clasificaron correctamente, con una confianza de entre 67% y 100%. La confianza más baja fue la del billete de 100, que no estaba en el entrenamiento.

## Matriz de confusión

Resultados sobre el conjunto de validación:

![Matriz de confusión](matriz_confusion.png)

## Cómo ejecutarlo

1. Abrir `Clasificador_Edgar_Jorge_Martin_Del_Campo.ipynb` en Google Colab.
2. Subir `dataset.zip` con las carpetas de cada clase.
3. Ejecutar las celdas en orden para entrenar el modelo y ver la gráfica de exactitud y la matriz de confusión.
4. En la última celda, subir una o varias fotos para que el modelo las clasifique.
