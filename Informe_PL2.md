# PL2 — Informe de Estadística Inferencial

**Estudio comparativo de puntuaciones de videojuegos entre el Nivel 4 (Recomendado) y el Nivel 5 (Excepcional)**

*Dataset:* `game_data_new.csv` · *Herramienta:* RStudio (`stats`, `car`, `ggplot2`, `gridExtra`)

## Índice

1. [Introducción](#1-introducción)
   * [1.1. Contexto](#11-contexto)
   * [1.2. Objetivo](#12-objetivo)
   * [1.3. Alcance](#13-alcance)
2. [Metodología](#2-metodología)
   * [2.1. Poblaciones y propiedad estudiada](#21-poblaciones-y-propiedad-estudiada)
   * [2.2. Muestras y origen de los datos](#22-muestras-y-origen-de-los-datos)
   * [2.3. Normalidad de los datos](#23-normalidad-de-los-datos)
   * [2.4. Homogeneidad de las varianzas](#24-homogeneidad-de-las-varianzas)
   * [2.5. Hipótesis](#25-hipótesis)
   * [2.6. Herramientas](#26-herramientas)
3. [Resultados](#3-resultados)
   * [3.1. Normalidad de los datos (muestras pequeñas)](#31-normalidad-de-los-datos-muestras-pequeñas)
   * [3.2. Análisis de homogeneidad de varianzas (muestras pequeñas)](#32-análisis-de-homogeneidad-de-varianzas-muestras-pequeñas)
   * [3.3. Intervalos de confianza](#33-intervalos-de-confianza)
   * [3.4. Contrastes de hipótesis](#34-contrastes-de-hipótesis)
4. [Análisis de resultados](#4-análisis-de-resultados)
   * [4.1. Diferencia de medias poblacionales](#41-diferencia-de-medias-poblacionales)
   * [4.2. Diferencia de medianas poblacionales](#42-diferencia-de-medianas-poblacionales)
   * [4.3. Diferencia de proporciones poblacionales](#43-diferencia-de-proporciones-poblacionales)
5. [Conclusiones](#5-conclusiones)
6. [Actividad extra y enlace al CSV](#6-actividad-extra-y-enlace-al-csv)
7. [Referencias](#7-referencias)

---

## 1. Introducción

### 1.1. Contexto

En el ámbito de la industria del entretenimiento digital y el análisis de videojuegos, los catálogos digitales recopilan de forma sistemática valoraciones emitidas por miles de usuarios. Dichos registros combinan una puntuación numérica continua en una escala de $0$ a $5$ puntos con una clasificación cualitativa que agrupa cada título según su nivel de recepción general. Tras haber realizado un estudio exploratorio y descriptivo inicial (PL1), resulta fundamental aplicar técnicas de estadística inferencial para comprobar si las diferencias observadas en las muestras reflejan comportamientos estadísticamente significativos en las poblaciones completas de videojuegos.

### 1.2. Objetivo

El objetivo principal de esta investigación es realizar un estudio de estadística inferencial sobre las puntuaciones continuas (`rating`) de los videojuegos del catálogo, con el fin de estimar intervalos de confianza y contrastar hipótesis sobre las diferencias existentes en las medias, medianas y proporciones poblacionales entre los videojuegos clasificados en el **Nivel 4 (Recomendado)** y los clasificados en el **Nivel 5 (Excepcional)**.

### 1.3. Alcance

El estudio se circunscribe a los videojuegos registrados en el conjunto de datos de trabajo (`game_data_new.csv`), empleando los mismos datos de partida utilizados en la práctica descriptiva. Se analizan dos poblaciones definidas por la categoría superior de valoración (`rating_top == 4` y `rating_top == 5`), extrayendo de cada una muestra grande ($n = 50$ observaciones por grupo, $100$ en total) y muestras pequeñas ($n = 25$ observaciones por grupo, $50$ en total) para evaluar los supuestos paramétricos y calcular las estimaciones por intervalos de confianza al $95\%$.

---

## 2. Metodología

### 2.1. Poblaciones y propiedad estudiada

Cada individuo de estudio representa un videojuego registrado en el catálogo analizado. Se definen dos poblaciones independientes a partir de la variable cualitativa categoría superior de valoración (`rating_top`):

* **Población 1 (Nivel 4 - Recomendado):** Corresponde al conjunto total de videojuegos catalogados con categoría superior igual a $4$ ($2.273$ títulos en el registro completo).
* **Población 2 (Nivel 5 - Excepcional):** Corresponde al conjunto total de videojuegos catalogados con categoría superior igual a $5$ ($460$ títulos en el registro completo).

La propiedad principal estudiada sobre ambas poblaciones es la puntuación continua (`rating`), variable cuantitativa continua medida en puntos dentro de una escala comprendida entre $0$ y $5$ puntos. Adicionalmente, para el estudio inferencial de proporciones, se define el suceso de interés como la obtención de una puntuación alta igual o superior a $4{,}20$ puntos ($\text{rating} \ge 4{,}20$).

### 2.2. Muestras y origen de los datos

Los datos proceden del archivo `game_data_new.csv`, que contiene un total de $4.000$ registros de videojuegos. Manteniendo la coherencia con el estudio descriptivo previo y cumpliendo el requisito de disponer de más de $30$ observaciones por grupo, se han configurado dos niveles de muestreo:

* **Muestras grandes ($n_1 = 50$, $n_2 = 50$):** Se han seleccionado $50$ videojuegos del Nivel 4 y $50$ videojuegos del Nivel 5 ($100$ observaciones en total), empleados para la estimación de intervalos de confianza de medias y proporciones poblacionales.
* **Muestras pequeñas ($n_1 = 25$, $n_2 = 25$):** Se han extraído submuestras de $25$ videojuegos para el Nivel 4 y $25$ videojuegos para el Nivel 5 ($50$ observaciones en total, $n < 30$), destinadas específicamente a la verificación de normalidad, homogeneidad de varianzas e intervalos en muestras reducidas.

**Tabla 1. Muestras utilizadas en el informe**

| Categoría | Tamaño muestra | Muestra (`rating` ordenado) |
| :--- | :--- | :--- |
| **Nivel 4** | Grande ($50$) | `3.09 3.23 3.28 3.30 3.42 3.45 3.51 3.52 3.54 3.57 3.64 3.65 3.66 3.67 3.72 3.73 3.78 3.79 3.80 3.82 3.89 3.92 3.93 3.94 3.94 3.97 3.97 4.01 4.03 4.04 4.05 4.06 4.07 4.07 4.07 4.09 4.09 4.10 4.13 4.14 4.15 4.16 4.16 4.17 4.18 4.23 4.24 4.26 4.26 4.29` |
| **Nivel 4** | Pequeña ($25$) | `3.42 3.45 3.51 3.54 3.57 3.66 3.67 3.80 3.89 3.92 3.93 3.94 4.01 4.03 4.04 4.05 4.06 4.07 4.07 4.07 4.09 4.15 4.16 4.23 4.26` |
| **Nivel 5** | Grande ($50$) | `4.02 4.02 4.11 4.13 4.16 4.19 4.24 4.24 4.28 4.30 4.30 4.32 4.32 4.33 4.34 4.36 4.37 4.38 4.38 4.38 4.38 4.38 4.38 4.39 4.39 4.39 4.39 4.40 4.40 4.41 4.41 4.42 4.42 4.44 4.44 4.45 4.46 4.46 4.46 4.47 4.48 4.49 4.50 4.51 4.51 4.58 4.59 4.61 4.66 4.69` |
| **Nivel 5** | Pequeña ($25$) | `4.11 4.13 4.16 4.24 4.30 4.34 4.36 4.38 4.38 4.38 4.38 4.39 4.40 4.41 4.42 4.44 4.46 4.47 4.49 4.51 4.51 4.58 4.59 4.61 4.66` |

### 2.3. Normalidad de los datos

Para determinar la aplicabilidad de los métodos inferenciales paramétricos en muestras pequeñas ($n < 30$), se evalúa si la variable puntuación continua (`rating`) sigue una distribución normal en cada grupo mediante el contraste de Shapiro-Wilk (adoptando un nivel de significación $\alpha = 0{,}05$) y mediante la inspección visual de los gráficos cuantil-cuantil (Q-Q plot). Si el $p\text{-valor}$ obtenido es inferior a $0{,}05$, se rechaza la hipótesis nula de normalidad.

### 2.4. Homogeneidad de las varianzas

Dado que tanto el cálculo de intervalos de confianza para la diferencia de medias poblacionales como el contraste de hipótesis para la diferencia de medias poblacionales, cuando se utilizan muestras pequeñas, se realizan de forma diferente en función de si las varianzas de las dos poblaciones son iguales o no, se ha llevado a cabo una comprobación de homogeneidad de las varianzas a partir de los datos de las muestras pequeñas, obteniéndose que las varianzas no son homogéneas (son distintas).

### 2.5. Hipótesis

La investigación pretende comprobar si se cumplen las siguientes hipótesis:

* **Hipótesis 1:** Existe una diferencia significativa entre la media de las puntuaciones de los videojuegos del Nivel 5 (Excepcional) y la media de las puntuaciones de los videojuegos del Nivel 4 (Recomendado).
* **Hipótesis 2:** Existe una diferencia significativa entre la mediana de las puntuaciones de los videojuegos del Nivel 5 (Excepcional) y la mediana de las puntuaciones de los videojuegos del Nivel 4 (Recomendado).
* **Hipótesis 3:** Existe una diferencia significativa entre la proporción de videojuegos que tienen una puntuación igual o superior a $4{,}20$ puntos en el Nivel 5 (Excepcional) y la proporción de videojuegos que tienen una puntuación igual o superior a $4{,}20$ puntos en el Nivel 4 (Recomendado).

### 2.6. Herramientas

Se han procesado los datos utilizando la aplicación RStudio y las funciones del paquete base `stats` para realizar los contrastes de normalidad (`shapiro.test`), de homogeneidad de varianzas (`var.test`), el cálculo de intervalos de confianza y contrastes de hipótesis sobre medias (`t.test`), sobre medianas (`wilcox.test`) y sobre proporciones (`prop.test`), así como los cuantiles de la distribución normal (`qnorm`) y $t$ de Student (`qt`); el paquete `car` para generar los diagramas Q-Q (`qqPlot`) y realizar el test de Levene sobre la homogeneidad de varianzas (`leveneTest`); el paquete `ggplot2` para representar los diagramas de intervalos de confianza; y el paquete `gridExtra` (`grid.arrange`) para combinar los gráficos de proporciones en una misma figura.

---

## 3. Resultados

En este apartado se presentan los resultados obtenidos en las pruebas de normalidad y homogeneidad de varianzas, los intervalos de confianza calculados al $95\%$ y los estadísticos, regiones de aceptación y $p\text{-valores}$ correspondientes a los contrastes de hipótesis planteados.

### 3.1. Normalidad de los datos (muestras pequeñas)

Se ha realizado una comprobación gráfica para cada una de las muestras pequeñas de tamaño $25$, obteniendo los histogramas con curva normal superpuesta de la **Figura 1**.

![Figura 1. Histogramas de las muestras pequeñas](figuras/figura1_histogramas.png)

También se han obtenido los diagramas Q-Q, con región de aceptación del $95\%$, que se representan en la **Figura 2**.

![Figura 2. Diagramas Q-Q de las muestras pequeñas](figuras/figura2_qqplot.png)

En la **Tabla 2** se muestran los resultados del test de normalidad realizado para cada una de las muestras pequeñas.

**Tabla 2. Test de normalidad realizados (muestras pequeñas, $n = 25$)**

| Test de normalidad | Muestra pequeña Nivel 4 | Muestra pequeña Nivel 5 |
| :--- | :--- | :--- |
| **Shapiro-Wilk** | $p\text{-valor} = 0{,}0197$ ($W = 0{,}9015$) | $p\text{-valor} = 0{,}3629$ ($W = 0{,}9573$) |

En el caso de la muestra pequeña del Nivel 5, se ha superado el test de Shapiro-Wilk para un nivel de significación de $0{,}05$, pues el $p\text{-valor}$ ($0{,}3629$) supera dicho valor; por tanto, puede asumirse que los datos del Nivel 5 tienen una distribución Normal. Por el contrario, en la muestra pequeña del Nivel 4 el $p\text{-valor}$ ($0{,}0197$) es inferior a $0{,}05$, por lo que se rechaza la normalidad y se observa desviación respecto a la recta teórica en la **Figura 2**.

### 3.2. Análisis de homogeneidad de varianzas (muestras pequeñas)

Para comprobar si las varianzas de las poblaciones son diferentes o iguales, se ha realizado un test de Levene de homogeneidad de varianzas y un contraste $F$ de Snedecor utilizando las muestras pequeñas, cuyos resultados se resumen en la **Tabla 3**.

**Tabla 3. Contrastes de homogeneidad de varianzas (muestras pequeñas, $n = 25$)**

| Prueba estadística | Estadístico | Grados de libertad | $p\text{-valor}$ |
| :--- | :--- | :--- | :--- |
| **Test F de Snedecor** | $F = 3{,}1988$ | $df_1 = 24,\; df_2 = 24$ | $0{,}0060$ |
| **Test de Levene** | $F = 5{,}2510$ | $df_1 = 1,\; df_2 = 48$ | $0{,}0264$ |

Al obtenerse en ambos contrastes un $p\text{-valor}$ inferior al nivel de significación de $0{,}05$ ($p = 0{,}0264$ en el test de Levene), se rechaza la hipótesis de igualdad de varianzas y se asume que las varianzas poblacionales de los videojuegos del Nivel 4 y del Nivel 5 son distintas, tal como se observa también en los diagramas de caja de la **Figura 3**.

![Figura 3. Diagramas de caja comparativos de dispersión en muestras pequeñas](figuras/figura3_boxplots.png)

### 3.3. Intervalos de confianza

Todos los intervalos de confianza expuestos en este apartado se han calculado para un nivel de confianza del $95\%$, es decir, con un nivel de significación $\alpha = 0{,}05$.

#### 3.3.1. Intervalos de confianza para medias poblacionales

En las **Tablas 4 y 5** se muestran los resultados del cálculo de los intervalos de confianza al $95\%$ para la puntuación media poblacional utilizando las muestras grandes ($n = 50$) y las muestras pequeñas ($n = 25$).

**Tabla 4. Intervalo de confianza para la media poblacional usando muestras grandes**

| Medidas | Nivel 4 (Recomendado) | Nivel 5 (Excepcional) |
| :--- | :--- | :--- |
| **Tamaño muestra** | $50$ juegos | $50$ juegos |
| **Media muestral** | $3{,}88$ puntos | $4{,}38$ puntos |
| **Intervalo de confianza ($95\%$) para la media poblacional** | $[3{,}79,\; 3{,}96]$ puntos | $[4{,}34,\; 4{,}42]$ puntos |

**Tabla 5. Intervalo de confianza para la media poblacional usando muestras pequeñas**

| Medidas | Nivel 4 (Recomendado) | Nivel 5 (Excepcional) |
| :--- | :--- | :--- |
| **Tamaño muestra** | $25$ juegos | $25$ juegos |
| **Media muestral** | $3{,}90$ puntos | $4{,}40$ puntos |
| **Intervalo de confianza ($95\%$) para la media poblacional** | $[3{,}80,\; 4{,}01]$ puntos | $[4{,}35,\; 4{,}46]$ puntos |

En la **Figura 4** aparecen representados los intervalos de confianza al $95\%$ para las medias poblacionales de los videojuegos del Nivel 4 y del Nivel 5, tanto para las muestras grandes como para las muestras pequeñas.

![Figura 4. Intervalos de confianza para la media poblacional de cada categoría](figuras/figura4_ic_medias.png)

#### 3.3.2. Intervalos de confianza para la diferencia de medias poblacionales

Dado que en el apartado 3.2 se comprobó que las varianzas de ambas poblaciones son diferentes, los intervalos de confianza al $95\%$ para la diferencia entre la media poblacional del Nivel 5 frente a la del Nivel 4 ($\mu_5 - \mu_4$) se han calculado mediante la aproximación de Welch. Los resultados se muestran en la **Tabla 6** y se representan en la **Figura 5**.

**Tabla 6. Intervalos de confianza para la diferencia de medias**

| Medidas | Muestras grandes | Muestras pequeñas |
| :--- | :--- | :--- |
| **Tamaño de muestras** | Nivel 4 $= 50$ juegos<br>Nivel 5 $= 50$ juegos | Nivel 4 $= 25$ juegos<br>Nivel 5 $= 25$ juegos |
| **Diferencia de medias muestrales (media del nivel 5 menos media del nivel 4)** | $0{,}51$ puntos | $0{,}50$ puntos |
| **Intervalo de confianza ($95\%$) para la diferencia de medias poblacionales** | $[0{,}41,\; 0{,}60]$ puntos | $[0{,}38,\; 0{,}62]$ puntos |

![Figura 5. Intervalos de confianza para la diferencia de medias según muestra](figuras/figura5_ic_dif_medias.png)

#### 3.3.3. Intervalos de confianza para proporciones (muestras grandes)

Para el cálculo de intervalos de confianza de proporciones se han utilizado únicamente las muestras grandes ($n = 50$ por grupo), considerando como suceso de interés la obtención de una puntuación igual o superior a $4{,}20$ puntos ($\text{rating} \ge 4{,}20$). En la **Tabla 7** se muestran los resultados obtenidos con una confianza del $95\%$.

**Tabla 7. Intervalos de confianza para proporciones usando muestras grandes**

| Medidas | Nivel 4 (Recomendado) | Nivel 5 (Excepcional) |
| :--- | :--- | :--- |
| **Tamaño muestra** | $50$ juegos | $50$ juegos |
| **Proporción muestral** | $0{,}10$ | $0{,}88$ |
| **Intervalo de confianza ($95\%$) para la proporción poblacional** | $[0{,}02,\; 0{,}18]$ | $[0{,}79,\; 0{,}97]$ |

#### 3.3.4. Intervalo de confianza para la diferencia de proporciones (muestras grandes)

En la **Tabla 8** se muestran los resultados del cálculo del intervalo de confianza al $95\%$ para la diferencia de proporciones poblacionales de videojuegos con puntuación igual o superior a $4{,}20$ puntos entre el Nivel 5 y el Nivel 4 ($p_5 - p_4$), utilizando las muestras grandes ($n_1 = 50$, $n_2 = 50$). En la **Figura 6** aparecen los intervalos de confianza individuales y para la diferencia de proporciones.

**Tabla 8. Intervalo de confianza para la diferencia de proporciones**

| Medida | Puntuación $\text{rating} \ge 4{,}20$ |
| :--- | :--- |
| **Diferencia de proporciones muestrales** | $0{,}78$ |
| **Intervalo de confianza ($95\%$) para la diferencia de proporciones poblacionales** | $[0{,}66,\; 0{,}90]$ |

![Figura 6. Intervalos de confianza para las proporciones individuales y su diferencia](figuras/figura6_ic_proporciones.png)

### 3.4. Contrastes de hipótesis

En este apartado se presentan los contrastes de hipótesis realizados con un nivel de significación $\alpha = 0{,}05$ aplicando los procedimientos inferenciales habituales.

#### 3.4.1. Contraste de hipótesis sobre la diferencia de medias poblacionales

En la **Tabla 9** se muestran los resultados obtenidos en el contraste de hipótesis planteado sobre la diferencia entre las medias poblacionales de las puntuaciones de los videojuegos del Nivel 5 y del Nivel 4, tanto con muestras grandes como pequeñas.

**Tabla 9. Contraste de hipótesis sobre la diferencia de medias poblacionales**

| Hipótesis nula ($H_0$) | Hipótesis alternativa ($H_A$) | Tamaño muestras | Valor observado del estadístico de contraste | Región de aceptación | $p\text{-valor}$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Media poblacional del Nivel 5 igual que la media poblacional del Nivel 4<br>$H_0: \mu_5 = \mu_4$ | Media poblacional del Nivel 5 mayor que la media poblacional del Nivel 4<br>$H_A: \mu_5 > \mu_4$ | **Muestras grandes**<br>Nivel 5 $= 50$<br>Nivel 4 $= 50$ | $t_o = 10{,}68$ | $(-\infty,\; 1{,}67)$ | $< 0{,}001$ |
| Media poblacional del Nivel 5 igual que la media poblacional del Nivel 4<br>$H_0: \mu_5 = \mu_4$ | Media poblacional del Nivel 5 mayor que la media poblacional del Nivel 4<br>$H_A: \mu_5 > \mu_4$ | **Muestras pequeñas**<br>Nivel 5 $= 25$<br>Nivel 4 $= 25$ | $t_o = 8{,}64$ | $(-\infty,\; 1{,}69)$ | $< 0{,}001$ |

Tanto en muestras grandes como en muestras pequeñas, el cálculo del estadístico $t_o$ se ha realizado asumiendo varianzas poblacionales desiguales (aproximación de Welch con $69{,}22$ y $37{,}67$ grados de libertad respectivamente), de acuerdo con los resultados del test de Levene del apartado 3.2.

#### 3.4.2. Contraste de hipótesis (no paramétrico) sobre las medianas poblacionales

En la **Tabla 10** se muestran los resultados obtenidos en el contraste no paramétrico de Mann-Whitney-Wilcoxon sobre la diferencia entre las medianas poblacionales de los videojuegos del Nivel 5 y del Nivel 4.

**Tabla 10. Contraste de hipótesis sobre la diferencia de medianas poblacionales**

| Hipótesis nula ($H_0$) | Hipótesis alternativa ($H_A$) | Medianas muestrales | Tamaño muestras | Valor observado del estadístico de contraste | Región de aceptación (aprox. Normal) | $p\text{-valor}$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Mediana poblacional del Nivel 5 igual que la mediana poblacional del Nivel 4<br>$H_0: M_5 = M_4$ | Mediana poblacional del Nivel 5 mayor que la mediana poblacional del Nivel 4<br>$H_A: M_5 > M_4$ | $m_5 = 4{,}39\text{ ptos}$<br>$m_4 = 3{,}96\text{ ptos}$ | **Muestras grandes**<br>Nivel 5 $= 50$<br>Nivel 4 $= 50$ | $U_o = 2411{,}5$<br>Como tamaño muestras $> 10$, aprox. Normal:<br>$Z_o = 8{,}01$ | $(-\infty,\; 1{,}64)$ | $< 0{,}001$ |
| Mediana poblacional del Nivel 5 igual que la mediana poblacional del Nivel 4<br>$H_0: M_5 = M_4$ | Mediana poblacional del Nivel 5 mayor que la mediana poblacional del Nivel 4<br>$H_A: M_5 > M_4$ | $m_5 = 4{,}40\text{ ptos}$<br>$m_4 = 4{,}01\text{ ptos}$ | **Muestras pequeñas**<br>Nivel 5 $= 25$<br>Nivel 4 $= 25$ | $U_o = 613{,}5$<br>Como tamaño muestras $> 10$, aprox. Normal:<br>$Z_o = 5{,}84$ | $(-\infty,\; 1{,}64)$ | $< 0{,}001$ |

Tanto en el caso de las muestras grandes ($n = 50$) como en el de las muestras pequeñas ($n = 25$), el tamaño muestral es superior a $10$, por lo que se aplica la aproximación Normal del estadístico de contraste.

#### 3.4.3. Contraste de hipótesis sobre diferencia de proporciones poblacionales

En la **Tabla 11** se muestran los resultados obtenidos utilizando las muestras grandes ($50$ videojuegos del Nivel 5 y $50$ videojuegos del Nivel 4) en el contraste de hipótesis sobre la diferencia de proporciones de títulos con puntuación $\text{rating} \ge 4{,}20$.

**Tabla 11. Contrastes de hipótesis sobre la diferencia de proporciones poblacionales**

| Hipótesis nula ($H_0$) | Hipótesis alternativa ($H_A$) | Valor observado del estadístico de contraste | Región de aceptación | $p\text{-valor}$ |
| :--- | :--- | :--- | :--- | :--- |
| Proporción de juegos con $\text{rating} \ge 4{,}20$ en el Nivel 5 igual que en el Nivel 4<br>$H_0: p_5 = p_4$ | Proporción de juegos con $\text{rating} \ge 4{,}20$ en el Nivel 5 mayor que en el Nivel 4<br>$H_A: p_5 > p_4$ | $Z_o = 7{,}80$ | $(-\infty,\; 1{,}64)$ | $< 0{,}001$ |

---

## 4. Análisis de resultados

En este apartado se realiza la interpretación de los resultados obtenidos a partir de las muestras extraídas del archivo `game_data_new.csv`, resaltando las diferencias entre los videojuegos del **Nivel 5 (Excepcional)** y del **Nivel 4 (Recomendado)** y haciendo referencia a las tablas y figuras del apartado de resultados.

### 4.1. Diferencia de medias poblacionales

En el caso de las muestras grandes ($50$ videojuegos del Nivel 5 y $50$ videojuegos del Nivel 4), se observa que la media muestral del Nivel 5 es de $4{,}38$ puntos frente a $3{,}88$ puntos en el Nivel 4, y no hay solapamiento entre los intervalos de confianza al $95\%$ para la media de ambos grupos ($[4{,}34,\; 4{,}42]$ frente a $[3{,}79,\; 3{,}96]$ puntos, **Tabla 4** y **Figura 4**). Lo mismo ocurre en el caso de las muestras pequeñas ($25$ videojuegos por grupo), donde la media muestral es de $4{,}40$ puntos en el Nivel 5 frente a $3{,}90$ puntos en el Nivel 4 y tampoco existe solapamiento entre sus intervalos de confianza ($[4{,}35,\; 4{,}46]$ frente a $[3{,}80,\; 4{,}01]$ puntos, **Tabla 5** y **Figura 4**).

A partir de los intervalos de confianza para la diferencia de medias (**Tabla 6** y **Figura 5**), con un nivel de confianza del $95\%$, tanto con muestras grandes ($[0{,}41,\; 0{,}60]$ puntos, diferencia muestral de $0{,}51$ puntos) como con muestras pequeñas ($[0{,}38,\; 0{,}62]$ puntos, diferencia muestral de $0{,}50$ puntos), se aprecia una diferencia clara entre la puntuación media poblacional de los dos niveles, ya que los intervalos no incluyen el valor cero y son positivos, siendo mayor la media poblacional de los videojuegos del Nivel 5.

Esto se ratifica mediante el contraste de hipótesis, ya que, como puede verse en la **Tabla 9**, al realizar un contraste de hipótesis sobre la diferencia de medias poblacionales entre el Nivel 5 y el Nivel 4, planteando la hipótesis nula ($H_0$) de que ambas medias son iguales frente a la hipótesis alternativa ($H_A$) de que la media poblacional del Nivel 5 es superior a la del Nivel 4, se ha obtenido un $p\text{-valor} < 0{,}001$ tanto con muestras grandes como con muestras pequeñas, siendo en ambos casos inferior al nivel de significación $0{,}05$. Se obtiene la misma conclusión con la región de aceptación de la hipótesis nula, ya que el valor observado del estadístico de contraste con las muestras grandes ($t_o = 10{,}68$) está fuera de la región de aceptación $(-\infty,\; 1{,}67)$, y el valor observado con las muestras pequeñas ($t_o = 8{,}64$) también está fuera de su región de aceptación $(-\infty,\; 1{,}69)$.

Por lo que se puede concluir que, con una confianza del $95\%$, puede afirmarse que la puntuación media poblacional de los videojuegos del Nivel 5 es superior a la puntuación media de los videojuegos del Nivel 4. En relación con los intervalos de confianza estimados con las muestras grandes, puede afirmarse, con un nivel de confianza del $95\%$, que la media poblacional de las puntuaciones de los videojuegos del Nivel 5 está entre $4{,}34$ y $4{,}42$ puntos, y que la del Nivel 4 está entre $3{,}79$ y $3{,}96$ puntos (**Tabla 4** y **Figura 4**).

### 4.2. Diferencia de medianas poblacionales

En el caso de las muestras grandes ($50$ videojuegos por grupo), se observa que la mediana muestral del Nivel 5 es de $4{,}39$ puntos frente a $3{,}96$ puntos en el Nivel 4 (**Tabla 10**); mientras que con las muestras pequeñas de tamaño $25$, la mediana muestral del Nivel 5 es de $4{,}40$ puntos frente a $4{,}01$ puntos en el Nivel 4. A partir de estos valores parece que existe una diferencia significativa entre las medianas poblacionales de ambos grupos, lo cual resulta especialmente relevante dado que en el apartado 3.1 (**Tabla 2** y **Figura 2**) se detectó asimetría y falta de normalidad en la muestra pequeña del Nivel 4 ($p = 0{,}0197$).

Al realizar el contraste no paramétrico de la suma de rangos de Mann-Whitney-Wilcoxon sobre la diferencia de medianas poblacionales entre el Nivel 5 y el Nivel 4, planteando la hipótesis nula ($H_0$) de que ambas medianas son iguales frente a la hipótesis alternativa ($H_A$) de que la mediana poblacional del Nivel 5 es mayor que la del Nivel 4, se ha obtenido un $p\text{-valor} < 0{,}001$ tanto con muestras grandes como con muestras pequeñas (**Tabla 10**), siendo inferior al nivel de significación $0{,}05$, por lo que no se acepta la hipótesis nula de igualdad de medianas y se acepta que la mediana del Nivel 5 es superior a la del Nivel 4.

Se obtiene la misma conclusión con la región de aceptación de la hipótesis nula, ya que el valor observado del estadístico de contraste bajo la aproximación Normal, tanto con las muestras grandes ($Z_o = 8{,}01$, a partir de $U_o = 2411{,}5$) como con las muestras pequeñas ($Z_o = 5{,}84$, a partir de $U_o = 613{,}5$), está fuera de la región de aceptación $(-\infty,\; 1{,}64)$. Como conclusión, se puede afirmar, con una confianza del $95\%$, que la puntuación mediana poblacional de los videojuegos del Nivel 5 es superior a la puntuación mediana de los videojuegos del Nivel 4.

### 4.3. Diferencia de proporciones poblacionales

En relación con la proporción de videojuegos que alcanzan una puntuación igual o superior a $4{,}20$ puntos ($\text{rating} \ge 4{,}20$) en las muestras grandes se observa una proporción muestral del $0{,}88$ ($88\%$) en el Nivel 5 frente a $0{,}10$ ($10\%$) en el Nivel 4 (**Tabla 7**), sin solapamiento entre sus intervalos de confianza al $95\%$ ($[0{,}79,\; 0{,}97]$ frente a $[0{,}02,\; 0{,}18]$, **Tabla 7** y **Figura 6**).

Para comprobar si la diferencia entre ambas proporciones es estadísticamente significativa, se ha calculado el intervalo de confianza al $95\%$ para la diferencia de proporciones $p_5 - p_4$, verificándose que el valor $0$ no está incluido en el intervalo ($[0{,}66,\; 0{,}90]$, con una diferencia muestral de $0{,}78$, **Tabla 8** y **Figura 6**) y que la diferencia es siempre positiva, por lo que la diferencia sí es significativa.

Asimismo, al realizar el contraste de hipótesis sobre la diferencia de proporciones (**Tabla 11**), planteando la hipótesis nula ($H_0$) de que ambas proporciones son iguales frente a la hipótesis alternativa ($H_A$) de que la proporción de videojuegos con $\text{rating} \ge 4{,}20$ en el Nivel 5 es mayor que en el Nivel 4, se ha obtenido un $p\text{-valor} < 0{,}001$ (inferior al nivel de significación $0{,}05$) y un valor observado $Z_o = 7{,}80$ fuera de la región de aceptación $(-\infty,\; 1{,}64)$. Por tanto, se puede afirmar, con un nivel de confianza del $95\%$, que la proporción poblacional de videojuegos con puntuación igual o superior a $4{,}20$ puntos es mayor en el Nivel 5 que en el Nivel 4.

En relación con los intervalos de confianza, puede afirmarse, con un nivel de confianza del $95\%$, que el porcentaje de videojuegos con puntuación igual o superior a $4{,}20$ puntos en el Nivel 5 está entre el $79\%$ y el $97\%$, mientras que en el Nivel 4 está entre el $2\%$ y el $18\%$ (**Tabla 7** y **Figura 6**).

---

## 5. Conclusiones

A partir del análisis de los resultados obtenidos, puede concluirse que existe una diferencia significativa entre las puntuaciones de los videojuegos del **Nivel 5 (Excepcional)** y del **Nivel 4 (Recomendado)**, siendo superiores las puntuaciones de los videojuegos del Nivel 5, ya que se ha comprobado que existen evidencias significativas para afirmar que la media y la mediana de las puntuaciones de los videojuegos del Nivel 5 son superiores a la media y la mediana de los del Nivel 4. Asimismo, se comprueba que hay evidencias de que la proporción de videojuegos que alcanzan una puntuación igual o superior a $4{,}20$ puntos es mayor en el Nivel 5 que en el Nivel 4, lo cual es coherente con el hecho de que las valoraciones en este nivel se concentren en los valores más altos de la escala.

Por tanto, se han podido demostrar las tres hipótesis planteadas sobre la existencia de diferencias significativas entre ambas poblaciones: la hipótesis sobre la diferencia entre las puntuaciones medias, la hipótesis sobre la diferencia entre las puntuaciones medianas y la hipótesis sobre la diferencia entre las proporciones de videojuegos con puntuación igual o superior a $4{,}20$ puntos.

---

## 6. Actividad extra y enlace al CSV

* **Dataset en Kaggle:** [Video Games Data (`game_data_new.csv`)](https://www.kaggle.com/datasets/sakibimtiaz/video-games-data?select=game_data_new.csv)

---

## 7. Referencias

* Baron, M. (2014). *Probability and Statistics for Computer Scientists* (2.ª ed.). CRC Press.
* R Core Team. (2025). *R: A Language and Environment for Statistical Computing*. R Foundation for Statistical Computing.