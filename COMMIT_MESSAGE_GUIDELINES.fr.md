[English](COMMIT_MESSAGE_GUIDELINES.md) | [Українська](COMMIT_MESSAGE_GUIDELINES.uk.md) | [Español](COMMIT_MESSAGE_GUIDELINES.es.md) | [Français](COMMIT_MESSAGE_GUIDELINES.fr.md)

# Consignes pour les messages de commit

- Première ligne : ce qui a changé, à l'impératif, 72 caractères environ au maximum. Nommez d'abord le composant : `sunshine-update: run the repository order check before syncing`.
- Corps facultatif après une ligne vide : pourquoi, ce que vous avez testé, ce que vous n'avez pas testé.
- Un changement logique par commit ; les tests et la documentation de ce changement vont dans le même commit.
- Référencez les tickets avec `Fixes #123`.
- Les changements de paquets nomment le paquet et la version : `sunshine-base 0.9-97: ...`.
- Ne mettez ni secrets, ni données personnelles, ni chemins locaux, ni captures de données privées dans les messages.
- Signez avec votre propre identité ; l'adresse noreply de GitHub convient. Aucune mention d'outil ou d'assistant.
- Ne réécrivez jamais l'historique publié et ne déplacez jamais un tag publié.
