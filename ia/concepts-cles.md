# Concepts clés de l'IA

## Résumé

| Concept | Accroche | Ancre d'analogie |
| --- | --- | --- |
| [Attention](#attention) | Peser ce qui compte | Projecteur de théâtre qui vise l'acteur portant l'indice clé |
| [Embeddings](#embeddings) | Le sens comme coordonnées | Plan de bibliothèque où les idées proches sont sur les mêmes étagères |
| [RAG](#rag) | Chercher avant de répondre | Dissertation à livre ouvert où l'on vérifie les pages avant de répondre |
| [MCP](#mcp) | Standard de connexion universel | Prise USB-C comme standard pour les applications d'IA |
| [Skills](#skills) | Mode d'emploi à la demande | Cuisinier qui sort la fiche recette du chef spécialiste à chaque commande |
| [Harness](#harness) | Exécute, guide et limite | Cockpit et commandes de sécurité autour d'un réacteur d'avion |
| [Fine-Tuning](#fine-tuning) | Entraînement spécialisé supplémentaire | Médecin qui se spécialise en chirurgie cardiaque après ses études |
| [Grounding](#grounding) | Ancré dans le réel | Journaliste qui appuie chaque affirmation sur une preuve vérifiable |
| [Sandbox](#sandbox) | Environnement isolé et sûr | Boîte à gants de laboratoire scellée pour tester des produits risqués |
| [Inférence](#inférence) | Exécuter l'IA entraînée | Pianiste en concert après des mois de pratique |
| [Hallucination](#hallucination) | Inventer avec assurance | Acteur d'improvisation qui invente des détails sur un livre non lu |

---

## Attention

- **Accroche :** Peser ce qui compte
- **Analogie :** Comme un régisseur de théâtre qui braque son projecteur sur le comédien qui aide à comprendre la réplique qu'on vient d'entendre. Même si l'indice important est apparu trois scènes plus tôt, au fond de la scène, le projecteur y saute directement au lieu d'illuminer chaque comédien un par un.
- **Apport clé :** Aide une IA à comprendre ce que signifie vraiment un mot ou un détail en le reliant directement aux bons indices, où qu'ils soient dans le message — le tout en une seule passe.
- **À ne pas confondre avec :** **Fenêtre de contexte** — la fenêtre de contexte est la quantité totale de texte qu'une IA peut garder « en tête » à la fois, tandis que l'attention décide quels morceaux, parmi ceux-là, comptent vraiment maintenant.

## Embeddings

- **Accroche :** Le sens comme coordonnées
- **Analogie :** Comme placer chaque livre d'une immense bibliothèque sur un plan où les livres qui parlent des mêmes idées se retrouvent côte à côte, même si leurs titres utilisent des mots totalement différents. Pour trouver des idées proches, on regarde les endroits voisins sur le plan au lieu de comparer les orthographes exactes.
- **Apport clé :** Permet à un ordinateur de mesurer à quel point deux idées se ressemblent — mots, images, code ou sons — simplement en comparant la distance entre leurs coordonnées sur le plan.
- **À ne pas confondre avec :** **Tokens** — les tokens sont les petits morceaux numérotés en lesquels une IA découpe le texte (comme des briques Lego), tandis que les embeddings sont les coordonnées qui capturent ce que ces morceaux veulent vraiment dire.

## RAG

- **Accroche :** Chercher avant de répondre
- **Analogie :** Comme passer un examen à livre ouvert où l'on tourne directement aux bonnes pages avant de répondre à chaque question, au lieu de deviner de mémoire. C'est toujours votre cerveau qui rédige la réponse, mais les faits viennent de vraies pages posées devant vous.
- **Apport clé :** Garde les réponses d'une IA exactes, à jour et appuyées sur des documents privés ou changeants — sans devoir ré-entraîner l'IA à partir de zéro.
- **À ne pas confondre avec :** **Fine-Tuning** — le fine-tuning ré-entraîne l'IA pour que les nouvelles habitudes deviennent une partie de sa mémoire, tandis que le RAG laisse l'IA telle quelle et lui tend des notes de référence au moment où vous posez la question.

## MCP

- **Accroche :** Standard de connexion universel
- **Analogie :** Comme l'USB-C pour les applications d'IA : au lieu de fabriquer un adaptateur sur mesure entre chaque IA et chaque application ou base de données, les deux côtés utilisent un standard de prise partagé. Une fois qu'une application parle MCP, elle se branche directement sur n'importe quel outil, système de fichiers ou service compatible MCP.
- **Apport clé :** Évite aux développeurs de reconstruire des connexions sur mesure à partir de zéro, pour que les outils d'IA et les applications courantes se branchent facilement les uns aux autres.
- **À ne pas confondre avec :** **Appel d'outil (tool calling)** — l'appel d'outil est la capacité d'une IA à demander à un ordinateur d'exécuter une action précise (comme vérifier la météo), tandis que MCP est le standard de prise partagé qui permet à n'importe quelle IA de découvrir et connecter des outils et données externes.

## Skills

- **Accroche :** Mode d'emploi à la demande
- **Analogie :** Comme un cuisinier polyvalent qui regarde une commande et ne sort la fiche recette du chef spécialiste que lorsqu'on commande ce plat — avec les étapes de préparation, les astuces de cuisson et le dressage. Il n'a pas mémorisé chaque spécialité à l'avance ; il sort le bon mode d'emploi au moment où on en a besoin.
- **Apport clé :** Regroupe des instructions d'expert étape par étape pour qu'une IA réussisse des tâches délicates de façon fiable, sans devoir intégrer chaque règle dans ses instructions en permanence.
- **À ne pas confondre avec :** **MCP** — MCP donne à la cuisine ses outils et ses ingrédients (*ce que* l'IA peut atteindre), tandis que les Skills sont les fiches recettes (*comment* bien faire le travail).

## Harness

- **Accroche :** Exécute, guide et limite
- **Analogie :** Comme le cockpit et les commandes de sécurité construits autour d'un réacteur d'avion : le réacteur donne la puissance brute, tandis que le cockpit gère le carburant, les cartes, les limites de vitesse et les corrections de cap quand ça secoue. Sans lui, vous avez juste de la puissance brute sur le tarmac ; avec lui, vous pouvez vraiment voler du décollage à l'atterrissage.
- **Apport clé :** Transforme un cerveau d'IA brut en assistant fiable en gérant ses actions étape par étape, sa mémoire, ses règles de sécurité et ses vérifications d'erreurs.
- **À ne pas confondre avec :** **Modèle** — le modèle est le cerveau de l'IA qui génère la prochaine réponse, tandis que le harness est le logiciel qui l'entoure : il lui fournit le contexte, connecte ses outils, applique les règles de sécurité et le maintient sur la bonne voie.

## Fine-Tuning

- **Accroche :** Entraînement spécialisé supplémentaire
- **Analogie :** Comme un médecin qui a déjà fini ses études de médecine et suit une spécialisation supplémentaire pour devenir chirurgien cardiaque. Au lieu de consulter un manuel avant chaque geste, il développe des réflexes spécialisés grâce à une pratique ciblée.
- **Apport clé :** Intègre un style, un ton ou une spécialité précise directement dans une IA existante, pour qu'elle traite ce type de travail plus vite et de façon plus régulière.
- **À ne pas confondre avec :** **RAG** — le RAG laisse l'IA inchangée et lui tend des notes de référence au moment de la question, tandis que le fine-tuning donne à l'IA un entraînement supplémentaire pour que ces nouvelles habitudes deviennent innées.

## Grounding

- **Accroche :** Ancré dans le réel
- **Analogie :** Comme un journaliste qui appuie chaque affirmation de son article sur un vrai document, une photo ou une citation directe au lieu d'écrire de mémoire. Peu importe à quel point le récit sonne bien, chaque fait reste attaché à une preuve que vous pouvez réellement vérifier.
- **Apport clé :** Garde les réponses d'une IA ancrées dans des faits réels et vérifiables — ça réduit les affirmations inventées et facilite la vérification des sources.
- **À ne pas confondre avec :** **RAG** — le RAG est une technique précise (*chercher* dans des documents externes), tandis que le grounding est l'objectif plus large d'attacher les réponses à des preuves du monde réel — que ce soit via le RAG, la recherche web, des calculatrices ou des données de capteurs en direct.

## Sandbox

- **Accroche :** Environnement isolé et sûr
- **Analogie :** Comme une boîte à gants scellée dans un laboratoire de chimie, où le chimiste mélange des produits risqués à travers des gants en caoutchouc intégrés. Même si ça étincelle ou que ça déborde à l'intérieur, la paroi de verre garde le reste du laboratoire complètement sain et sauf.
- **Apport clé :** Permet à un programme ou à une IA d'exécuter du code et de tester des fichiers non fiables librement, tout en contenant les dégâts si quelque chose plante ou tourne mal.
- **À ne pas confondre avec :** **Harness** — le harness exécute, guide et limite le plan global de l'IA, tandis que la sandbox est la pièce verrouillée où les actions risquées se déroulent sans danger.

## Inférence

- **Accroche :** Exécuter l'IA entraînée
- **Analogie :** Comme un pianiste qui donne un concert après des mois de pratique. La pratique, c'est là qu'il a appris à jouer ; le concert, c'est simplement utiliser ces compétences déjà apprises pour jouer la musique devant soi.
- **Apport clé :** Transforme une IA fraîchement entraînée en quelque chose d'utile — générer des réponses, des traductions, des images ou des prédictions chaque fois que vous lui donnez une nouvelle entrée.
- **À ne pas confondre avec :** **Entraînement** (et **Fine-Tuning**) — l'entraînement est le temps de pratique où l'IA apprend et change réellement, tandis que l'inférence est le moment du spectacle où elle reste figée et utilise ce qu'elle a déjà appris pour vous répondre.

## Hallucination

- **Accroche :** Inventer avec assurance
- **Analogie :** Comme un acteur d'improvisation à qui on pose une question sur un livre qu'il n'a jamais lu, et qui invente avec fluidité des rebondissements, des noms de personnages et des citations sans marquer un temps d'arrêt. Il a l'air sûr de lui à 100 % parce que son but est de faire avancer la scène, pas de vérifier ce qui est vrai.
- **Apport clé :** Savoir que ça arrive change votre façon d'utiliser l'IA — vous traitez les réponses fluides et assurées comme un brouillon, jusqu'à ce que vous les ayez vérifiées avec de vraies sources, des outils ou des tests.
- **À ne pas confondre avec :** **Mensonge** — mentir, c'est connaître la vérité et choisir de la cacher volontairement, tandis qu'une IA qui hallucine n'a aucune intention de vous tromper : elle devine juste les mots qui sonnent le plus naturels, même quand ils sont faux.
