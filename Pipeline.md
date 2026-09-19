# Pipeline

[Accueil](Home) › Pipeline

Le trajet d'une capture, de son dépôt dans l'interface à sa publication.
Les chemins sont relatifs à `backend/app/`.

## Deux façons d'envoyer des images

| Mode | Route | Comportement |
|---|---|---|
| Unitaire | `POST /api/analyze` | Analyse immédiate ; la proposition revient dans la réponse |
| Par lots | `POST /api/upload/inbox` puis `POST /api/analyze/batch` | Les images sont déposées dans `data/inbox/`, traitées en arrière-plan une par une ; une notification WebSocket annonce la fin du lot |

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant F as Frontend (Vue 3)
    participant B as Backend (FastAPI)
    participant V as VLM (Ollama)
    U->>F: glisse plusieurs captures
    F->>B: POST /api/upload/inbox
    B-->>F: fichiers déposés dans data/inbox
    F->>B: POST /api/analyze/batch
    B-->>F: « Batch lancé » (réponse immédiate)
    loop chaque image, une à la fois
        B->>V: image WebP + contexte
        V-->>B: JSON
        B->>B: proposition « pending » (SQLite), image → archive/ ou trash/
    end
    B-->>F: WebSocket /ws/batch-status : BATCH_COMPLETED
```

## Étape par étape

### 1. Préparer l'image

Pillow réduit l'image (côté maximal `IMAGE_RESOLUTION`, 768 px par défaut) et la
convertit en WebP (`IMAGE_QUALITY`, 65 par défaut). Un modèle de vision local
travaille plus vite et consomme moins de VRAM sur une image légère.

### 2. Injecter le contexte

Avant l'appel, `utils/tree_helper.py` construit le contexte envoyé au modèle :

- la **taxonomie** (`knowledge-base/_meta/domains.json`) : les domaines et tags
  autorisés ;
- l'**arborescence** de la base Markdown, avec le **chemin relatif exact** de
  chaque fichier (`tech/backend.md`).

Le modèle peut ainsi choisir `append` vers un fichier qui existe vraiment, au
lieu de créer un doublon au nom approchant.

### 3. Appeler le modèle

Le prompt système (`core/instructions.md`) fixe les règles de routage (ignorer le
bruit, compléter plutôt que créer, `inbox.md` en cas de doute, une ligne par film
dans `culture/watchlist.md`), la convention de nommage des fichiers et le style
de rédaction. Un gabarit JSON impose le format de sortie.

Ollama est appelé par son API compatible OpenAI (`/v1`) ; Gemini est disponible
en remplacement via le paramètre `llm_provider`.

### 4. Parser et valider

La réponse est nettoyée (balises de code, texte avant la première accolade ou
après la dernière) puis validée par le schéma `ProposalResult` :

| Champ | Rôle |
|---|---|
| `action` | `create`, `append` ou `ignore` |
| `target_file` | fichier visé par un `append` |
| `domain`, `is_new_domain` | dossier thématique, et s'il est nouveau |
| `existing_tags_used`, `proposed_new_tags` | tags repris de la taxonomie, tags proposés |
| `title`, `markdown_content` | la fiche |
| `reasoning` | la justification du modèle, affichée à l'humain |

Un JSON invalide ne casse rien : en mode unitaire, l'erreur est renvoyée ; en
mode lot, l'image reste dans l'inbox pour une nouvelle tentative.

### 5. Valider

La proposition est enregistrée en SQLite avec le statut `pending`. Dans
l'interface, l'humain voit l'image source et le raisonnement du modèle, et peut
corriger le titre, le domaine, l'action, les tags, le fichier cible et le
contenu avant de publier ou de rejeter.

### 6. Publier

`executor.py` prend le relais :

1. **Markdown.** Création de `<domaine>/<titre-slugifié>.md`, ou ajout à la fin
   du fichier ciblé, avec un en-tête daté : date d'intégration, tags et
   justification.
2. **Taxonomie.** Les nouveaux domaines et tags acceptés sont ajoutés à
   `_meta/domains.json` : la prochaine analyse les connaîtra.
3. **Notion.** Appel de l'outil MCP `upsert_notion_page`, qui crée la page dans
   la base Notion (voir [Notion et MCP](Notion-et-MCP)).

La réponse de publication indique le résultat Notion (`success` ou `warning`
avec la raison) ; la fiche Markdown est écrite dans tous les cas.

← [Accueil](Home) · Suite : **[Architecture](Architecture)** →
