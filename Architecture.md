# Architecture

[Accueil](Home) › Architecture

## Trois services

```mermaid
flowchart LR
    U["Navigateur"] -->|":3333"| N["frontend<br/>Nginx + Vue 3"]
    subgraph net["réseau cognitif_net"]
        N -->|"/api/ · /ws/"| B["backend<br/>FastAPI + Pydantic-AI"]
        B -->|"MCP / SSE"| M["mcp-server<br/>FastMCP"]
    end
    B -->|"host.docker.internal:11434"| O["Ollama (hôte)<br/>VLM local"]
    B -.->|"option"| G["Gemini"]
    B --> D[("./data<br/>SQLite · Markdown · logs")]
    M --> NO[("Notion")]
```

| Service | Rôle | Port hôte (défaut) |
|---|---|---|
| `frontend` | Sert l'application Vue compilée et fait office de reverse proxy vers le backend | `FRONTEND_PORT` (3333) |
| `backend` | Analyse, propositions, écriture, paramètres, WebSocket | `BACKEND_PORT` (8020) |
| `mcp-server` | Connecteur Notion exposé en MCP (SSE) | `MCP_PORT` (8021) |

Le modèle de vision tourne **sur l'hôte**, pas dans un conteneur :
`extra_hosts: host.docker.internal:host-gateway` rend l'hôte joignable depuis le
backend. Le GPU reste ainsi disponible sans configuration Docker particulière.

## Une seule origine pour le navigateur

`frontend/nginx.conf` sert les fichiers statiques et transmet `/api/` au backend,
et `/ws/` en WebSocket (`Upgrade`). Le navigateur ne parle qu'à une origine : pas
de configuration CORS à maintenir.

Le frontend est construit en deux étapes (`node:22-alpine` pour compiler, puis
`nginx:alpine`) : l'image finale ne contient que le résultat du build.

## Données

Tout l'état vit dans le volume `./data`, monté sur `/app/data` :

```
data/
├── knowledge-base/        # la base Markdown : un dossier par domaine
│   └── _meta/domains.json # taxonomie
├── inbox/ archive/ trash/ # images à traiter, traitées, écartées
├── cognition.db           # propositions (SQLite, via SQLAlchemy)
├── settings.json          # paramètres modifiés à chaud
└── logs/                  # Loguru, rotation 10 Mo, rétention 10 jours
```

## Configuration à chaud

`config.py` lit d'abord les variables d'environnement, puis enregistre les
paramètres dans `data/settings.json`. Le panneau « Paramètres Moteur » de
l'interface les modifie sans redémarrage : fournisseur (`ollama` ou `gemini`),
hôte et modèle Ollama, température, `DRY_RUN`, résolution et qualité d'image.
L'agent est reconstruit à chaque analyse avec la configuration courante.

`DRY_RUN` n'appelle pas le modèle : le prompt complet et une estimation du nombre
de tokens partent dans les logs, pour mettre au point le prompt sans consommer
de ressources.

## Robustesse

- **Healthcheck.** `GET /health` ; le frontend attend que le backend soit sain
  pour démarrer.
- **Gestionnaire d'exceptions global.** Toute erreur non prévue est journalisée
  avec sa trace complète et renvoyée en erreur 500 lisible.
- **Traitement séquentiel.** Les lots sont traités une image à la fois, pour ne
  pas saturer la VRAM d'un modèle local.

← [Pipeline](Pipeline) · Suite : **[Notion et MCP](Notion-et-MCP)** →
