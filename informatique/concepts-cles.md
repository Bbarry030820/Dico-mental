# Concepts clés de l'informatique

## Résumé

| Concept | Accroche | Ancre d'analogie |
| --- | --- | --- |
| [Récursivité](#récursivité) | Résoudre des copies réduites | Demander son rang dans un cinéma noir, de proche en proche |
| [Hachage](#hachage) | Empreinte numérique reproductible | Le tampon qui imprime un code court pour chaque livre |
| [Notation Big-O](#notation-big-o) | Comment l'effort évolue | Le trajet qui change quand la ville double |
| [Cache](#cache) | Copie locale rapide | Le menu du restaurant gardé sur le frigo |
| [Concurrence](#concurrence) | Jongler avec plusieurs tâches | Le chef seul qui prépare trois dîners à la fois |

---

## Récursivité

- **Accroche :** Résoudre des copies réduites
- **Analogie :** Dans un cinéma plongé dans le noir, on demande à la personne devant nous : « On est dans quelle rangée ? » Elle ne sait pas non plus et pose la même question devant elle. La réponse arrive de la rangée 1, et chacun ajoute un en la transmettant.
- **Apport clé :** Les problèmes imbriqués — dossiers dans des dossiers, arbres généalogiques — se résolvent avec des instructions courtes, sans listes de vérification bricolées à la main.
- **À ne pas confondre avec :** **Itération**. L'itération répète des étapes dans une boucle simple, comme compter de 1 à 10. La récursivité découpe le problème en copies plus petites de lui-même jusqu'à un cas assez simple pour être résolu directement, puis remonte.

## Hachage

- **Accroche :** Empreinte numérique reproductible
- **Analogie :** Une machine à tamponner imprime un code court à partir du texte exact d'un livre, qu'il fasse 10 pages ou 1 000. Le même livre donne toujours le même code. Une seule virgule changée, et le code change complètement — sans qu'on puisse reconstruire le livre à partir du code.
- **Apport clé :** N'importe quelle donnée devient un identifiant court et reproductible : retrouver un fichier, repérer un doublon ou détecter une modification se fait instantanément.
- **À ne pas confondre avec :** **Chiffrement**. Le chiffrement brouille des données avec une clé secrète pour que le destinataire autorisé puisse retrouver l'original. Le hachage est à sens unique : une empreinte pour comparer et détecter les falsifications, pas pour déverrouiller plus tard.

## Notation Big-O

- **Accroche :** Comment l'effort évolue
- **Analogie :** Quand une ville double de taille, le trajet à pied ne change pas, mais la même autoroute étroite sature vite avec deux fois plus de voitures. Le Big-O ne donne pas l'heure d'arrivée : il dit si la méthode tiendra le jour où les données seront dix fois plus grosses.
- **Apport clé :** Comparer des approches devient possible indépendamment de la machine : on repère les méthodes qui semblent correctes sur petit échantillon mais s'effondrent à taille réelle.
- **À ne pas confondre avec :** **Benchmark (mesure de performance)**. Un benchmark chronomètre du code sur une machine précise, comme un chronomètre sur une course. Le Big-O ignore la machine : il mesure comment la charge grandit quand l'entrée grandit.

## Cache

- **Accroche :** Copie locale rapide
- **Analogie :** Garder le menu du restaurant sur le frigo évite de consulter son site à chaque commande. C'est plus rapide… jusqu'au jour où les prix changent et que le menu du frigo est périmé sans qu'on le sache.
- **Apport clé :** Applications et sites paraissent plus rapides parce que les réponses fréquentes restent à portée de main plutôt que d'être recalculées ou retéléchargées à chaque fois.
- **À ne pas confondre avec :** **Stockage permanent (persistance)**. Le stockage garde la copie principale, celle qui doit rester exacte même après une coupure de courant. Un cache est une copie temporaire de commodité : on peut la jeter et la reconstruire sans risque.

## Concurrence

- **Accroche :** Jongler avec plusieurs tâches
- **Analogie :** Un chef seul prépare trois dîners : il découpe les légumes pendant que les pâtes bouillent, dresse les entrées pendant que le steak repose. Ses deux mains ne font qu'une chose à la fois, et pourtant les trois plats avancent ensemble.
- **Apport clé :** Les applications restent fluides : une opération lente, comme un téléchargement, n'immobilise pas tout le reste.
- **À ne pas confondre avec :** **Parallélisme**. Le parallélisme exécute vraiment plusieurs tâches au même instant avec plusieurs travailleurs — trois chefs dans la cuisine. La concurrence, c'est jongler avec des tâches qui se chevauchent, même avec un seul travailleur.
