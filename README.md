# 🧠 Detección de Retinopatía
Un enfoque de *deep learning* para la **clasificación de Retinopatía Diabética** usando **ResNet50 + Capa de Atención**.

## 📌 Descripción
Este proyecto implementa una **Red Neuronal Convolucional (CNN)** con un **mecanismo de atención personalizado** para detectar y clasificar la **Retinopatía Diabética (DR)** a partir de imágenes de retina.

Dataset: [APTOS 2019 Blindness Detection](https://www.kaggle.com/competitions/aptos2019-blindness-detection/data)

### 🔎 Clases de diagnóstico
El modelo clasifica cada imagen en una de las siguientes categorías:

- `0` → No DR  
- `1` → DR leve  
- `2` → DR moderada  
- `3` → DR severa  
- `4` → DR proliferativa  

---

## 🎯 Objetivo
Desarrollar un modelo de *deep learning* robusto e interpretable capaz de clasificar imágenes de retina en los 5 niveles de severidad de la retinopatía diabética, mejorando el rendimiento mediante una **capa de atención personalizada**.

---

## ⚙️ Instalación y uso

### Requisitos
Instalar las dependencias desde `requirements.txt`:

```bash
pip install -r requirements.txt
