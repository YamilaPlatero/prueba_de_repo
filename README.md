# Servidor MCP de GitHub (YamilaPlatero-agent)

Servidor **Model Context Protocol (MCP)** desarrollado en TypeScript que expone herramientas para interactuar con la API de GitHub mediante `@octokit/rest` y validación de contratos de entrada/salida con `zod`.

Funciona sobre transporte **Stdio** (`StdioServerTransport`) y registra el servidor con el nombre `YamilaPlatero-agent` (`v1.0.0`).

---

## Requisitos

- **Node.js** (compatible con módulos ESM / `"type": "module"` y target `es2022`)
- Un **Personal Access Token** de GitHub (`GITHUB_TOKEN`) con permisos sobre los repositorios e issues que quieras gestionar.

---

## Instalación y configuración

1. Instala las dependencias:

   ```bash
   npm install
   ```

2. Crea un archivo `.env` en la raíz del proyecto (puedes tomar `.env.example` como referencia):

   ```env
   GITHUB_TOKEN=tu_token_de_github
   GITHUB_USERNAME=tu_usuario
   GITHUB_OWNER=owner_por_defecto
   GITHUB_TEST_REPO=repo_de_prueba
   ```

   > `GITHUB_TOKEN` es obligatorio para iniciar el servidor (`src/utils/github.ts`).

3. Compila el proyecto a JavaScript en `dist/`:

   ```bash
   npm run build
   ```

---

## Scripts disponibles

| Script | Comando | Descripción |
| :--- | :--- | :--- |
| `dev` | `tsx src/index.ts` | Ejecuta el servidor directamente en TypeScript. |
| `build` | `tsc` | Compila `src/` hacia `dist/`. |
| `start` | `node dist/index.js` | Inicia el servidor compilado por Stdio. |
| `typecheck` | `tsc -p tsconfig.json --noEmit` | Verifica los tipos sin emitir archivos. |
| `test:manual` | `tsx src/test.ts` | Ejecuta las pruebas manuales del proyecto. |
| `schemas` | `tsx src/schemas/generate-schema.ts` | Genera los esquemas desde las definiciones Zod. |
| `inspector` | `npx @modelcontextprotocol/inspector@0.22.0 node dist/index.js` | Abre el MCP Inspector sobre el build compilado. |

---

## Tools disponibles

El servidor registra 5 herramientas en `src/server.ts`:

### 1. `Crear-Repositorio`
Crea un repositorio nuevo y vacío en la cuenta personal de GitHub del usuario autenticado.
- **Entrada:**
  - `name` (`string`, obligatorio): 2 a 100 caracteres (letras, números, `.`, `_`, `-`, sin espacios).
  - `private` (`boolean`, opcional, por defecto `true`): define si el repositorio es privado.
  - `description` (`string`, opcional, máx. 200 caracteres).
- **Salida:** `name`, `url`, `private`.

### 2. `Crear-Issue`
Crea un nuevo issue en un repositorio de GitHub.
- **Entrada:**
  - `owner` (`string`, obligatorio): usuario u organización dueña del repositorio.
  - `repo` (`string`, obligatorio): nombre del repositorio.
  - `title` (`string`, obligatorio, máx. 256 caracteres): título del issue.
  - `body` (`string`, opcional): descripción del issue.
  - `labels` (`string[]`, opcional): etiquetas a aplicar.
- **Salida:** `issueNumber`, `url`, `title`.

### 3. `Crear-Commit`
Crea un commit en una rama existente de un repositorio que ya tenga al menos un commit. Reemplaza el contenido completo de los archivos indicados si ya existen.
- **Entrada:**
  - `owner` (`string`, obligatorio): usuario u organización dueña del repositorio.
  - `repo` (`string`, obligatorio): nombre del repositorio.
  - `branch` (`string`, opcional, por defecto `"main"`): rama existente donde hacer el commit.
  - `message` (`string`, obligatorio, máx. 72 caracteres): mensaje del commit.
  - `files` (`Array<{ path, content }>`, obligatorio, 1 a 20 archivos): rutas relativas sin `/` inicial ni `..`.
- **Salida:** `sha`, `url`, `message`, `filesChanged`.

### 4. `Listar-Issues` *(solo lectura)*
Lista los issues de un repositorio (excluye pull requests y no incluye el cuerpo ni los comentarios).
- **Entrada:**
  - `owner` (`string`, obligatorio): usuario u organización dueña del repositorio.
  - `repo` (`string`, obligatorio): nombre del repositorio.
  - `state` (`"open" | "closed" | "all"`, opcional, por defecto `"open"`).
  - `limit` (`number`, opcional, entero entre `1` y `50`, por defecto `10`).
- **Salida:** `total`, `hasMore`, `issues` (`number`, `title`, `state`, `author`, `labels`, `url`, `createdAt`).

### 5. `list_repositories` *(solo lectura)*
Lista los repositorios propios de la cuenta de GitHub autenticada, ordenados del más recientemente actualizado al más antiguo (no incluye repositorios de organizaciones ni colaboraciones).
- **Entrada:**
  - `visibility` (`"all" | "public" | "private"`, opcional, por defecto `"all"`).
  - `limit` (`number`, opcional, entero entre `1` y `50`, por defecto `10`).
  - `page` (`number`, opcional, entero desde `1`, por defecto `1`).
- **Salida:** `page`, `total`, `hasMore`, `repositories` (`nombre`, `visibilidad`, `descripcion`, `url`, `ultimaActualizacion`).

---

## Logging sin romper el protocolo MCP

Los 5 handlers invocan `logRequest(origen, data?)` (`src/utils/logger.ts`), que imprime las requests entrantes ya validadas por Zod usando `console.error(...)` hacia `stderr`. De este modo `stdout` permanece exclusivo para los mensajes JSON-RPC de `StdioServerTransport`.

---

## Uso en `mcp_config.json`

Para conectar este servidor desde un cliente MCP (por ejemplo Antigravity en `~/.gemini/config/mcp_config.json`), compila primero con `npm run build` y configura el bloque `mcpServers`:

```json
{
  "mcpServers": {
    "github-mcp-36": {
      "command": "node",
      "args": [
        "RUTA_ABSOLUTA_AL_PROYECTO/dist/index.js"
      ],
      "env": {
        "GITHUB_TOKEN": "TU_GITHUB_TOKEN"
      }
    }
  }
}
```

---

## Estructura del proyecto

```text
src/
├── index.ts          # Punto de entrada y conexión StdioServerTransport
├── server.ts         # Creación de McpServer y registro de tools
├── handlers/         # Lógica de integración con GitHub (Octokit)
├── schemas/          # Contratos de entrada/salida con Zod
├── tools/            # Validación y definición de cada tool MCP
└── utils/            # Cliente Octokit (github.ts), errores (error.ts) y logger stderr (logger.ts)
```