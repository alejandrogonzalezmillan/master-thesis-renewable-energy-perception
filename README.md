# Master's Thesis — Individual and Regional Factors in the Perception of the Underuse of Renewable Energy in Spain

Trabajo Fin de Máster (TFM) presentado en el **Máster Universitario en Modelización y Análisis de Datos Económicos (MUMADE)** de la Universidad de Castilla-La Mancha. Investigación econométrica sobre los condicionantes individuales y territoriales que explican la percepción ciudadana del bajo despliegue renovable en España, utilizando modelos de respuesta ordenada con estructura multinivel.

**Calificación: 9,5/10** · **Defensa: 27 de junio de 2025**

**Stack:** STATA · FECYT (Encuesta de Percepción Social de la Ciencia y la Tecnología) 2022

---

## TL;DR

La investigación parte de una pregunta concreta de política pública: si España aspira a liderar la transición energética, ¿qué factores explican que la ciudadanía perciba un uso insuficiente de las energías renovables? La hipótesis es que la percepción no depende solo de variables individuales (interés por la ciencia, ideología, apoyo a las renovables) sino también de variables territoriales (gasto autonómico en I+D, estructura económica regional).

Para contrastarla empíricamente, se utilizan datos de la **Encuesta de Percepción Social de la Ciencia y la Tecnología (FECYT, 2022)** y se estiman dos modelos:

1. **Logit ordenado simple** sobre la variable dependiente "percepción del uso de energías renovables" (5 categorías ordinales).
2. **Logit ordenado multinivel jerárquico** con efectos aleatorios a nivel de Comunidad Autónoma, controlando por el supuesto de líneas paralelas (Brant test) y calculando efectos marginales por categoría.

**Hallazgos principales:**

- A nivel **individual**, el interés por la ciencia, el apoyo declarado a las renovables y la percepción de escasez energética son predictores robustos de cómo se valora el despliegue renovable.
- A nivel **regional**, el **gasto autonómico en I+D** resulta el factor estructural más relevante, lo que sugiere que las políticas territoriales de innovación afectan no solo al despliegue sino a la percepción social del mismo.
- La inclusión del nivel jerárquico autonómico mejora significativamente el ajuste respecto al modelo simple, validando la importancia metodológica de tratar la varianza territorial de forma explícita.

---

## Resumen (oficial)

> Este trabajo analiza los factores individuales y regionales que influyen en la percepción ciudadana sobre el bajo uso de energías renovables en España. Utilizando datos de la encuesta FECYT (2022), se estiman modelos logit ordenado y logit ordenado multinivel. Se identifican asociaciones significativas con el interés por la ciencia, el apoyo a las renovables y la percepción de escasez energética. A nivel regional, el gasto en I+D resulta relevante. Los resultados reflejan la importancia de las diferencias territoriales en la percepción social de la transición energética.

---

## Estructura del trabajo

```
1. Introducción ............................................. p. 4
2. Objetivo .................................................. p. 7
3. Metodología ............................................... p. 8
   3.1 Variable dependiente
   3.2 Variables explicativas individuales
   3.3 Variables explicativas regionales
4. Desarrollo ................................................ p. 13
   4.1 Regresión logit ordenado
   4.2 Supuesto de líneas paralelas
   4.3 Modelo de regresión multinivel logit ordenado
   4.4 Efectos marginales
5. Conclusiones .............................................. p. 28
6. Bibliografía .............................................. p. 30
```

Extensión: 7.896 palabras (excluyendo bibliografía y anexos).

---

## Datos

**Encuesta de Percepción Social de la Ciencia y la Tecnología (FECYT, 2022)**

Fuente oficial de la Fundación Española para la Ciencia y la Tecnología, dependiente del Ministerio de Ciencia, Innovación y Universidades. Se realiza con periodicidad bienal y recoge actitudes, percepciones y conocimiento científico-tecnológico de la población española mayor de 15 años, con desagregación por Comunidad Autónoma.

Para el componente regional del modelo multinivel se incorporan variables de fuentes complementarias (INE, Eurostat) sobre gasto autonómico en I+D y estructura económica.

---

## Metodología

### Modelo logit ordenado

Especificación adecuada para variables dependientes ordinales (escala Likert de 5 categorías sobre el grado de uso de energías renovables percibido). Se estima por máxima verosimilitud y se interpretan los coeficientes vía odds-ratios proporcionales.

### Test de líneas paralelas (Brant)

Antes de aceptar el modelo logit ordenado simple, se contrasta el supuesto de líneas paralelas (proportional odds assumption) que asume coeficientes constantes a través de los puntos de corte. La violación parcial de este supuesto motiva la transición al modelo multinivel y la presentación de efectos marginales por categoría.

### Modelo logit ordenado multinivel jerárquico

Extensión del modelo simple incorporando efectos aleatorios a nivel de Comunidad Autónoma (n = 17 + ciudades autónomas). Permite descomponer la varianza en componente individual y componente territorial, identificando qué proporción de la heterogeneidad en la percepción se explica por características regionales no observadas a nivel individual.

### Efectos marginales

Cálculo de los efectos marginales medios (AME) por categoría de la variable dependiente, lo que permite traducir los coeficientes log-odds a probabilidades interpretables ("un aumento de una desviación típica en X aumenta en Y puntos porcentuales la probabilidad de percibir el uso renovable como muy bajo").

---

## Implicaciones de política pública

El trabajo sugiere tres palancas que la administración debería considerar para acelerar la transición energética desde el lado de la aceptación social:

1. **Inversión sostenida en I+D autonómico**, especialmente en regiones con menor percepción favorable al despliegue renovable, dado que actúa como predictor estructural significativo.
2. **Programas de divulgación científica** orientados a aumentar el interés por la ciencia, identificado como predictor individual robusto.
3. **Comunicación territorial diferenciada**, reconociendo que la percepción social de la transición energética no es homogénea en España y que las políticas uniformes pueden ser subóptimas.

---

## Cómo acceder al documento completo

El PDF del trabajo está disponible en este repositorio: [Factores_individuales_y_territoriales_TFM.pdf](Factores_individuales_y_territoriales_TFM.pdf)

---

## Limitaciones reconocidas

- **Datos transversales**: la encuesta FECYT 2022 es de corte transversal, lo que limita la inferencia causal a asociaciones condicionales. Una extensión natural sería un panel multi-ola que aprovechase la periodicidad bienal.
- **Variable dependiente perceptual**: la percepción del uso renovable no es equivalente al uso real. Trabajos posteriores podrían contrastar la brecha percepción–realidad cruzando con datos de Red Eléctrica Española.
- **Heterogeneidad intra-autonómica**: el nivel jerárquico se restringe a Comunidad Autónoma; un nivel adicional (provincia o municipio) podría capturar variaciones intra-regionales relevantes.

---

## Tutor

**María Jesús Ruiz Fuensanta** — Profesora del Departamento de Economía Política y Hacienda Pública, Estadística Económica y Empresarial y Política Económica, Universidad de Castilla-La Mancha.

---

## Autor

**Alejandro González Millán**
Graduado en Economía (Universidad de Granada) · Máster Universitario en Modelización y Análisis de Datos Económicos (Universidad de Castilla-La Mancha)

[LinkedIn](https://linkedin.com/in/alejandrogonzalezmillan) · [GitHub](https://github.com/alejandrogonzalezmillan)