# Reconocimiento de dígitos manuscritos

Comparación de KNN, SVM y una red neuronal sobre imágenes de dígitos de 8 × 8 píxeles. El SVM entrenado con datos originales y la red neuronal entrenada con datos aumentados empataron con **357 aciertos de 360 (99.17 %)** en el conjunto de prueba.

**[Abrir en Google Colab](https://colab.research.google.com/github/JuanCarlosBarronLopez/reconocimiento-digitos/blob/main/reconocimiento_digitos.ipynb)** · [Ver el notebook en GitHub](reconocimiento_digitos.ipynb)

![Gráfica de errores por modelo. KNN registra 5 en ambos escenarios, SVM pasa de 3 a 4 y la red neuronal pasa de 12 a 3 tras el aumento.](assets/comparacion-modelos.png)

## Diseño del experimento

Se separaron **1,437 imágenes para entrenamiento** y **360 para prueba** con una división estratificada 80/20 y semilla fija. A partir del conjunto de entrenamiento se generaron **10,000 imágenes sintéticas** con rotaciones, cambios de escala y desplazamientos. Las seis configuraciones se midieron sobre las mismas imágenes reservadas. La línea base de clase más frecuente obtuvo 10.00 %.

| Modelo | Entrenamiento original | Entrenamiento aumentado |
| --- | ---: | ---: |
| KNN (k = 3) | 98.61 % · 5 errores | 98.61 % · 5 errores |
| SVM con kernel RBF | **99.17 % · 3 errores** | 98.89 % · 4 errores |
| Red neuronal MLP | 96.67 % · 12 errores | **99.17 % · 3 errores** |

![Imágenes reales de los tres errores del SVM original. Dos ochos se clasificaron como unos y un nueve como siete.](assets/errores-svm.png)

El efecto del aumento varía entre modelos. En la red neuronal redujo nueve errores, mientras que KNN conservó el mismo resultado y SVM cometió un error adicional. La exactitud corresponde a imágenes reservadas del mismo conjunto. La escritura libre del panel sirve para explorar cómo responden los modelos a trazos nuevos.

## Reproducir

1. Abre el notebook en Colab y selecciona **Entorno de ejecución → Ejecutar todo**.
2. En el panel final, dibuja un dígito o carga uno de los dos ejemplos. El panel muestra la imagen de 8 × 8 que recibe el clasificador y las predicciones de las seis configuraciones.

El entrenamiento y la evaluación también se pueden ejecutar en JupyterLab con Python 3.11 y las [dependencias](requirements.txt). El panel de dibujo usa la comunicación entre el navegador y el kernel de Colab, por lo que esa última celda se ejecuta en Colab.

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab reconocimiento_digitos.ipynb
```

El conjunto de datos se incluye en scikit-learn. [Ficha de `load_digits`](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html)

Proyecto académico de **Juan Carlos Barrón López**.
