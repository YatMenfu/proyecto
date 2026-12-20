# Educación en zonas rurales

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Equipo:** Yatziri Mendoza Fuentes

---

## ¿En qué medida vivir en una localidad rural se asocia con la probabilidad de cursar estudios de nivel superior en jóvenes de entre 18 y 24 años en México, en comparación con una localidad urbana?

## Datos

| | |
|---|---|
| Fuente | Encuesta Nacional de Ingresos y Gastos de los Hogares, ENIGH 2024, https://www.inegi.org.mx/programas/enigh/nc/2024/?utm_source=chatgpt.com#Microdatos |
| Archivo | `datos/ENIGH_2024.csv` |
| Unidad de observación | Jóvenes de entre 18 y 24 años residentes en México |
| N | 16130 |
| Periodo | 21 de agosto al 28 de noviembre de 2024 |

| Variable | Significado | Unidades |
|---|---|---|
| educacion_superior (Y) | Cursa educación superior | 1=si y 0=no(Binaria) |
| rural (X) | Lugar donde reside es rural | 1=si y 0=no (Binaria) |
| edad | Edad del individuo | Años (Conteo) |
| mujer | Es mujer | 1=si y 0=no (Binaria) |
| escolaridad_madre | Nivel educativo de la madre | 	Nivel educativo(Categoría con orden) |
| escolaridad_padre | Nivel educativo del padre | 	Nivel educativo(Categoría con orden) |
| est_socio | Nivel socioeconómica del hogar | Bajo, medio bajo, medio alto y alto(Categoría con orden) |
| ing_cor |	Ingreso corriente trimestral del hogar | Pesos mexicanos(Continua) | 
| entidad | Entidad federativa en la que reside el individuo | Códigos del 1 al 32(Categoría sin orden) |

Si los datos no se pueden versionar por tamaño o licencia, `codigo/descargar_datos.py`
debe obtenerlos y el README debe decir cómo.

## Modelo y estimador

Primero definamos:

$$
\begin{aligned}
Z_i ={}& \beta_0 + \beta_1 Rural_i + \beta_2 Edad_i \\
&+ \beta_3 Mujer_i + \boldsymbol{\beta}_4' EscMadre_i \\
&+ \boldsymbol{\beta}_5' EscPadre_i + \boldsymbol{\beta}_6' Estrato_i \\
&+ \beta_7 Ingreso_i + \delta_{e(i)}
\end{aligned}
$$

Se utiliza un modelo Probit estimado mediante máxima verosimilitud debido a que la variable dependiente es binaria: toma el valor de uno si el joven cursa estudios de educación superior y cero en caso contrario.

Se selecciona Probit frente al Modelo de Probabilidad Lineal estimado por Mínimos Cuadrados Ordinarios, debido a que permite obtener probabilidades dentro del intervalo de cero a uno y efectos marginales que varían según las características de cada individuo.La interpretación causal del resultado requiere que, una vez consideradas la edad, el sexo, la escolaridad de ambos padres y las características socioeconómicas y geográficas previas, no existan factores no observados que influyan simultáneamente en la residencia rural y en la probabilidad de cursar educación superior.

Este supuesto podría incumplirse por la migración educativa, las aspiraciones académicas o el apoyo familiar no observado. Debido a que la ENIGH 2024 contiene datos de corte transversal y no se dispone de una variable instrumental válida, los resultados se interpretan como asociaciones estadísticas ajustadas y no como efectos causales.

Los errores estándar se agrupan a nivel de Unidad Primaria de Muestreo (UPM), debido a que la residencia rural es constante dentro de cada conglomerado y los individuos pertenecientes a una misma UPM pueden compartir características económicas, sociales y educativas que generan correlación entre sus términos de error.
Se utilizan errores estándar robustos agrupados a nivel de Unidad Primaria de Muestreo (UPM), debido a que la residencia rural es constante dentro de cada conglomerado y los individuos que pertenecen a una misma UPM pueden compartir condiciones económicas, sociales y educativas. La agrupación permite considerar la posible correlación entre sus términos de error y realizar una inferencia estadística más adecuada que la obtenida mediante errores estándar clásicos.

Se reporta AME en lugar de MEM porque permite considerar las características de cada uno de los individuos de la muestra, en vez de evaluar el efecto sobre un individuo hipotético con características promedio.

> [La ecuación. Qué estimador y por qué. A qué nivel se agrupan los errores estándar
> y por qué a ése. Si el modelo es no lineal, qué efecto marginal se reporta —AME o
> MEM— y por qué.]

## Estrategia de identificación

Para que la relación estimada entre residir en una localidad rural y la probabilidad de cursar estudios de educación superior pueda interpretarse como un efecto causal en jóvenes de 18 a 24 años en México, necesitamos que se cumpla que al controlar las variables por edad, sexo, escolaridad de los padres, condición socioeconómica y región geográfica, no existen otros factores que influyan simultáneamente en el lugar de residencia y en la decisión de cursar la universidad. 
La razón para creer que este supuesto podría cumplirse es que las variables de control permiten reducir las diferencias observables entre los jóvenes de localidades rurales y urbanas. Sin embargo, podría incumplirse debido a factores no observados, como las aspiraciones académicas, el apoyo familiar o la migración de jóvenes para continuar sus estudios. Esto es muy importante porque la encuesta de ENIGH 2024 registra el lugar de residencia actual y no el lugar donde vivían los jóvenes antes de ingresar a la universidad.
Se espera encontrar una relación negativa entre vivir en una zona rural y la probabilidad de cursar estudios de nivel superior debido a que en las zonas rurales hay mayor número de carencias económicas, tecnológicas y baja oferta educativa local.

## Resultados principales

1. Los jóvenes que viven en localidades rurales tienen una probabilidad 5.15 puntos porcentuales menor de cursar educación de nivel superior respecto a quienes viven en zonas urbanas con margen de error de 1.92 puntos porcentuales.

2. Las mujeres presentan una mayor probabilidad de 7.73 puntos porcentuales de cursar educación superior en comparación con los hombres con margen de error de 1.33 puntos porcentuales.



## Verificación

Se realizó un contraste con los resultados publicados por Lara y Li Ng (2026), en su investigación *Desigualdades educativas en México: Inequidades y rezago educativo*, en la cual se utiliza un modelo Probit con datos de la ENIGH 2024.

En esta investigación mide haber completado por lo menos el primer año de educación universitaria o profesional entre la población de 
22 a 24 años en el caso del primer año de universidad, se concluye que esta población tiene entre 9 y 14 pp menos de probabilidad de concluir al menos el primer año de estudios superiores con respecto a quienes habitan en zonas urbanas. 

Los autores encuentran que residir en una localidad rural se asocia con una probabilidad de 13.59% puntos porcentuales menor de haber concluido el primer año de educación superior. En nuestra investigación se obtuvo un efecto marginal promedio de −5.15 puntos porcentuales sobre la probabilidad de cursar educación superior, presentando una diferencia de 8.44 puntos porcentuales respecto a la estimación publicada.

Ambas investigaciones coinciden en el signo negativo de la residencia rural. Las diferencias en magnitud pueden relacionarse con el rango de edad que en el de nosotros es de 18 a 24 años y en esta investigación es de 22 a 24 años, las variables de control que por ejemplo en esta investigación toman en cuenta hablantes de una lengua indígena y si el hogar es receptor de remesas,a diferencia e la nuestra, que no las toma en cuenta, la definición de la variable dependiente y el método de cálculo de los efectos marginales.

De esta manera, los resultados obtenidos son consistentes con la evidencia empírica publicada sobre las desigualdades educativas entre localidades rurales y urbanas en México.

> [Cuál de las tres se hizo, y su resultado:
>  - contraste contra un número publicado: [cuál, qué tan cerca quedó]
>  - dos implementaciones independientes que coinciden: [cuáles, a qué tolerancia]
>  - identidad matemática comprobada: [cuál, qué valor dio]
>
> Este apartado es obligatorio.]

## Cómo reproducir

```bash
git clone [url]
cd [carpeta]
pip install -r requirements.txt
```

Después, ejecutar en este orden:

1. `codigo/[cuaderno_1].ipynb` — [qué hace, qué produce]
2. `codigo/[cuaderno_2].ipynb` — [qué hace, qué produce]

Los cuadros y figuras se escriben en `resultados/`.

**Semilla aleatoria:** [número]. **Tiempo de ejecución:** [aproximado].

## Declaración del uso de inteligencia artificial

Se usó para mejorar la redacción, comprobar que las unidades estaban correctas, con su ayuda se buscó el archivo para verificar y elegí cuál era el más cercano a mi proyecto y utilizaba daos parecidos pero contrastantes, creación de la referencia en formato APA, en la parte del código se usó para agregar los documentos tipo CSV y especificar los errores robustos.

Toda referencia bibliográfica fue verificada contra la fuente real y todo dato númerico proviene de los datos iniciales de las encuestas, el código o de la investigación de verificación.
> [En qué se usó: escribir código, depurar, redactar, buscar referencias, ninguna.
>
> Confirmación de que toda referencia bibliográfica fue verificada contra la fuente
> real, y que ningún resultado numérico proviene de un modelo generativo.]

Lista de verificación de `05_Reproducibilidad/lista_de_verificacion.md`: **recorrida y
adjunta**.

## Contribuciones

| Integrante | Qué hizo |
|---|---|
| Yatziri Mendoza Fuentes | Todo |

## Referencias

> Encuesta Nacional sobre Acceso y Permanencia en la Educación (ENAPE) 2021
https://www.inegi.org.mx/programas/enape/2021/#microdatos

> Encuesta Nacional de Ingresos y Gastos de los Hogares (ENIGH) 2024
https://www.inegi.org.mx/programas/enigh/nc/2024/#datos_abiertos

> Lara, M., & Li Ng, J. J. (2026). Desigualdades educativas en México: Inequidades y rezago educativo. BBVA Research. https://www.bbvaresearch.com/wp-content/uploads/2026/05/2026-05-27-Desigualdades-educativas-en-Mexico.pdf
