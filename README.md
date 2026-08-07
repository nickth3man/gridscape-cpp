# Gridscape — C++ Backend

Standalone stateful canvas API backend. Owns the node model, layout, versioning, tree structure, and deletion cascades. Uses cpp-httplib and libcurl.

## Prerequisites

- C++20 compiler (MSVC, GCC, or Clang)
- CMake 3.20+
- libcurl with HTTPS/TLS support
- No frontend assets are required.

Install libcurl with `vcpkg install curl`, then configure CMake with the vcpkg toolchain when needed.

## Build and run

```bash
cmake -B build -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build --config Release
```

Run `build/Release/gridscape.exe` on Windows or `build/gridscape` on Unix-like systems. The server listens on `http://localhost:3000` by default.

## Configuration

Copy `.env.example` to `.env` and fill in an API key.

| Variable | Default | Purpose |
|---|---|---|
| `AI_PROVIDER` | `openrouter` | `openrouter` or `openai` |
| `OPENROUTER_API_KEY` | — | OpenRouter API key |
| `OPENROUTER_MODEL` | `openai/gpt-oss-20b` | OpenRouter model id |
| `OPENAI_API_KEY` | — | OpenAI API key |
| `OPENAI_MODEL` | `gpt-4o-mini` | OpenAI model id |
| `PORT` | `3000` | Listening port |

## API

| Method | Endpoint | Body | Returns |
|---|---|---|---|
| `POST` | `/api/canvas` | — | `{ canvasId }` |
| `GET` | `/api/canvas/:id/nodes` | — | `{ nodes }` |
| `POST` | `/api/canvas/:id/generate` | `{ prompt, parentId? }` | `{ node }` |
| `POST` | `/api/canvas/:id/nodes/:nid/regenerate` | — | `{ node }` |
| `DELETE` | `/api/canvas/:id/nodes/:nid` | — | `{ deletedIds }` |
| `PUT` | `/api/canvas/:id/nodes/:nid/version` | `{ versionIndex }` | `{ node }` |
| `PUT` | `/api/canvas/:id/nodes/:nid/position` | `{ x, y }` | `{ node }` |
| `PUT` | `/api/canvas/:id/nodes/:nid/measure` | `{ height }` | `{ ok: true }` |
| `GET` | `/api/frontend-spec` | — | Complete visual and interaction contract |

The local `contracts/` directory contains the node schema, parser fixtures, and frontend behavior contract. This project is API-only and can be copied independently of the repository `frontend/` directory.
