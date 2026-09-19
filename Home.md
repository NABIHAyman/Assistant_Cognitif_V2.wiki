# 🧠 Assistant Cognitif V2

Transformer des captures d'écran en connaissances durables : un modèle de vision
local lit chaque image et propose une fiche typée, un humain la valide, puis le
code la range dans une base Markdown et la publie dans **Notion**.

> **Projet personnel (2026).** Il fonctionne en local avec Docker Compose.
> Installation et déploiement : voir le
> [README](https://github.com/NABIHAyman/Assistant_Cognitif_V2#readme).

## Le principe : le modèle lit, le code décide

Le modèle de vision ne fait qu'une chose : lire l'image et proposer. Sa réponse
est validée contre un schéma Pydantic, puis mise **en attente**. Rien n'est
écrit tant qu'un humain n'a pas cliqué sur « Publier ». L'écriture du fichier
Markdown, la mise à jour de la taxonomie et la publication Notion sont du code
déterministe.

```mermaid
flowchart LR
    C["Capture d'écran"] --> V["VLM local<br/>(Ollama)"]
    V -->|"JSON typé"| P["Proposition<br/>en attente"]
    P --> H{"Validation<br/>humaine"}
    H -->|"Publier"| K[("Base Markdown<br/>par domaine")]
    H -->|"Publier"| N[("Notion<br/>Cognition Memory")]
    H -->|"Rejeter"| X["Écartée"]
```

## Pages

| Page | Contenu |
|---|---|
| [Pipeline](Pipeline) | Le trajet d'une capture, de l'upload à la fiche publiée |
| [Architecture](Architecture) | Les trois services, le réseau, les données et la configuration |
| [Notion et MCP](Notion-et-MCP) | Le connecteur MCP, la publication Notion et la création de la base |
| [Choix de conception](Choix-de-conception) | Pourquoi chaque mécanisme est construit ainsi, et ce qui reste à faire |

## Stack

Vue 3 · Tailwind CSS · Nginx · FastAPI · Pydantic-AI · Ollama (VLM local) ·
Gemini (option) · SQLite · FastMCP · SDK Notion · Docker Compose

## Auteur

**Ayman NABIH** · [github.com/NABIHAyman](https://github.com/NABIHAyman) ·
[linkedin.com/in/nabihayman](https://linkedin.com/in/nabihayman)
