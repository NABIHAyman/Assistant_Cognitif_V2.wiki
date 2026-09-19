# Notion et MCP

[Accueil](Home) › Notion et MCP

Chaque fiche validée devient une page de la base Notion « 🧠 Cognition Memory » :
titre, tags, statut `Approved` et contenu Markdown rendu en blocs Notion.

## Pourquoi un serveur MCP

La publication Notion ne vit pas dans le backend : elle est exposée comme un
**outil MCP** (Model Context Protocol) par un service dédié, `mcp-server`, écrit
avec FastMCP.

- **Isolation.** Le code et les dépendances Notion sont dans leur propre
  conteneur ; le backend ne connaît qu'un outil typé.
- **Réutilisation.** Tout client MCP (un IDE, un assistant de bureau, un autre
  agent) peut appeler le même outil sans modification.
- **Contrat typé.** L'entrée de l'outil est un modèle Pydantic
  (`title`, `tags`, `markdown_content`).
- **Moindre privilège.** Les secrets Notion sont dans `mcp-server/.env`, chargé
  par ce seul conteneur : le backend, exposé et qui reçoit les images, n'a
  jamais la clé Notion, et le connecteur n'a pas la clé Gemini.

```mermaid
sequenceDiagram
    participant B as backend (executor.py)
    participant M as mcp-server (FastMCP)
    participant N as API Notion
    B->>M: call_tool upsert_notion_page (SSE)
    M->>N: GET databases/{id} → data source
    M->>N: GET data_sources/{id} → schéma des propriétés
    Note over M: mis en cache après le premier appel
    M->>N: POST pages (propriétés + markdown)
    N-->>M: page créée (URL)
    M-->>B: « SUCCÈS … (URL) »
```

## Ce que fait l'outil `upsert_notion_page`

1. **Lit le schéma réel de la base.** Il récupère le *data source* de la base,
   puis le type de chaque propriété. La propriété titre est trouvée quel que
   soit son nom ; `Tags` (multi-sélection) et `Status` (sélection ou statut) ne
   sont renseignés que s'ils existent. Une base configurée autrement ne fait
   donc pas échouer la publication.
2. **Nettoie les tags.** Le `#` initial est retiré, les virgules (refusées par
   Notion dans une option) sont remplacées, les doublons supprimés.
3. **Envoie le contenu en Markdown natif.** Le champ `markdown` de l'API
   (version `2026-03-11`) transforme titres, listes et blocs de code en blocs
   Notion, sans conversion maison.
4. **Signale les échecs.** Un refus de Notion ou des clés absentes remontent au
   backend comme une erreur MCP (`ToolError`). La réponse de publication passe
   alors en `notion_status: warning` avec la raison ; la fiche Markdown locale
   est écrite dans tous les cas.

## Créer la base Notion

La structure attendue est décrite une seule fois, dans
`notion/cognition_memory.schema.json` : `Title` (titre), `Tags`
(multi-sélection, 34 options), `Status` (sélection, option `Approved`), et les
vues *Table*, *Cards* et *Reading list*.

| Méthode | Pour qui | Résultat |
|---|---|---|
| `notion/create_notion_database.py` | Reproductible, recommandée | Crée la base, ses propriétés et ses vues via l'API, affiche l'ID (option `--write-env`) |
| `notion/notion-ai-prompt.md` | Sans code | Prompt à coller dans Notion AI, avec une liste de vérification |
| À la main | Minimal | Une base avec une propriété titre suffit |

Dans tous les cas, la base doit être **partagée avec l'intégration** Notion dont
la clé est dans `NOTION_API_KEY`, et son ID renseigné dans `NOTION_DATABASE_ID`.

## Variables

Toutes dans `mcp-server/.env` (modèle : `mcp-server/.env.example`), jamais dans
le `.env` du backend.

| Variable | Rôle |
|---|---|
| `NOTION_API_KEY` | Clé de l'intégration interne Notion |
| `NOTION_DATABASE_ID` | ID de la base (32 caractères de son URL) |
| `NOTION_TAGS_PROPERTY`, `NOTION_STATUS_PROPERTY`, `NOTION_STATUS_VALUE` | Facultatif : noms des propriétés (défauts `Tags`, `Status`, `Approved`) |

← [Architecture](Architecture) · Suite : **[Choix de conception](Choix-de-conception)** →
