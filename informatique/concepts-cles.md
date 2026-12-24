# Concepts clés de l'informatique

## Résumé

| Concept | Accroche | Ancre d'analogie |
| --- | --- | --- |
| [Récursivité](#récursivité) | Résoudre des copies réduites | Demander son numéro de rangée à la personne devant soi dans un cinéma plongé dans le noir |
| [Hachage](#hachage) | Empreinte numérique reproductible | Tampon de livre court pour retrouver instantanément et repérer les modifications |
| [Notation Big-O](#notation-big-o) | Comment l'effort évolue | Ce qui change à votre trajet quand la ville double de taille |
| [Cache](#cache) | Copie locale rapide | Menu papier de restaurant sur le frigo, qui peut périmer |
| [Concurrence](#concurrence) | Jongler avec plusieurs tâches | Chef seul qui gère cuisson, découpe et dressage sur plusieurs commandes |

---

## Récursivité

- **Accroche :** Résoudre des copies réduites
- **Analogie :** Comme toucher l'épaule de la personne assise devant vous dans un cinéma plongé dans le noir pour demander : « On est dans quelle rangée ? » Elle ne sait pas non plus, donc elle pose exactement la même question à la personne devant elle — jusqu'à la rangée 1, puis chacun ajoute un au fur et à mesure que la réponse vous revient.
- **Apport clé :** Permet de résoudre des problèmes imbriqués ou ramifiés — comme chercher dans des dossiers à l'intérieur de dossiers ou explorer un arbre généalogique — avec des instructions courtes et propres, au lieu de jongler avec des listes de vérification bricolées à la main.
- **À ne pas confondre avec :** **Itération** — l'itération répète des étapes dans une boucle directe (comme compter de 1 à 10), tandis que la récursivité découpe un problème en copies plus petites de lui-même jusqu'à atteindre un point d'arrêt simple, puis remonte le fil.

## Hachage

- **Accroche :** Empreinte numérique reproductible
- **Analogie :** Comme passer n'importe quel livre — une BD de 10 pages ou une encyclopédie de 1 000 pages — dans une machine à tamponner qui imprime un code d'identification court, de longueur fixe, basé sur son texte exact. Le même livre reçoit toujours exactement le même code, et une seule virgule modifiée crée un tout nouveau code : on repère une correspondance ou une modification immédiatement, sans pouvoir reconstruire le livre à partir du code.
- **Apport clé :** Transforme n'importe quelle donnée en un code d'identification court et reproductible, pour que les ordinateurs retrouvent vite les choses, repèrent les fichiers en double et détectent tout de suite si quelque chose a été modifié.
- **À ne pas confondre avec :** **Chiffrement** — le chiffrement brouille des données avec une clé secrète pour qu'une personne autorisée puisse les déverrouiller et retrouver l'original, tandis que le hachage est une empreinte à sens unique, faite pour la recherche rapide et la détection de falsification, pas pour être déverrouillé plus tard.

## Notation Big-O

- **Accroche :** Comment l'effort évolue
- **Analogie :** Comme comparer ce qui arrive à votre trajet quand une ville double de taille : à pied, le temps ne change pas, peu importe combien de personnes emménagent, tandis qu'en voiture sur une seule autoroute étroite, ça ralentit énormément à mesure que les voitures s'accumulent. Ça ne vous dit pas votre heure d'arrivée exacte aujourd'hui — ça vous dit si votre plan tient toujours quand les choses deviennent 10 fois plus grosses.
- **Apport clé :** Permet de comparer comment différentes approches passent à l'échelle — peu importe la vitesse de votre ordinateur — pour repérer les ralentissements qui semblent acceptables sur de petites données mais qui s'immobilisent à taille réelle.
- **À ne pas confondre avec :** **Benchmark (mesure de performance)** — un benchmark chronomètre la vitesse du code sur un ordinateur précis avec un vrai test (comme un chronomètre), tandis que le Big-O ignore la machine et mesure comment la charge de travail grandit quand l'entrée grandit.

## Cache

- **Accroche :** Copie locale rapide
- **Analogie :** Comme garder le menu papier d'un restaurant sur son frigo au lieu de consulter le site du restaurant à chaque commande. C'est beaucoup plus rapide à attraper, mais si le restaurant change ses prix ou retire un plat, la copie sur votre frigo périme silencieusement.
- **Apport clé :** Rend les applications et les sites bien plus rapides en gardant à proximité les réponses qu'on demande souvent, au lieu de les aller chercher ou les recalculer à partir de zéro à chaque fois.
- **À ne pas confondre avec :** **Stockage permanent (persistance)** — le stockage est la copie principale permanente qui doit rester sûre et exacte même en cas de coupure de courant, tandis qu'un cache est une copie de raccourci temporaire qu'on peut jeter et reconstruire sans risque à tout moment.

## Concurrence

- **Accroche :** Jongler avec plusieurs tâches
- **Analogie :** Comme un chef seul qui cuisine trois commandes de dîner à la fois — il découpe les légumes pendant que les pâtes bouillent et dresse les entrées pendant que le steak repose. Une seule paire de mains bouge à chaque instant, et pourtant les trois repas avancent régulièrement au lieu d'attendre qu'un plat soit complètement fini avant de commencer le suivant.
- **Apport clé :** Garde les applications fluides et réactives pour qu'une attente longue — comme télécharger un fichier ou charger une page web — ne fige pas tout le reste de ce que vous essayez de faire.
- **À ne pas confondre avec :** **Parallélisme** — le parallélisme fait littéralement plusieurs tâches au même instant avec des travailleurs séparés (comme embaucher trois chefs dans une cuisine), tandis que la concurrence consiste à jongler intelligemment avec des tâches qui se chevauchent, même avec un seul travailleur.
