# Reusable Container CD

Workflow: `.github/workflows/container-cd.yml`

## Que hace

Construye una imagen contenedor, la publica en GitHub Container Registry (`ghcr.io`) y genera tags segun el contexto de Git:

1. Hace checkout del repositorio.
2. Valida Dockerfile, contexto de build y nombre de imagen.
3. Calcula el nombre final de la imagen.
4. Genera siempre el tag `sha-<12 primeros caracteres del SHA>`.
5. Si el ref es un tag `v*` con formato semver exacto `vX.Y.Z`, agrega el tag `vX.Y.Z`.
6. Si `publish-latest` es `true`, agrega el tag `latest`.
7. Configura QEMU si se solicitan varias plataformas.
8. Configura Docker Buildx.
9. Hace login en `ghcr.io`.
10. Construye y publica la imagen con cache GitHub Actions.
11. Muestra la imagen y los tags publicados.

El workflow se declara con `workflow_call`, por lo que se usa como workflow reutilizable desde otro workflow de GitHub Actions.

## Entradas esperadas

Todas las entradas son opcionales.

| Entrada | Tipo | Obligatoria | Valor por defecto | Restricciones / descripcion |
|---|---|---:|---|---|
| `dockerfile` | `string` | No | `"Dockerfile"` | Ruta al Dockerfile. Debe existir como archivo. |
| `context` | `string` | No | `"."` | Contexto de build Docker. Debe existir como directorio. |
| `image-name` | `string` | No | `""` | Nombre de imagen sin registry ni namespace. Si se informa, debe empezar con letra o numero y solo puede contener letras, numeros, `.`, `_` o `-`. Si esta vacio, usa el nombre completo del repositorio. |
| `platforms` | `string` | No | `"linux/amd64"` | Lista de plataformas para Docker Buildx, separada por comas si hay varias, por ejemplo `"linux/amd64,linux/arm64"`. |
| `publish-latest` | `boolean` | No | `false` | Si es `true`, agrega el tag `latest`. |

El workflow no declara secretos adicionales. Usa `secrets.GITHUB_TOKEN` para hacer login en GHCR.

## Nombre final de la imagen

El owner y el repository se convierten a minusculas.

- Si `image-name` esta vacio:

```text
ghcr.io/<owner>/<repository>
```

- Si `image-name` tiene valor:

```text
ghcr.io/<owner>/<image-name-minusculas>
```

Ejemplo:

```text
Repositorio: VipsXXX/development-workflows
image-name: my-service
Imagen: ghcr.io/vipsxxx/my-service
```

El nombre informado se valida con esta expresion:

```text
^[a-zA-Z0-9][a-zA-Z0-9._-]*$
```

No se permite un nombre que empiece por `.`, `_` o `-`.

## Tags generados

Siempre se genera:

```text
<imagen>:sha-<12 caracteres del SHA>
```

Si `GITHUB_REF` es `refs/tags/v*`:

- `v1.2.3` genera `<imagen>:v1.2.3`.
- `v1.2` genera error porque no coincide con `vX.Y.Z`.
- `release-1.2.3` no coincide con `refs/tags/v*`.
- `v1.2.3-beta` genera error.

La validacion semver es exacta: tres componentes numericos separados por punto.

Si `publish-latest` es `true`, se agrega:

```text
<imagen>:latest
```

## Plataformas

El workflow configura QEMU solo si `platforms` contiene una coma:

```yaml
platforms: "linux/amd64,linux/arm64"
```

Para una sola plataforma:

```yaml
platforms: "linux/amd64"
```

No se configura QEMU. Docker Buildx se configura siempre.

## Permisos

El workflow solicita:

```yaml
permissions:
  contents: read
  packages: write
```

El caller debe conceder al menos:

```yaml
permissions:
  contents: read
  packages: write
```

`packages: write` es necesario para publicar en GHCR. `contents: read` es necesario para checkout.

## Ejemplo de implementacion para release semver

Crear `.github/workflows/release.yml` en el repositorio consumidor:

```yaml
name: Release Container

on:
  push:
    tags:
      - "v*.*.*"

permissions:
  contents: read
  packages: write

jobs:
  publish:
    uses: VipsXXX/development-workflows/.github/workflows/container-cd.yml@main
    with:
      dockerfile: "Dockerfile"
      context: "."
      image-name: "my-service"
      platforms: "linux/amd64,linux/arm64"
      publish-latest: true
```

Al publicar el tag `v1.2.3`, el workflow genera, entre otros:

```text
ghcr.io/<owner>/my-service:sha-<12 caracteres>
ghcr.io/<owner>/my-service:v1.2.3
ghcr.io/<owner>/my-service:latest
```

## Ejemplo de implementacion para push a main

```yaml
name: Publish Development Image

on:
  push:
    branches:
      - main

permissions:
  contents: read
  packages: write

jobs:
  publish:
    uses: VipsXXX/development-workflows/.github/workflows/container-cd.yml@main
    with:
      dockerfile: "Dockerfile"
      context: "."
      image-name: "my-service"
      platforms: "linux/amd64"
      publish-latest: false
```

En este caso no hay tag semver, por lo que solo se publica el tag SHA. El workflow no agrega `latest` porque `publish-latest` es `false`.

## Resultado

El workflow termina correctamente cuando:

- Dockerfile y contexto existen.
- El nombre de imagen es valido.
- El tag semver cumple `vX.Y.Z`, si existe.
- Buildx puede construir las plataformas solicitadas.
- El login en GHCR funciona.
- `docker/build-push-action` publica todos los tags.

El workflow falla si el tag semver no cumple el formato exacto, si Dockerfile/contexto no existen, si el nombre es invalido o si la construccion/publicacion falla.
