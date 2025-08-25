# Miniproyecto 2: Predicción de Precios y Demanda de Autos Usados

## Integrantes del Equipo
-   Johan David Diaz Lopez
-   Luis David Peñaranda Perez
-   Miguel Ange Lugo Cozzarelli
-   Hector David Sanjuan Fabregas

## Contexto del Proyecto
Plataformas digitales de compra-venta de autos usados requieren modelos predictivos para evaluar rápidamente el precio justo de un vehículo y su demanda esperada. Usando datos históricos reales de ventas, entrenaremos modelos de machine learning para:

1. **Regresión**: Predecir el precio de vehículos usados
2. **Clasificación**: Determinar si un vehículo tiene alta o baja demanda

## Variables Disponibles
**Variables Técnicas**: Marca, Modelo, Año, Tipo de carrocería, Transmisión, Combustible, Tracción  
**Variables Operativas**: Kilometraje, Número de dueños, Cilindrada, Condición del motor  
**Variables de Mercado**: Precio (variable objetivo continua)  
**Variable creada**: HighDemand (clasificación binaria)

---

## Tabla de Contenidos
1. [Carga y Exploración de Datos](#1)
2. [Preprocesamiento y Ingeniería de Features](#2)
3. [Análisis Exploratorio de Datos (EDA)](#3)
4. [División de Datos](#4)
5. [Pipeline de Regresión](#5)
6. [Optimización con GridSearchCV (Regresión)](#6)
7. [Evaluación de Modelos de Regresión](#7)
8. [Pipeline de Clasificación](#8)
9. [Optimización con GridSearchCV (Clasificación)](#9)
10. [Evaluación de Modelos de Clasificación](#10)
11. [Conclusiones y Análisis](#11)

---

**Herramientas Utilizadas**: Python, Pandas, Scikit-learn, Matplotlib, Seaborn