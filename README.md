# Clasificación de prendas con CNN en FashionMNIST usando PyTorch

## 1. Descripción del proyecto

Este proyecto implementa un modelo de **Deep Learning basado en Redes Neuronales Convolucionales (CNN)** para clasificar imágenes del dataset **Fashion-MNIST**.

Fashion-MNIST es un dataset muy utilizado para aprender visión por computador. Contiene imágenes en escala de grises de **28x28 píxeles** que representan diferentes tipos de prendas de ropa.

El objetivo del notebook es construir todo el pipeline de entrenamiento de un modelo de clasificación de imágenes utilizando **PyTorch**, desde la carga del dataset hasta la evaluación del modelo.

El proyecto muestra los pasos fundamentales que cualquier ingeniero de IA sigue al entrenar un modelo de visión por computador.

---

# 2. Dataset

El dataset **Fashion-MNIST** contiene:

- 60.000 imágenes para entrenamiento  
- 10.000 imágenes para test  
- imágenes en escala de grises  
- tamaño **28×28 píxeles**  
- **10 clases de ropa**

### Clases del dataset

| Label | Clase |
|------|------|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

---

# 3. Pipeline del proyecto

El notebook sigue el flujo típico de un proyecto de Deep Learning:

1. Carga del dataset  
2. Transformación y normalización de imágenes  
3. Creación de `DataLoader`  
4. Definición de la arquitectura CNN  
5. Entrenamiento del modelo  
6. Evaluación del modelo  
7. Predicción sobre imágenes nuevas  
8. Visualización de resultados  

---

# 4. Arquitectura del modelo

El modelo utilizado es una **Red Neuronal Convolucional (CNN)**.

Las CNN están diseñadas específicamente para trabajar con imágenes porque utilizan **filtros convolucionales** que detectan patrones espaciales como bordes, texturas o formas.

La arquitectura típica incluye:

- Capas convolucionales (`Conv2D`)
- Funciones de activación (`ReLU`)
- Capas de pooling (`MaxPooling`)
- Capas totalmente conectadas (`Fully Connected`)
- `Softmax` para clasificación

Este tipo de arquitectura permite al modelo aprender **representaciones jerárquicas de las imágenes**.

---

# 5. Entrenamiento del modelo

Durante el entrenamiento:

1. Las imágenes se pasan por la red neuronal.
2. El modelo produce una predicción.
3. Se calcula el error usando una **función de pérdida**.
4. Se ajustan los pesos mediante **backpropagation**.
5. Se optimizan los parámetros con un optimizador como **Adam** o **SGD**.

Este proceso se repite durante varias **epochs** hasta que el modelo aprende patrones útiles en los datos.

---

# 6. Evaluación

El modelo se evalúa utilizando:

- **Accuracy**
- Predicciones sobre el conjunto de test
- Comparación entre etiquetas reales y predichas

Esto permite medir la capacidad del modelo para **generalizar a datos no vistos**.

---

# 7. Tecnologías utilizadas

- Python
- PyTorch
- NumPy
- Matplotlib

---

# 8. Objetivo educativo

Este notebook está pensado para:

- aprender el flujo completo de entrenamiento de modelos de visión
- entender cómo funcionan las CNN
- practicar PyTorch en un problema real
- construir intuición sobre clasificación de imágenes

---

# 9. Posibles mejoras

El proyecto puede ampliarse con:

- Data augmentation
- Regularización (`Dropout`, `BatchNorm`)
- Arquitecturas más profundas
- Transfer learning con modelos preentrenados
- Evaluación con matriz de confusión
