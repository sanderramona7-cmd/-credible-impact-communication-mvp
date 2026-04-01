# Credible Impact Communication — MVP

> Workflow-Plattform für glaubwürdige Nachhaltigkeitskommunikation.
> Erkennung riskanter Claims, Evidenz-Management, Reviews, Freigaben und Exporte.

---

## Überblick

Dieses Repository enthält eine lauffähige **MVP-Demo** für die Plattform „Credible Impact Communication". Die Anwendung unterstützt Kommunikationsagenturen und Unternehmen dabei, ihre Nachhaltigkeitskommunikation systematisch auf Greenwashing-Risiken zu prüfen, mit Evidenz zu unterlegen und über strukturierte Freigabeprozesse abzusichern.

Das Frontend-Design orientiert sich am visuellen Erscheinungsbild von [Grüne Welle Kommunikation](https://gruenewellepr.de/).

---

## Architektur

| Komponente | Technologie | Beschreibung |
|---|---|---|
| **Frontend** | Next.js 15 / React 19 / TypeScript | App-Router, Server Components, responsives Dark-Mode-UI |
| **Backend** | NestJS / TypeScript | REST-API mit Demo-Daten (In-Memory) |
| **Datenmodell** | Prisma Schema | Relationales Zielmodell für die Produktionsversion |
| **Shared** | TypeScript Package | Gemeinsame Typen und Konstanten |

---

## Funktionsbereiche

| Bereich | Beschreibung |
|---|---|
| **Überblick / Dashboard** | KPI-Metriken, prioritäre Projekte, Review-Warteschlange |
| **Projekte** | Projektübersicht mit Risikobewertung und Freigabe-Status |
| **Asset-Prüfung** | Inline-Claim-Review mit Evidenz-Kontext und Formulierungsvorschlägen |
| **Evidenz-Hub** | Strukturierte Nachweise mit Gültigkeit, Verknüpfung und Upload |
| **Freigaben** | Review- und Approval-Queue mit Status-Tracking |
| **Berichte** | Exportierte Audit-Ergebnisse (PDF, CSV) |

---

## Schnellstart

### Voraussetzungen

- Node.js 20+
- npm 10+

### Installation

```bash
npm install
```

### Backend starten

```bash
npm run dev:backend
```

### Frontend starten (in einem zweiten Terminal)

```bash
npm run dev:frontend
```

### URLs

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:4000/api/v1 |
| Health Check | http://localhost:4000/health/live |

---

## Umgebungsvariablen

Kopiere die `.env.example`-Dateien und passe sie bei Bedarf an:

```bash
cp apps/frontend/.env.example apps/frontend/.env.local
cp apps/backend/.env.example apps/backend/.env
```

| Variable | Standard | Beschreibung |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | `http://localhost:4000/api/v1` | Backend-API-URL für das Frontend |
| `PORT` | `4000` | Port des Backend-Servers |

---

## Projektstruktur

```
credible-impact-communication-mvp/
├── apps/
│   ├── frontend/          # Next.js Frontend-App
│   │   ├── app/           # App Router (Seiten)
│   │   ├── components/    # Wiederverwendbare UI-Komponenten
│   │   ├── lib/           # API-Helper
│   │   └── public/        # Statische Assets (Logo)
│   └── backend/           # NestJS Backend-API
│       └── src/
│           ├── modules/   # Feature-Controller
│           └── ...        # App-Modul, Demo-Daten
├── packages/
│   └── shared/            # Gemeinsame TypeScript-Typen
├── prisma/
│   └── schema.prisma      # Datenbank-Zielmodell
├── docs/
│   └── status.md          # Projektstatus
└── package.json           # Monorepo-Root (npm workspaces)
```

---

## Aktueller Status

Diese MVP-Demo ist **lauffähig und vorzeigbar**:

- Frontend ist vollständig navigierbar mit allen sechs Hauptbereichen
- Backend liefert konsistente Demo-Daten über die REST-API
- Design orientiert sich am Branding von Grüne Welle Kommunikation
- Codestruktur ist sauber und für die Weiterentwicklung vorbereitet

### Noch nicht produktionsreif

- Authentifizierung und Autorisierung (RBAC) sind nicht implementiert
- Datenbankpersistenz ist durch In-Memory-Daten simuliert
- Queue-Jobs und Object Storage sind nicht angebunden
- PDF-Generierung ist als Platzhalter implementiert

---

## Nächste Schritte

1. **Datenbank**: Mock-Daten durch Prisma/PostgreSQL ersetzen
2. **Authentifizierung**: Auth-Provider und RBAC-Guards implementieren
3. **Claim-Engine**: KI-gestützte Claim-Erkennung und Risikobewertung anbinden
4. **Evidenz-Upload**: Dokumenten-Upload mit Metadaten-Extraktion
5. **PDF-Export**: Vollständige Audit-Berichte generieren

---

## Lizenz

Proprietär — Alle Rechte vorbehalten.

---

## Kontakt

Entwickelt für [Grüne Welle Kommunikation](https://gruenewellepr.de/)
