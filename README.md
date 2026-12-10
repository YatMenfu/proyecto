# Educación en zonas rurales

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Equipo:** Yatziri Mendoza Fuentes

---

## ¿En qué medida vivir en una localidad rural se asocia con la probabilidad de cursar estudios de nivel superior en jóvenes de entre 18 y 24 años en México, en comparación con una localidad urbana?

El residir en una localidad rural disminuye la probabilidad de cursar estudios de educación superior en jóvenes de 18 a 24 años en México, será válido como efecto causal si, al controlar las variables por edad, sexo, escolaridad de los padres, condición socioeconómica y región geográfica, no existen otros factores que influyan simultáneamente en el lugar de residencia y en la decisión de cursar la universidad. La razón para creer que este supuesto podría cumplirse es que estas variables permiten comparar a jóvenes rurales y urbanos con características similares. Sin embargo, podría fallar si existen factores no observados, como las aspiraciones académicas o el apoyo familiar, o si los jóvenes se convierten en foráneos para continuar sus estudios universitarios.
Para que la relación estimada entre residir en una localidad rural y la probabilidad de cursar estudios de educación superior pueda interpretarse como un efecto causal en jóvenes de 18 a 24 años en México, necesitamos que se cumple que al controlar las variables por edad, sexo, escolaridad de los padres, condición socioeconómica y región geográfica, no existen otros factores que influyan simultáneamente en el lugar de residencia y en la decisión de cursar la universidad. 
La razón para creer que este supuesto podría cumplirse es que las variables de control permiten reducir las diferencias observables entre los jóvenes de localidades rurales y urbanas. Sin embargo, podría incumplirse debido a factores no observados, como las aspiraciones académicas, el apoyo familiar o la migración de jóvenes para continuar sus estudios. Esto es muy importante porque la encuesta de ENIGH 2024 registra el lugar de residencia actual y no el lugar donde vivían los jóvenes antes de ingresar a la universidad.
Se espera encontrar una relación negativa entre vivir en una zona rural y la probabilidad de cursar estudios de nivel superior.

## Datos

| | |
|---|---|
| Fuente | Encuesta Nacional de Ingresos y Gastos de los Hogares, ENIGH 2024, https://www.inegi.org.mx/programas/enigh/nc/2024/?utm_source=chatgpt.com#Microdatos |
| Archivo | `datos/ENIGH_2024.csv` |
| Unidad de observación | Jóvenes de entre 18 y 24 años residentes en México |
| N | 34318 |
| Periodo | 21 de agosto al 28 de noviembre de 2024 |

| Variable | Significado | Unidades |
|---|---|---|
| Variable dependiente (Y) | 1 si el joven cursa estudios de educación superior y 0 en caso contrario. | Binaria |
| Variable de interés (X) | 1 si reside en una localidad rural y 0 si reside en una localidad urbana. | Binaria |
| Edad | Edad del individuo. | Años (Conteo) |
| Sexo | Sexo del individuo. | Categoría sin orden |
| Escolaridad padres | Nivel educativo de los padres. | Categoría con orden |
| Estado socioeconómico | Condición socioeconómica del hogar. | Categoría con orden |
| Entidad | Región en la que reside el individuo. | Categoría sin orden |

Si los datos no se pueden versionar por tamaño o licencia, `codigo/descargar_datos.py`
debe obtenerlos y el README debe decir cómo.

## Modelo y estimador

Probabilidad de asistir = función de zona rural y controles del hogar
> [La ecuación. Qué estimador y por qué. A qué nivel se agrupan los errores estándar
> y por qué a ése. Si el modelo es no lineal, qué efecto marginal se reporta —AME o
> MEM— y por qué.]

## Estrategia de identificación

> [El supuesto que hace creíble la interpretación causal, enunciado de manera que se
> pueda discutir. Qué lo pondría en duda. Qué evidencia se ofrece a su favor.
>
> Si el trabajo es descriptivo, decirlo aquí explícitamente y evitar lenguaje causal
> en el resto del documento. Un trabajo descriptivo honesto vale más que uno causal
> sin identificación.]

## Resultados principales

> [Dos o tres afirmaciones empíricas, cada una con su magnitud, sus unidades y su
> margen de error. No una tabla de regresión sin traducir.]

## Verificación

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

> [En qué se usó: escribir código, depurar, redactar, buscar referencias, ninguna.
>
> Confirmación de que toda referencia bibliográfica fue verificada contra la fuente
> real, y que ningún resultado numérico proviene de un modelo generativo.]

Lista de verificación de `05_Reproducibilidad/lista_de_verificacion.md`: **recorrida y
adjunta**.

## Contribuciones

| Integrante | Qué hizo |
|---|---|
| [nombre 1] | [p. ej., limpieza de datos, estimación principal, verificación] |
| [nombre 2] | |
| [nombre 3] | |

## Referencias

> [Sólo las que se consultaron de verdad. Cada una verificada contra la fuente.]
