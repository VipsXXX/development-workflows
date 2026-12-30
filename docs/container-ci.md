# Reusable Container CI

Workflow: `.github/workflows/container-ci.yml`

## Que hace

Construye una imagen Docker desde el repositorio consumidor y la valida usando uno de tres modos:

- `build`: solo construye la imagen.
- `http`: construye la imagen, la inicia, espera a que responda un endpoint HTTP y comprueba el endpoint.
- `command`: construye la imagen y la ejecuta con los argumentos indicados.

El workflow se declara con `workflow_call`, por lo que se usa como workflow reutilizable desde otro workflow de GitHub Actions.

## Entradas esperadas

Todas las entradas son opcionales.

| Entrada | Tipo | Obligatoria | Valor por defecto | Restricciones / descripcion |
|---|---|---:|---|---|
| `dockerfile` | `string` | No | `"Dockerfile"` | Ruta al Dockerfile. Debe existir como archivo en el repositorio. |
| `context` | `string` | No | `"."` | Contexto de build Docker. Debe existir como directorio. |
| `image-name` | `string` | No | `"container-ci-test"` | Nombre temporal usado para etiquetar la imagen local. Se etiqueta como `<image-name>:ci`. |
| `validation-mode` | `string` | No | `"build"` | Debe ser exactamente `build`, `http` o `command`. |
| `container-port` | `number` | No | `8000` | Puerto interno del contenedor usado en modo `http`. Debe estar entre 1 y 65535. |
| `health-path` | `string` | No | `"/health"` | Endpoint HTTP usado en modo `http`. Debe comenzar por `/`. |
| `health-timeout` | `number` | No | `60` | Tiempo maximo de espera HTTP, en segundos. Debe estar entre 1 y 600. |
| `test-command` | `string` | No | `"--help"` | Argumentos enviados al contenedor en modo `command`. Se separan por espacios mediante `read -a`. |

El workflow no declara secretos adicionales.

## Comportamiento por modo

### `build`

Construye la imagen con:

```bash
docker build -f "$DOCKERFILE" -t "$IMAGE_NAME:ci" "$BUILD_CONTEXT"
```

No inicia el contenedor.

### `http`

1. Construye la imagen.
2. Inicia el contenedor con:
   - nombre `container-ci-test`
   - puerto host `127.0.0.1:18080`
   - puerto contenedor `container-port`
3. Consulta `http://127.0.0.1:18080<health-path>` hasta que responde correctamente.
4. Usa `health-timeout` como limite de espera.
5. Si el contenedor se detiene, registra el error.
6. Siempre muestra logs y elimina el contenedor.

El endpoint debe responder con un estado HTTP considerado exitoso por `curl --fail`.

### `command`

Construye la imagen y ejecuta:

```bash
docker run --rm "$IMAGE_NAME:ci" "${ARGS[@]}"
```

`test-command` se interpreta como una lista de argumentos separada por espacios. Las comillas dentro del string no se preservan como argumentos complejos porque el workflow usa `read -r -a`.

## Validaciones

Antes de construir:

- `validation-mode` debe ser `build`, `http` o `command`.
- `dockerfile` debe existir.
- `context` debe existir como directorio.
- `health-timeout` debe ser un entero entre 1 y 600.
- `container-port` debe ser un entero entre 1 y 65535.
- `health-path` debe comenzar por `/`.

Las validaciones de puerto, timeout y health path se ejecutan incluso si el modo seleccionado no es `http`.

## Permisos

El workflow solicita:

```yaml
permissions:
  contents: read
```

El caller necesita permitir lectura de contenidos para hacer checkout.

## Ejemplo de implementacion HTTP

Crear `.github/workflows/container-ci.yml` en el repositorio consumidor:

```yaml
name: Container CI

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  container-ci:
    uses: VipsXXX/development-workflows/.github/workflows/container-ci.yml@main
    with:
      dockerfile: "Dockerfile"
      context: "."
      image-name: "my-service-ci"
      validation-mode: "http"
      container-port: 8000
      health-path: "/health"
      health-timeout: 60
```

## Ejemplo de implementacion por comando

```yaml
jobs:
  container-ci:
    uses: VipsXXX/development-workflows/.github/workflows/container-ci.yml@main
    with:
      dockerfile: "docker/Dockerfile"
      context: "."
      image-name: "my-cli-ci"
      validation-mode: "command"
      test-command: "--help"
```

El contenedor debe aceptar los argumentos indicados y terminar con codigo cero.

## Resultado

- `build`: termina correctamente si `docker build` termina con codigo cero.
- `http`: termina correctamente si el endpoint responde antes del timeout.
- `command`: termina correctamente si `docker run` termina con codigo cero.

El contenedor HTTP se elimina siempre, incluso si la validacion falla.
