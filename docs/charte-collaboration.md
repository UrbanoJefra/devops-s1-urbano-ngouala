# Charte de collaboration

## 1. Objectif

Cette charte définit les règles de collaboration applicables aux contributeurs du projet DevOps S1. Elle vise à améliorer la communication, la qualité du travail et la traçabilité des modifications à travers Git.

## 2. Convention de nommage des branches

La branche principale est nommée `main`. Elle contient les versions validées du projet.

Les branches secondaires suivent les conventions suivantes :

- `feature/nom-fonctionnalite` : ajout d'une fonctionnalité.
- `fix/nom-correction` : correction d'une erreur.
- `docs/nom-documentation` : modification de la documentation.

Les noms doivent être explicites, courts et écrits en minuscules.

## 3. Règles de commits

Chaque commit doit représenter une modification cohérente et limitée.

Les messages doivent être explicites et commencer par un préfixe :

- `feat:` pour une nouvelle fonctionnalité.
- `fix:` pour une correction.
- `docs:` pour la documentation.
- `refactor:` pour une restructuration du code.

Exemple : `docs: ajouter la charte de collaboration`.

## 4. Critères de revue

Avant toute fusion dans `main`, les modifications doivent être examinées.

La revue doit vérifier :

- La cohérence des modifications.
- La lisibilité et la qualité du contenu.
- Le respect des conventions du projet.
- L'absence d'informations sensibles.
- La présence des éléments attendus.

Les remarques doivent être constructives et les corrections nécessaires effectuées avant la fusion.

## 5. Traitement des conflits

En cas de conflit Git :

1. Identifier les fichiers concernés avec `git status`.
2. Ouvrir les fichiers et repérer les zones en conflit.
3. Comparer les modifications proposées.
4. Conserver ou combiner les changements pertinents.
5. Supprimer les marqueurs de conflit.
6. Vérifier le résultat.
7. Ajouter les fichiers corrigés avec `git add`.
8. Terminer l'opération de fusion ou de rebase.

En cas de difficulté, les contributeurs doivent échanger afin de choisir la solution adaptée.

## 6. Definition of Done

Une tâche est considérée comme terminée lorsque :

- Les modifications demandées sont réalisées.
- Les fichiers sont correctement organisés.
- Les commits possèdent des messages explicites.
- Les vérifications nécessaires sont effectuées.
- La revue est réalisée.
- Les modifications sont fusionnées dans `main`.
- Le dépôt distant est synchronisé.
- La documentation est mise à jour si nécessaire.

## 7. Communication et amélioration continue

Les contributeurs doivent communiquer régulièrement, partager les difficultés rencontrées et proposer des améliorations.

Les erreurs sont considérées comme des occasions d'apprentissage. L'objectif est de favoriser la collaboration, le partage des connaissances et l'amélioration continue.
## 8. Bonnes pratiques Git

Pour garantir un historique propre et faciliter le travail en équipe, chaque contributeur doit :

- Vérifier sa branche avant toute modification avec `git branch`.
- Consulter l'état du dépôt avec `git status`.
- Éviter les commits contenant des modifications sans rapport entre elles.
- Synchroniser régulièrement son travail avec le dépôt distant.
- Ne jamais publier de mots de passe, tokens ou informations confidentielles.
- Vérifier les modifications avant chaque commit avec `git diff`.
- Utiliser des branches dédiées pour chaque nouvelle fonctionnalité.
