# Convenciones Python

> Fuente: [`.github/instructions/python.instructions.md`](https://github.com/mikeroguez/continuum/blob/main/.github/instructions/python.instructions.md)

Instrucción por ruta aplicada a `**/*.py`:

> Los cambios en Python deben preservar el runtime de Continuum basado únicamente en la biblioteca estándar. Mantén la implementación reflejada en `template/tools/_continuum/` alineada con la implementación de la raíz cuando el cambio afecte al CLI. Agrega o actualiza cobertura `unittest` bajo `tests/` y ejecuta el comando de prueba documentado.

## Puntos clave

- **Sin dependencias externas**: el CLI de Continuum (`tools/continuum`) corre solo con la biblioteca estándar de Python 3.
- **Paridad raíz/`template/`**: cualquier cambio en `tools/_continuum/` que afecte comportamiento del CLI debe reflejarse también en `template/tools/_continuum/`.
- **Cobertura de pruebas obligatoria**: `tests/` usa `unittest` — ver [[Guía de Contribución]] para el comando exacto (`python3 -m unittest`).

## Ver también

- [[Guía de Contribución]]
- [[Convenciones de Documentación]]
