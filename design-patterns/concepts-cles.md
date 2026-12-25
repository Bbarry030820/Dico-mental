# Concepts clés des Design Patterns

## Résumé

| Concept | Accroche | Ancre d'analogie |
| --- | --- | --- |
| [Singleton](#singleton) | Une instance unique contrôlée | Le directeur unique de l'école que tout le monde contacte |
| [Factory Method](#factory-method) | Déléguer la création des objets | Commander au pizzaiolo qui prépare selon la recette |
| [Builder](#builder) | Assembler un objet étape par étape | Composer son burger au traiteur, ingrédient par ingrédient |
| [Adapter](#adapter) | Rendre compatible l'incompatible | L'embout de conversion pour tuyau d'arrosage au filetage différent |
| [Decorator](#decorator) | Ajouter des responsabilités à la volée | Les ajouts successifs sur un café : lait, puis chantilly |
| [Facade](#facade) | Un guichet unique pour un système complexe | La réception d'hôtel qui coordonne cuisine, ménage et maintenance |
| [Proxy](#proxy) | Contrôler l'accès à un objet | Le gardien d'immeuble qui filtre les visiteurs |
| [Observer](#observer) | Notifier les abonnés d'un changement | La newsletter du magasin qui prévient tous les abonnés |
| [Strategy](#strategy) | Changer d'algorithme à la volée | Choisir voiture, métro ou vélo selon le jour pour aller au travail |
| [Template Method](#template-method) | Squelette fixe, étapes variables | Le lotisseur qui impose l'ordre de construction, pas les matériaux |

---

## Singleton

- **Accroche :** Une instance unique contrôlée
- **Analogie :** Dans une école, il n'y a qu'un seul directeur à la fois : professeurs et élèves s'adressent tous à la même personne, et personne n'en nomme un deuxième dans son coin. Le Singleton garantit qu'une classe n'a qu'un seul objet, avec un point d'accès global.
- **Apport clé :** Une ressource partagée — configuration, connexion, registre — existe en un seul exemplaire, évitant les états incohérents entre copies multiples.
- **À ne pas confondre avec :** **Statique**. Les membres statiques appartiennent à la classe sans contrôler le nombre d'instances ; le Singleton verrouille activement la création pour n'autoriser qu'un seul objet.

## Factory Method

- **Accroche :** Déléguer la création des objets
- **Analogie :** À la pizzeria, on ne mélange pas la pâte soi-même : on annonce « une reina, une végétarienne » et le pizzaiolo prépare chaque pizza selon la recette correspondante. Le client demande un type, la factory renvoie l'objet prêt.
- **Apport clé :** Le code client ne connaît pas les classes concrètes : il demande un type abstrait et reçoit l'instance appropriée, ce qui facilite l'ajout de nouveaux types.
- **À ne pas confondre avec :** **Builder**. La factory crée l'objet en une seule étape en choisissant la variante ; le builder laisse le client assembler lui-même un objet complexe étape par étape.

## Builder

- **Accroche :** Assembler un objet étape par étape
- **Analogie :** Chez le traiteur, on compose son burger en choisissant le pain, puis la viande, puis les sauces, une décision à la fois, plutôt que d'avaler un bloc prédéfini. Le builder permet de construire un objet complexe par étapes nommées et lisibles.
- **Apport clé :** Fini les constructeurs à dix paramètres dont la moitié sont `null` : chaque étape de construction est explicite et on ne passe que ce qui est nécessaire.
- **À ne pas confondre avec :** **Factory Method**. La factory décide seule quelle variante créer d'un coup ; le builder donne au client le contrôle de l'assemblage, étape par étape.

## Adapter

- **Accroche :** Rendre compatible l'incompatible
- **Analogie :** Un tuyau d'arrosage français ne se visse pas sur un robinet américain au filetage différent : on intercale un embout de conversion. L'adapter convertit les appels d'une interface vers une autre sans modifier aucun des deux codes.
- **Apport clé :** Du code existant ou une bibliothèque externe s'intègrent dans le programme sans réécriture, même quand leurs interfaces ne correspondent pas.
- **À ne pas confondre avec :** **Decorator**. L'adapter convertit une interface pour la rendre compatible ; le decorator enrichit un objet de nouvelles responsabilités tout en gardant la même interface.

## Decorator

- **Accroche :** Ajouter des responsabilités à la volée
- **Analogie :** Commander un café, puis ajouter du lait, puis de la chantilly : chaque ajout enveloppe le précédent sans changer le café de base. Le decorator empile des comportements sur un objet sans modifier sa classe.
- **Apport clé :** Des fonctionnalités s'ajoutent ou se retirent dynamiquement à l'exécution, sans créer une sous-classe pour chaque combinaison possible.
- **À ne pas confondre avec :** **Adapter**. L'adapter traduit entre deux interfaces différentes ; le decorator garde la même interface et ajoute des couches de comportement.

## Facade

- **Accroche :** Un guichet unique pour un système complexe
- **Analogie :** À l'hôtel, on ne contacte pas séparément la cuisine, le ménage et la maintenance : on appelle la réception, qui coordonne tout. La facade offre un point d'entrée simple qui masque la complexité d'un sous-système.
- **Apport clé :** Le code client devient lisible et découplé : il parle à une interface unique au lieu de manipuler des dizaines de classes techniques.
- **À ne pas confondre avec :** **Adapter**. L'adapter rend une interface compatible avec une autre ; la facade simplifie l'accès à tout un ensemble de composants sans chercher à les rendre compatibles.

## Proxy

- **Accroche :** Contrôler l'accès à un objet
- **Analogie :** Le gardien d'un immeuble filtre les visiteurs avant de les laisser monter auprès du résident : il vérifie l'identité, journalise l'entrée, parfois refuse. Le proxy intercepte les appels pour ajouter un contrôle avant d'atteindre l'objet réel.
- **Apport clé :** On ajoute de la paresse (chargement à la demande), de la sécurité ou de la journalisation sans changer l'interface de l'objet ni son code.
- **À ne pas confondre avec :** **Decorator**. Le decorator ajoute des fonctionnalités métier ; le proxy contrôle l'accès à l'objet (qui, quand, comment) sans enrichir son comportement.

## Observer

- **Accroche :** Notifier les abonnés d'un changement
- **Analogie :** En s'abonnant à la newsletter d'un magasin, on reçoit un mail à chaque nouveau produit sans que le magasin compose dix numéros de téléphone. L'observer maintient une liste de dépendants et les prévient automatiquement quand son état change.
- **Apport clé :** Des objets réagissent aux changements d'un autre sans être couplés à lui : le sujet ne connaît qu'une interface d'abonné, pas les classes concrètes.
- **À ne pas confondre avec :** **Strategy**. La strategy change l'algorithme d'un objet ; l'observer propage un changement d'état vers des objets dépendants.

## Strategy

- **Accroche :** Changer d'algorithme à la volée
- **Analogie :** Pour aller au travail, on choisit selon le jour : voiture, métro ou vélo. La destination ne change pas, seule la méthode change, et on peut en changer en cours de route. La strategy encapsule chaque algorithme dans sa propre classe interchangeable.
- **Apport clé :** Des algorithmes variants se sélectionnent à l'exécution sans conditionnelles dispersées dans le code client, et s'ajoutent sans modifier l'existant.
- **À ne pas confondre avec :** **Template Method**. La strategy change l'algorithme entier ; la template method impose le squelette de l'algorithme et ne laisse varier que certaines étapes.

## Template Method

- **Accroche :** Squelette fixe, étapes variables
- **Analogie :** Le lotisseur impose l'ordre de construction d'une maison — fondations, murs, toit — mais chaque propriétaire choisit ses matériaux et ses finitions. La template method définit le squelette d'un algorithme dans une classe parent et laisse les sous-classes remplir certaines étapes.
- **Apport clé :** La structure commune d'un algorithme se réutilise sans duplication, tout en garantissant que les étapes obligatoires restent dans le bon ordre.
- **À ne pas confondre avec :** **Strategy**. La template method fixe le squelette et fait varier des étapes par héritage ; la strategy change tout l'algorithme par composition.
