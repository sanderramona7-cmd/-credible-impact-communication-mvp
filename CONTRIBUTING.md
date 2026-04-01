# Beitragen

## Entwicklungsumgebung einrichten

```bash
# Repository klonen
git clone <repository-url>
cd credible-impact-communication-mvp

# Abhängigkeiten installieren
npm install

# Umgebungsvariablen konfigurieren
cp apps/frontend/.env.example apps/frontend/.env.local
cp apps/backend/.env.example apps/backend/.env

# Backend starten (Terminal 1)
npm run dev:backend

# Frontend starten (Terminal 2)
npm run dev:frontend
```

## Projektstruktur

Das Projekt ist als Monorepo mit npm Workspaces organisiert:

- `apps/frontend` — Next.js Frontend
- `apps/backend` — NestJS Backend
- `packages/shared` — Gemeinsame Typen

## Code-Konventionen

- TypeScript für alle Dateien
- Funktionale React-Komponenten mit Server Components
- REST-API-Endpunkte im Backend unter `/api/v1`
