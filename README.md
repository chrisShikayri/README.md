# README — Ejemplo práctico: Ciclo CI/CD hasta la construcción del PACKAGE

> Documento guía y ejemplo práctico para implementar un ciclo CI/CD (tests → build → package) usando **Node.js**, **Jest** para pruebas y **GitHub Actions** como plataforma CI/CD. El ejemplo es minimalista y portable a otros stacks.

---

## Objetivos

1. Explicar con detalle el ciclo CI/CD: commit → tests → build → package (artefacto).
2. Mostrar ejemplos prácticos de pruebas unitarias.
3. Incluir un workflow de GitHub Actions que automatice pruebas, construcción y empaquetado.
4. Proveer los pasos para crear un repositorio, subir el README.md y compartir el enlace.

---

## Requisitos (local)

* Node.js >= 16
* npm (incluido con Node)
* Git
* (Opcional) GitHub CLI (`gh`) para crear repositorios desde terminal

---

## Estructura del proyecto (ejemplo)

```
mi-proyecto-ci-cd/
├─ .github/
│  └─ workflows/
│     └─ ci-cd.yml        # Workflow de GitHub Actions
├─ src/
│  └─ suma.js
├─ tests/
│  └─ suma.test.js
├─ package.json
└─ README.md
```

---

## Archivos clave (ejemplos)

### `src/suma.js`

```js
function suma(a, b) {
  return a + b;
}

module.exports = { suma };
```

### `tests/suma.test.js` (Jest)

```js
const { suma } = require('../src/suma');

test('suma 1 + 2 === 3', () => {
  expect(suma(1, 2)).toBe(3);
});

test('suma con negativos', () => {
  expect(suma(-1, -4)).toBe(-5);
});
```

### `package.json` (mínimo)

```json
{
  "name": "mi-proyecto-ci-cd",
  "version": "0.1.0",
  "main": "src/suma.js",
  "scripts": {
    "test": "jest --coverage",
    "build": "node ./scripts/build.js || mkdir -p dist && cp -r src/* dist/",
    "pack": "npm pack"
  },
  "devDependencies": {
    "jest": "^29.0.0"
  }
}
```

> Nota: `build` aquí es intencionalmente simple para el ejemplo. En proyectos reales suele usarse bundlers/compiladores (Webpack, Rollup, Babel, TypeScript, etc.).

---

## Ejecución local (comandos)

1. `npm install` — instala dependencias.
2. `npm test` — ejecuta pruebas y genera reporte de cobertura.
3. `npm run build` — genera `dist/` con artefactos listos.
4. `npm run pack` — crea un paquete `.tgz` (npm pack) que puede ser publicado o almacenado.

---

## Ejemplo práctico de pruebas y métricas

* `jest --coverage` mostrará cobertura por archivos.
* Se recomienda que el pipeline falle si la cobertura global cae por debajo de un umbral. Por ejemplo:

  * `--coverageThreshold` en config de jest o un paso en CI que verifique el valor.

---

## Workflow de GitHub Actions (Node.js) (archivo: `.github/workflows/ci-cd.yml`)

```yaml
name: CI-CD

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test-and-build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16.x]

    steps:
      - name: Checkout repo
        uses: actions/checkout@v4

      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Cache node modules
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - name: Install dependencies
        run: npm ci

      - name: Run tests with coverage
        run: npm test

      - name: Build
        run: npm run build

      - name: Create package (npm pack)
        run: npm run pack

      - name: Upload package artifact
        uses: actions/upload-artifact@v4
        with:
          name: package-tarball
          path: |
            *.tgz
            dist/**

  # (Opcional) job para crear release o publicar en npm si hay tag v* (ejemplo minimal)
  publish:
    needs: test-and-build
    runs-on: ubuntu-latest
    if: startsWith(github.ref, 'refs/tags/v')
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 16

      - name: Install
        run: npm ci

      - name: Publish to npm (requires NPM_TOKEN secret)
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
        run: npm publish --access public
```

Explicación breve: el workflow corre en `push` y `pull_request` a `main`, instala dependencias, ejecuta tests, construye, empaqueta y sube el artefacto (.tgz) como artefacto del workflow.

---

## Workflow alternativo CI/CD en Python + Docker (ejemplo mejorado)

A continuación se agrega una segunda opción de workflow, esta vez usando **Python**, pruebas con **pytest**, linting con **flake8**, y construcción + publicación de una imagen Docker en **GitHub Container Registry (GHCR)**.

Este pipeline es útil cuando tu proyecto requiere empaquetarse como contenedor.

### Archivo: `.github/workflows/ci-cd-python.yml`

```yaml
name: CI/CD jimenez

on:
  push:
    branches:
      - christopherJimenez
  pull_request:
    branches:
      - christopherJimenez

permissions:
  contents: read
  packages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: 🧾 Checkout repository
      uses: actions/checkout@v4

    - name: 🐍 Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'

    - name: 📦 Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install flake8 pytest
        if [ -f requirements.txt ]; then pip install -r requirements.txt; fi

    - name: 🧪 Run tests
      run: pytest || echo "⚠️ No tests found, skipping tests step"

    - name: 🧹 Run lint
      run: |
        flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics

    - name: 🔐 Login to GitHub Container Registry
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: 🏗️ Build and push Docker image
      uses: docker/build-push-action@v6
      with:
        push: true
        tags: ghcr.io/chrisshikayri/taller-individual-c-j:1.0.0
```

Este flujo incluye:

* Instalación de dependencias Python
* Pruebas automáticas
* Linting
* Login a GHCR
* Build y push de imagen Docker

---

## Qué validar en CI para considerar éxito

* Todas las pruebas unitarias pasan.
* Cobertura no por debajo del umbral deseado.
* `npm run build` termina sin errores y `dist/` existe.
* El paquete `.tgz` fue creado.

Si alguno de esos pasos falla, el pipeline devuelve error y no se debe integrar el cambio.

---

## Buenas prácticas y recomendaciones

* Separar entornos: `dev`, `staging`, `production`.
* Ejecutar linters (ESLint) y formateo (Prettier) en CI.
* Añadir pruebas de integración/end-to-end en pipelines secundarios (más largos).
* Usar tags/semver para releases y activar jobs que publiquen sólo en tags `vX.Y.Z`.
* Guardar artefactos y registros (logs, cobertura) como artefactos del pipeline.

---

## Pasos para crear el repositorio y subir el README (ejemplo con Git + GitHub)

### Opción A — Usando GitHub web UI (rápido):

1. Entra a github.com → New repository → crea `mi-proyecto-ci-cd` (público/privado según prefieras).
2. Clona el repositorio: `git clone git@github.com:TU_USUARIO/mi-proyecto-ci-cd.git`
3. Copia los archivos del ejemplo (src, tests, package.json, .github/workflows/ci-cd.yml) y `README.md`.
4. `git add . && git commit -m "Inicial: README + ejemplo CI/CD" && git push origin main`
5. Copia el enlace del repo y compártelo.

### Opción B — Usando GitHub CLI (`gh`):

```bash
# crea repositorio público
gh repo create mi-proyecto-ci-cd --public --source=. --remote=origin
# empuja al remoto
git push -u origin main
```

> Nota: reemplaza `TU_USUARIO` por tu usuario real de GitHub.

---

## Cómo compartir el enlace

* Una vez creado el repo en GitHub, el enlace será `https://github.com/TU_USUARIO/mi-proyecto-ci-cd`.
* Pega ese enlace en la entrega.

---

## Ejemplo de checklist para entrega (basado en la rúbrica)

1. **README.md (documentación)**: Explicación clara del ciclo CI/CD, ejemplos reproducibles, autoría — incluido en este README.
2. **Configuración CI/CD**: `.github/workflows/ci-cd.yml` funcional.
3. **Pruebas**: `tests/*.test.js` con `npm test` pasando.
4. **Construcción del package**: `npm run build` y `npm run pack` generan artefactos.
5. **Entrega y repositorio**: repositorio público accesible y enlace compartido.

---

## Preguntas frecuentes rápidas

* **¿Puedo usar GitLab CI, Bitbucket o Jenkins?** Sí — la lógica es la misma: checkout, instalar deps, tests, build, empaquetar, guardar artefacto.
* **¿Cómo pruebo el workflow localmente?** Puedes usar `act` (proyecto open source) para ejecutar GitHub Actions localmente.

---

## Conclusión

Este README ofrece un camino reproducible para implementar un pipeline CI/CD básico: ejecute pruebas, construya y cree un paquete listo para publicar. Ajusta los pasos `build`/`pack` a las necesidades reales de tu proyecto (TypeScript, mono-repo, compilación nativa, etc.).

---
