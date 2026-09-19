# Choix de conception

[Accueil](Home) › Choix de conception

Chaque entrée dit **quoi**, **où** et **pourquoi**.

## Le modèle lit, le code décide

**Quoi.** Le modèle propose ; un schéma Pydantic valide ; un humain approuve ; du
code déterministe écrit.
**Où.** `ProposalResult` (`backend/app/main.py`), routes `/api/publish` et
`/api/reject`, `backend/app/executor.py`.
**Pourquoi.** Un modèle de vision se trompe de domaine, invente un tag ou résume
mal. En gardant ses sorties au stade de proposition, une erreur coûte un clic de
correction, jamais un fichier corrompu ou une page Notion erronée.

## Validation humaine avant toute écriture

**Quoi.** Statut `pending` en SQLite, écran de revue où chaque champ est
modifiable.
**Pourquoi.** C'est la base de connaissances de son auteur : la dernière décision
lui revient. Le raisonnement du modèle est affiché pour décider vite.

## Gabarit JSON plutôt que sortie structurée native

**Quoi.** Le prompt se termine par un gabarit JSON à remplir, et
`parse_ai_response` extrait l'objet entre la première et la dernière accolade
avant la validation Pydantic.
**Pourquoi.** Les petits modèles locaux ne suivent pas toujours le mode de sortie
structurée et ajoutent du texte autour du JSON. Le gabarit plus un parseur
tolérant donnent une sortie fiable, que Pydantic valide ensuite.

## Injection de contexte sur l'arborescence

**Quoi.** La taxonomie et la liste des fichiers existants, avec leur chemin
relatif exact, sont envoyées à chaque analyse (`utils/tree_helper.py`).
**Pourquoi.** Sans ce contexte, le modèle recrée des fichiers au nom approchant ;
avec, il complète le bon fichier. La taxonomie s'enrichit à chaque publication.

## Traitement par lots séquentiel

**Quoi.** `BackgroundTasks` de FastAPI, une image à la fois, notification
WebSocket en fin de lot.
**Pourquoi.** L'interface reste libre pendant l'analyse, et un modèle local ne
sature pas sa VRAM avec des inférences parallèles.

## Image réduite et convertie en WebP

**Quoi.** Redimensionnement et compression paramétrables à chaud.
**Pourquoi.** Moins de pixels à traiter, donc une analyse plus rapide, pour une
lisibilité suffisante sur des captures d'écran.

## Notion derrière un outil MCP

**Quoi.** Service `mcp-server` indépendant, outil typé, schéma Notion lu à
l'exécution.
**Pourquoi.** Isolation des dépendances et des clés (chaque conteneur a son
propre fichier de secrets : le backend n'a jamais la clé Notion), réutilisation
par d'autres clients MCP, tolérance aux bases configurées différemment. Voir
[Notion et MCP](Notion-et-MCP).

## Limites et suite

- **Pas d'authentification** : application mono-utilisateur, à n'exposer que sur
  un réseau de confiance.
- **SQLite** : adapté à un usage personnel, pas à des écritures concurrentes.
- **Contexte en texte brut** : avec une très grande base, l'arborescence
  dépassera la fenêtre de contexte.
- **Pas de tests automatisés.**

La feuille de route (`docs/tasks/tasks.md`) prévoit l'authentification
multi-utilisateur (JWT), une recherche vectorielle (RAG) à la place de
l'arborescence brute, et une migration vers PostgreSQL.

← [Notion et MCP](Notion-et-MCP) · Retour à l'**[Accueil](Home)**
