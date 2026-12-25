# Concepts clés de l'IA

## Résumé

| Concept | Accroche | Ancre d'analogie |
| --- | --- | --- |
| [Attention](#attention) | Peser ce qui compte | Projecteur de théâtre qui suit l'acteur portant l'indice clé |
| [Embeddings](#embeddings) | Le sens comme coordonnées | Plan de bibliothèque où les idées proches partagent le même rayon |
| [RAG](#rag) | Chercher avant de répondre | Examen avec le cours autorisé |
| [MCP](#mcp) | Standard de connexion universel | L'USB-C des applications d'IA |
| [Skills](#skills) | Mode d'emploi à la demande | La fiche recette du spécialiste, sortie à la commande |
| [Harness](#harness) | Exécute, guide et limite | Le cavalier et les rênes qui guident le cheval |
| [Fine-Tuning](#fine-tuning) | Entraînement spécialisé supplémentaire | Le médecin qui se spécialise après ses études |
| [Grounding](#grounding) | Ancré dans le réel | Le journaliste qui appuie chaque fait sur une preuve |
| [Sandbox](#sandbox) | Environnement isolé et sûr | La boîte à gants scellée du laboratoire |
| [Inférence](#inférence) | Exécuter l'IA entraînée | Le concert après des mois de pratique |
| [Hallucination](#hallucination) | Inventer avec assurance | L'improvisateur crédible sur un livre qu'il n'a pas lu |

---

## Attention

- **Accroche :** Peser ce qui compte
- **Analogie :** Au théâtre, le projecteur n'éclaire pas toute la scène en permanence : il suit l'acteur qui porte la réplique importante. Si un indice utile est apparu trois scènes plus tôt, il y retourne directement, sans balayer les comédiens un par un.
- **Apport clé :** Une IA relie ainsi un mot aux bons indices, où qu'ils se trouvent dans le message, et comprend ce qu'il signifie vraiment dans ce contexte.
- **À ne pas confondre avec :** **Fenêtre de contexte**. La fenêtre de contexte, c'est la quantité de texte que l'IA peut garder « en tête » à la fois. L'attention, c'est ce qu'elle en fait : quels passages elle juge importants maintenant.

## Embeddings

- **Accroche :** Le sens comme coordonnées
- **Analogie :** Sur le plan d'une bibliothèque, les livres qui parlent des mêmes sujets se retrouvent dans les mêmes rayons, même quand leurs titres n'ont aucun mot en commun. Pour trouver une idée proche, on regarde les rayons voisins plutôt que d'épeler les titres.
- **Apport clé :** Un ordinateur compare des mots, des images ou des sons en mesurant la distance entre leurs coordonnées : plus c'est proche sur le plan, plus les idées se ressemblent.
- **À ne pas confondre avec :** **Tokens**. Les tokens sont les morceaux en lesquels l'IA découpe le texte, un peu comme des briques Lego. Les embeddings, ce sont les coordonnées qui disent ce que ces morceaux veulent dire.

## RAG

- **Accroche :** Chercher avant de répondre
- **Analogie :** Un examen avec le cours autorisé, en somme. Pour chaque question, on cherche la bonne page avant de répondre plutôt que de réciter de mémoire. La réflexion reste la nôtre, mais les faits viennent du document.
- **Apport clé :** Des réponses exactes et à jour, même quand elles s'appuient sur des documents privés qui évoluent, sans ré-entraîner le modèle.
- **À ne pas confondre avec :** **Fine-Tuning**. Là, on modifie le modèle en profondeur pour lui faire intégrer de nouvelles habitudes. Le RAG, lui, ne touche pas au modèle : il lui fournit juste des documents à consulter au moment de répondre.

## MCP

- **Accroche :** Standard de connexion universel
- **Analogie :** L'USB-C a réglé le problème des chargeurs propriétaires : un seul format de prise pour tous les appareils. MCP fait la même chose pour les IA. Une application qui parle MCP se branche sur n'importe quel outil compatible, sans adaptateur sur mesure à reconstruire à chaque fois.
- **Apport clé :** Fini la connexion différente à réinventer pour chaque couple IA-outil : applications d'IA et services courants se branchent avec le même standard.
- **À ne pas confondre avec :** **Appel d'outil (tool calling)**. L'appel d'outil, c'est le fait pour une IA de demander l'exécution d'une action précise, comme vérifier la météo. MCP, c'est le standard de prise qui lui permet de découvrir ces outils et de s'y connecter.

## Skills

- **Accroche :** Mode d'emploi à la demande
- **Analogie :** Un cuisinier polyvalent ne mémorise pas toutes les recettes du monde. Quand une commande arrive, il sort la fiche du chef spécialiste du plat demandé, avec les étapes et les astuces. Les skills fonctionnent pareil : le mode d'emploi sort au moment où on en a besoin.
- **Apport clé :** Une IA devient fiable sur des tâches délicates parce qu'elle suit des instructions d'expert étape par étape, sans qu'on doive lui répéter toutes les règles en permanence.
- **À ne pas confondre avec :** **MCP**. MCP fournit les outils et les ingrédients — ce que l'IA peut atteindre. Les skills sont les fiches recettes — comment bien faire le travail.

## Harness

- **Accroche :** Exécute, guide et limite
- **Analogie :** Un cheval a de la force, mais il ne choisit pas tout seul où aller. Le cavalier et ses rênes lui donnent une direction, fixent l'allure et l'empêchent de foncer dans un danger. Le harness joue ce rôle autour du modèle : il le guide, le limite et corrige sa route.
- **Apport clé :** Le harness transforme un modèle brut en assistant fiable : il gère les actions étape par étape, la mémoire, les règles de sécurité et la détection d'erreurs.
- **À ne pas confondre avec :** **Modèle**. Le modèle est le cerveau qui génère la réponse. Le harness est tout ce qui l'entoure : il lui donne le contexte, branche ses outils, applique les règles de sécurité et le garde sur la bonne voie.

## Fine-Tuning

- **Accroche :** Entraînement spécialisé supplémentaire
- **Analogie :** Un médecin déjà diplômé qui se spécialise en chirurgie cardiaque ne relit pas un manuel avant chaque geste : la pratique ciblée lui a donné des réflexes. Le fine-tuning, c'est cette spécialisation supplémentaire pour une IA déjà entraînée.
- **Apport clé :** Un style, un ton ou une spécialité s'intègrent directement au modèle, qui traite ce type de travail plus vite et de façon plus régulière.
- **À ne pas confondre avec :** **RAG**. Le RAG ne change pas le modèle : il lui tend des documents au moment de la question. Le fine-tuning, lui, ré-entraîne le modèle pour que les nouvelles habitudes fassent partie de ses réflexes.

## Grounding

- **Accroche :** Ancré dans le réel
- **Analogie :** Un journaliste sérieux n'écrit pas ses articles de mémoire : chaque affirmation s'appuie sur un document, une photo ou une citation vérifiable. Peu importe que le récit soit fluide, les faits restent attachés à des preuves qu'on peut contrôler.
- **Apport clé :** Les réponses restent ancrées dans des faits réels et vérifiables : moins d'affirmations inventées, et des sources faciles à contrôler.
- **À ne pas confondre avec :** **RAG**. Le RAG est une technique précise : aller chercher dans des documents externes. Le grounding est le but plus large : attacher les réponses à des preuves du monde réel, via le RAG, la recherche web, une calculatrice ou des capteurs.

## Sandbox

- **Accroche :** Environnement isolé et sûr
- **Analogie :** Dans une boîte à gants de laboratoire, le chimiste manipule des produits risqués à travers des gants en caoutchouc intégrés. Si ça étincelle ou déborde, la paroi de verre protège tout le reste du laboratoire.
- **Apport clé :** Un programme ou une IA peut exécuter du code et tester des fichiers douteux librement : si quelque chose plante, les dégâts restent contenus dans la boîte.
- **À ne pas confondre avec :** **Harness**. Le harness pilote le plan global de l'IA : il exécute, guide et limite. La sandbox est la pièce verrouillée où les actions risquées se déroulent sans danger.

## Inférence

- **Accroche :** Exécuter l'IA entraînée
- **Analogie :** Un pianiste en concert ne réapprend pas son morceau sur scène : des mois de pratique ont déjà fait le travail. L'inférence, c'est le concert. L'entraînement, c'était la pratique.
- **Apport clé :** Le modèle entraîné devient utile : il génère des réponses, des traductions, des images ou des prédictions à partir de nouvelles entrées.
- **À ne pas confondre avec :** **Entraînement** (et **Fine-Tuning**). Pendant l'entraînement, le modèle apprend et ses paramètres changent. Pendant l'inférence, il reste figé et utilise ce qu'il a déjà appris pour répondre.

## Hallucination

- **Accroche :** Inventer avec assurance
- **Analogie :** Un acteur d'improvisation interrogé sur un livre qu'il n'a jamais lu invente des rebondissements, des noms de personnages et des citations sans hésiter. Il est crédible parce que son rôle est de faire avancer la scène, pas de dire la vérité.
- **Apport clé :** Savoir que ce phénomène existe change l'usage qu'on fait de l'IA : une réponse fluide et assurée se traite comme un brouillon, à vérifier avec des sources, des outils ou des tests.
- **À ne pas confondre avec :** **Mensonge**. Mentir, c'est connaître la vérité et la cacher volontairement. Une IA qui hallucine n'a aucune intention de tromper : elle produit les mots qui sonnent les plus naturels, même quand ils sont faux.
