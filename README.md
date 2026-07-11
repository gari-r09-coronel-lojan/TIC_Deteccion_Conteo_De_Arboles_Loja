# 🌳 Conteo Automático de Árboles en Zonas Urbanas de Loja mediante YOLOv8

![UNL](https://img.shields.io/badge/Universidad_Nacional_de_Loja-UNL-blue?style=for-the-badge)
![Carrera](https://img.shields.io/badge/Carrera-Computación-blue?style=for-the-badge)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-yellow?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge)

## 📝 Descripción del Proyecto
Este proyecto es el resultado del **Trabajo de Integración Curricular** para la obtención del título de Ingeniero en Ciencias de la Computación en la Universidad Nacional de Loja (UNL). 

El objetivo principal es determinar el nivel de precisión alcanzable al ajustar el modelo **YOLOv8** para el conteo automático de árboles en zonas urbanas de la ciudad de Loja, utilizando un dataset propio construido a partir de ortofotos de alta resolución capturadas con drones. Se aplicó un enfoque metodológico basado en **MLOps (Machine Learning Operations)**, dividiendo el trabajo en fases de Ingeniería de Datos e Ingeniería del Modelo.

## Objetivos
*   **Construir un dataset robusto:** Procesamiento, limpieza y etiquetado manual de imágenes aéreas de las zonas urbanas de Loja.
*   **Entrenar y evaluar YOLOv8:** Experimentación con múltiples variantes del modelo (Nano, Small, Medium, Large) para encontrar el equilibrio ideal entre capacidad de detección y precisión.

## 📊 Ingeniería de Datos (El Dataset)
Debido a la ausencia de inventarios digitales actualizados, se construyó un dataset especializado a partir de imágenes de muy alta resolución (5472x3648 píxeles) proporcionadas por la UNL.
*   **Depuración:** De 1,908 imágenes iniciales, se validaron 1,111 (58.24%) como aptas para el proyecto.
*   **Mejora Visual:** Se implementó un pipeline de realce utilizando el algoritmo **CLAHE** (Contrast Limited Adaptive Histogram Equalization) en el canal L del espacio LAB, logrando un incremento del **147% en el brillo** y **78% en el contraste** para mitigar problemas de iluminación en zonas sombreadas.
*   **Tileado (Tiling):** Para evitar la pérdida de información de objetos pequeños (copas de árboles) al redimensionar, las imágenes originales se dividieron en bloques de **1024x1024 píxeles** con un **20% de solapamiento**.
*   **Dataset Final:** El conjunto tileado generó **12,350 subimágenes**, divididas en:
    *   `Train` (Entrenamiento): 70% (8,645 imágenes).
    *   `Val` (Validación): 20% (2,470 imágenes).
    *   `Test` (Prueba): 10% (1,235 imágenes).
*   **Etiquetado:** Realizado manualmente con LabelImg en formato YOLO (Bounding Boxes) para una única clase (`0: arbol`).

## Ingeniería del Modelo y Experimentos
Se evaluaron progresivamente las variantes de YOLOv8. Al notar que las arquitecturas más pequeñas sufrían con las características complejas de la vegetación densa, se escaló hasta el modelo **YOLOv8l (Large)**. 

Para optimizar el modelo Large, se realizó un experimento comparativo entre los optimizadores **SGD** y **AdamW**. AdamW demostró una convergencia más rápida y estable, superando al enfoque estándar. Finalmente, se aplicó un proceso de **Fine-Tuning** (Ajuste Fino) con una tasa de aprendizaje reducida (0.00025) durante 50 épocas adicionales.

## Resultados Finales
El modelo definitivo (YOLOv8l + AdamW + Fine-Tuning) alcanzó métricas sobresalientes en el conjunto de prueba independiente:

| Métrica | Valor Alcanzado |
| :--- | :--- |
| **Precisión** | `80.98% (~81%)`|
| **Recall** | `65.85%`|
| **mAP@50** | `0.7664`|
| **mAP@50-95** | `0.5533`|

## 💻 Herramientas y Tecnologías
*   **Deep Learning & Visión Computacional:** `Ultralytics YOLOv8`, `PyTorch`, `OpenCV`.
*   **Análisis y Procesamiento:** `Python`, `NumPy`, `Pandas`, `Matplotlib`.
*   **Despliegue y Pruebas:** `Gradio` (para la interfaz de usuario gráfica), `Google Colab Pro` (Entrenamiento con GPU A100).
*   **Gestión de Datos:** `LabelImg`, `Git LFS`.

## ⚙️ Uso y Despliegue (Interfaz Gráfica)
El proyecto incluye una Interfaz Gráfica de Usuario (GUI) construida con **Gradio**, que permite cargar cualquier imagen urbana, ajustar dinámicamente el umbral de confianza y realizar el conteo en tiempo real.
