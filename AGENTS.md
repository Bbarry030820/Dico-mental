# Dico-mental — contexte pour les agents

Dico personnel de concepts techniques en français, écrit pour **comprendre** (pas pour consultation rapide). 56 fiches réparties en 4 domaines : `ia/`, `informatique/`, `java/`, `design-patterns/`.

## À lire avant toute édition de fiche

- **`.agents/rules/dictionary-style.md`** : règles de format ET préférences d'analogie validées par l'auteur (scènes concrètes, vocabulaire exact, distinctions explicites). Ce fichier est la référence pour le style.
- **`.agents/skills/add-concept/SKILL.md`** : procédure pour ajouter un concept (brouillon soumis à validation avant écriture).

## Points techniques à ne pas casser

- Le format des 4 champs (**Accroche**, **Analogie**, **Apport clé**, **À ne pas confondre avec**) et les noms des concepts : le parseur `app.js` et les renvois croisés en dépendent.
- Les noms de concepts en **gras** dans les fiches deviennent des liens cliquables dans l'interface s'ils correspondent à une fiche existante (comparaison normalisée, sans accents).
- `serve.py` découvre les fichiers `.md` de domaine automatiquement : tout nouveau fichier `.md` à la racine doit y être exclu explicitement (déjà fait pour `README.md` et `AGENTS.md`).
- Déploiement : workflow GitHub Actions automatique à chaque push sur `main` ; vérifier le run vert et le site après merge.

## Méthode de livraison

Branche dédiée depuis `origin/main`, commits ciblés, PR en draft. L'auteur relit et merge lui-même (ou demande à l'agent de merger). Ne jamais réécrire une fiche validée sans demande explicite.
