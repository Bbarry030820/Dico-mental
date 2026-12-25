---
name: add-concept
description: Ajouter un nouveau concept au dictionnaire personnel d'accroches courtes et d'analogies
---

Ajouter un nouveau concept au dictionnaire personnel en suivant ces étapes dans l'ordre :

1. **Identifier les entrées :**
   - Déterminer le **nom du concept** et le **fichier domaine cible** (ex. `ia/concepts-cles.md` ou `informatique/concepts-cles.md`) à partir du message de l'utilisateur.
   - Si l'un des deux manque, demander à l'utilisateur avant de continuer.

2. **Lire le contexte existant :**
   - Lire `README.md` (s'il est présent) et le fichier Markdown du domaine cible pour vérifier le format, le ton et les colonnes du tableau récapitulatif existants.
   - Vérifier si le concept existe déjà dans le fichier pour ne pas créer de doublon.

3. **Rédiger la fiche (sans encore écrire) :**
   - Écrire dans un français simple et naturel, accessible aux ados et aux grands débutants (éviter le jargon inexpliqué sans parler au lecteur comme à un enfant). Registre « on » / impersonnel, phrases courtes et ouvertures variées.
   - Proposer un brouillon de fiche dans le chat en utilisant exactement ce format :
     - **Accroche :** 3 à 5 mots, fonctionnels et valables même dans les cas limites (éviter les listes de composants).
     - **Analogie :** 1 à 2 phrases reliant le mécanisme central à une situation concrète du quotidien.
     - **Apport clé :** 1 phrase sur ce que cela débloque (pour les modes de défaillance ou les anti-patrons, formuler autour de ce que reconnaître le concept permet).
     - **À ne pas confondre avec :** concept voisin le plus proche + distinction en 1 ligne.
   - Rédiger aussi la nouvelle ligne unique pour le tableau récapitulatif en haut du fichier domaine.

4. **Marquer une pause pour confirmation :**
   - S'arrêter et demander à l'utilisateur d'approuver le brouillon ou de réécrire l'accroche et l'analogie avec ses propres mots. Ne modifier aucun fichier tant que l'utilisateur n'a pas confirmé.

5. **Mettre à jour le fichier domaine et le README :**
   - Une fois approuvé, insérer la nouvelle ligne dans le tableau récapitulatif en haut du fichier domaine cible.
   - Ajouter le bloc complet de la fiche en bas du fichier domaine cible, en préservant un espacement Markdown propre.
   - Mettre à jour le tableau `Domaines` dans `README.md` pour inclure le nouveau concept (et ajouter une nouvelle ligne de domaine si un nouveau fichier domaine a été créé).
   - Montrer à l'utilisateur un résumé concis des fichiers mis à jour et de la fiche.
