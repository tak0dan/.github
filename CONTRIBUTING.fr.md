[English](CONTRIBUTING.md) | [Українська](CONTRIBUTING.uk.md) | [Español](CONTRIBUTING.es.md) | [Français](CONTRIBUTING.fr.md)

# Contribuer à Sunshine OS

Merci de votre aide. Ceci s'applique à tous les dépôts de Sunshine OS (la distribution, le site, les outils, les paquets et les graphismes). Un dépôt peut ajouter ses propres règles, plus strictes.

## Principes

1. **Les tests d'abord.** Un changement sans test qui échoue avant et réussit après n'est pas terminé. Dites ce que vous avez testé et ce que vous n'avez pas testé.
2. **Compatibilité.** Chaque soleil, mode de firmware, système de fichiers, ainsi que la mise à jour d'une installation existante. Les soleils basés sur Arch doivent s'installer **hors ligne** : l'installateur utilise le réseau s'il existe et se rabat sur le contenu de l'image sinon.
3. **Intégration.** La distribution est un seul système : l'installateur, la Starmap, le moteur de mise à jour, le doctor, les instantanés, les dépôts signés, le site et la documentation doivent rester cohérents après votre changement.
4. **Pas de valeurs inventées.** Couleurs, espacements, tailles et durées proviennent de formules ou de la détection, pas de constantes choisies à l'œil.
5. **État honnête.** Les documents, le site et les descriptions des soleils disent ce qui a été testé. Non testé signifie non testé.

## Processus

1. Faites un fork du dépôt et créez une branche à partir de `main` (`feature/...`, `fix/...`, `docs/...`).
2. Faites le changement avec ses tests.
3. Lancez la suite du dépôt (voir son README, généralement `python3 -m unittest discover -s test` ou les scripts de `test/`) avec un `HOME` temporaire. Les tests ne doivent jamais toucher le vrai `/etc`, de vrais disques, des identifiants ni la file de l'utilisateur.
4. Pour les changements système, exécutez-le sous QEMU (un disque qcow2, jamais un vrai périphérique de bloc) et notez ce que vous avez vu.
5. Ouvrez une pull request avec le modèle. Remplissez chaque section ; écrivez « n/a » avec la raison lorsque quelque chose ne s'applique pas.
6. Gardez la PR petite et ciblée. Répondez aux commentaires de revue par des commits, pas par des rebases d'un travail déjà relu, sauf demande contraire.

## Exigences par domaine

- **Paquets :** compilez depuis les sources d'origine en amont ; ne reprenez un nom amont qu'avec le vrai nom et une version inférieure (n-1) ; pas de paquets enveloppes ; les métapaquets (`sunshine-edition-*`, `sunshine-moon-*`) ne dépendent que de paquets Sunshine ; chaque nouveau paquet a **son propre dépôt** ; dépendances « cette version ou supérieure ».
- **Ordre des dépôts** dans `pacman.conf` : core, extra, multilib, chaotic-aur, sunshine, puis les autres (les absents sont ignorés, les autres gardent leur ordre).
- **Soleils :** un soleil nouveau ou modifié met à jour sa définition, le hook de l'installateur, le paquet de graphismes, les outils (pour les bases non Arch, le dépôt `sunshine-tools-*` correspondant), les tests et la documentation. Il reste `available: false` tant qu'un test d'installation n'a pas réussi.
- **Scripts :** passent `bash -n` et le linter du dépôt ; pas de chemins d'utilisateur codés en dur ; détectez, ne supposez pas.
- **Sécurité :** aucun secret, clé, jeton, mot de passe, nom personnel, e-mail ni date dans les commits, journaux, captures ou jeux de test. Les clés de signature et la publication relèvent du mainteneur.
- **Graphisme et texte :** les images suivent la SunshineOS Image License ; conservez les licences et mentions tierces ; gardez l'anglais et l'ukrainien synchronisés lorsque les deux existent.
- **Licences :** le code est GPL-3.0-or-later ; les services réseau AGPL-3.0-or-later. En contribuant, vous acceptez que votre travail soit publié sous la licence du dépôt.

## Messages de commit

Voir `COMMIT_MESSAGE_GUIDELINES.fr.md`. Utilisez votre propre identité (l'adresse noreply de GitHub convient) et aucune mention d'outil ou d'assistant.

## Revue

Un mainteneur fusionne lorsque : les tests passent (CI quand elle existe et votre propre exécution), la liste de contrôle est complète, les points de compatibilité et d'intégration sont traités et le changement n'affaiblit aucune garantie existante (installation hors ligne, retour arrière, mises à jour signées).

## Questions

Ouvrez une GitHub Discussion ou un ticket dans le dépôt concerné.
