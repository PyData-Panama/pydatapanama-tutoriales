# Detectar observaciones ausentes y antiguas con pandas

**Objetivo.** Usar una unión izquierda y fechas UTC para comprobar si cada componente de un catálogo tiene una observación reciente.

**Autor.** Marco Melega, @meleganza, Melega Ecosystem, AMAAR ONE LTD.

**Fecha.** Diciembre de 2026.

**Requisitos.** Python 3, pandas y nociones básicas de DataFrame. Los datos son ficticios y se crean en memoria.

## Ejercicio

Un catálogo enumera tres componentes. La fuente de estado solo trae observaciones para dos. Conservá el catálogo completo para evitar que una unión interna oculte el componente ausente. El umbral de diez minutos es una regla ficticia del ejercicio.

Ejecutá el [notebook](notebooks/observaciones.ipynb) para ver el ejercicio completo.


La categoría indica qué evidencia recibió el consumidor. Para anticipar problemas de calidad, agregá una segunda fila para `estado` y observá cómo `validate` detecta la llave duplicada. En un flujo real, definí primero cómo elegir la última observación y cómo tratar relojes desalineados antes de consolidar filas.

## Referencias

- [Plantilla educativa de PyData Panamá](https://github.com/PyData-Panama/pydatapanama-tutoriales/tree/main/02_Pandas/template-pandas)
- [Guía de uniones en pandas](https://pandas.pydata.org/docs/user_guide/merging.html)
