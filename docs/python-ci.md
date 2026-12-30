# Reusable Python CI

Workflow: `.github/workflows/python-ci.yml`

## Que hace

Ejecuta una comprobacion de calidad para un proyecto Python en Ubuntu:

1. Hace checkout del repositorio.
2. Instala la version de Python indicada.
3. Instala las dependencias desde un archivo requirements.
4. Ejecuta `ruff check .`.
5. Ejecuta `ruff format --check .`.
6. Ejecuta los tests con `python -m pytest -v`.

El workflow se declara con `workflow_call`, por lo que se usa como workflow reutilizable desde otro workflow de GitHub Actions.

## Entradas esperadas

Todas las entradas son opcionales.

| Entrada | Tipo | Obligatoria | Valor por defecto | Descripcion |
|---|---|---:|---|---|
| `python-version` | `string` | No | `"3.11"` | Version de Python instalada por `actions/setup-python`. Puede ser una version exacta, por ejemplo `"3.12.8"`, o una version compatible con setup-python, por ejemplo `"3.12"`. |
| `requirements-file` | `string` | No | `"requirements-dev.txt"` | Ruta del archivo requirements usado por `python -m pip install -r`. Debe existir en el repositorio llamado por el workflow. |

El workflow no declara secretos adicionales.

## Requisitos del proyecto

- El archivo requirements debe contener las dependencias necesarias.
- `ruff` debe estar disponible en el archivo requirements o en otra dependencia instalada.
- `pytest` debe estar disponible en el archivo requirements.
- Los tests deben poder ejecutarse desde la raiz del repositorio con `python -m pytest -v`.
- El codigo debe estar en la raiz o en rutas que `ruff check .` y `ruff format --check .` puedan analizar.

Si el archivo requirements no existe, la instalacion falla. Si Ruff o pytest no estan instalados, los pasos correspondientes fallan.

## Permisos

El workflow solicita:

```yaml
permissions:
  contents: read
```

El workflow caller debe permitir al menos lectura de contenidos. Para un workflow reutilizable, el caller puede conceder permisos iguales o menos restrictivos que los solicitados por el workflow llamado.

## Ejemplo de implementacion

Crear `.github/workflows/ci.yml` en el repositorio consumidor:

```yaml
name: CI

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  python-ci:
    uses: VipsXXX/development-workflows/.github/workflows/python-ci.yml@main
    with:
      python-version: "3.12"
      requirements-file: "requirements-dev.txt"
```

Si el proyecto usa otro archivo requirements:

```yaml
jobs:
  python-ci:
    uses: VipsXXX/development-workflows/.github/workflows/python-ci.yml@main
    with:
      python-version: "3.11"
      requirements-file: "requirements/requirements-dev.txt"
```

El archivo requirements debe incluir, como minimo, herramientas usadas por el workflow:

```text
ruff
pytest
```

Tambien puede incluir otras dependencias del proyecto.

## Resultado

El job termina correctamente cuando:

- La instalacion de dependencias finaliza.
- `ruff check .` no encuentra errores.
- `ruff format --check .` confirma que los archivos estan formateados.
- `pytest` termina con codigo cero.

Un error en cualquiera de esos pasos provoca que el workflow reusable falle.
