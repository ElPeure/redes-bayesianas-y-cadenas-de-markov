# Redes bayesianas y cadenas de Markov

Trabajo del curso de Inteligencia Artificial (UDP) con dos partes.

## 1. Redes bayesianas con bnlearn

Con el dataset [Crowdedness at the Campus Gym](https://www.kaggle.com/datasets/nsrose7224/crowdedness-at-the-campus-gym) (más de 10.000 filas) se aprende la estructura de una red bayesiana con las variables día de la semana, fin de semana, feriado, inicio de semestre y semestre en curso.

Se comparan tres métodos de aprendizaje de estructura:

- Hill Climbing
- Tree Augmented Naive Bayes (TAN), con `is_weekend` como nodo clase
- Chow-Liu

Para cada uno se aprenden las tablas de probabilidad condicional (CPD) y se grafica el DAG resultante.

## 2. Cadena de Markov: ¿a qué juego le toca hoy?

El enunciado plantea un profesor con 30 juegos pendientes que va rotando cuál juega cada día. El código:

- Genera una matriz de transición de 30x30 con probabilidades aleatorias normalizadas.
- Hace un random walk hasta que la distribución converge, usando un `epsilon` que define el usuario.
- Calcula la distribución estacionaria de forma analítica con vectores propios y la compara con la que se obtuvo por simulación.

## Tecnologías

Python, bnlearn, pandas, NumPy.

## Archivos

El código está en el archivo `dataset: Crowdedness at the Campus Gym`. Es un script de Python aunque no tenga extensión.
