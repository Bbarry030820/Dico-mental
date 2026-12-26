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
| [Abstract Factory](#abstract-factory) | Créer des familles cohérentes | La collection de meubles dont tous les éléments vont ensemble |
| [Prototype](#prototype) | Créer en copiant l'existant | La photocopie d'une fiche déjà remplie |
| [Bridge](#bridge) | Séparer abstraction et implémentation | Le corps de stylo et ses recharges interchangeables |
| [Composite](#composite) | Traiter feuilles et groupes uniformément | La playlist qui contient des morceaux ou d'autres playlists |
| [Flyweight](#flyweight) | Partager l'état commun | Les croix et ronds partagés d'une grille de morpion |
| [Chain of Responsibility](#chain-of-responsibility) | Transmettre la demande en chaîne | La demande de congé relayée du chef au directeur |
| [Command](#command) | Transformer une demande en objet | Le bon de commande qui attend en cuisine |
| [Interpreter](#interpreter) | Évaluer les phrases d'un langage | Les cartes-mots assemblées en phrase |
| [Iterator](#iterator) | Parcourir sans révéler le rangement | L'audioguide qui présente les œuvres une par une |
| [Mediator](#mediator) | Centraliser les interactions entre objets | La tour de contrôle qui coordonne les avions |
| [Memento](#memento) | Sauvegarder et restaurer l'état | La sauvegarde manuelle d'une partie de jeu |
| [State](#state) | Changer de comportement selon l'état | Le distributeur qui attend carte, code ou retrait |
| [Visitor](#visitor) | Ajouter des opérations de l'extérieur | Le diagnostic adapté à chaque appareil de l'atelier |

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

## Abstract Factory

- **Accroche :** Créer des familles cohérentes
- **Analogie :** Chez un fabricant de meubles, une collection scandinave réunit table, chaises et lampes prévues pour aller ensemble ; une collection industrielle propose un autre ensemble cohérent. L'abstract factory fournit toute une famille d'objets compatibles sans que le client connaisse leurs classes concrètes.
- **Apport clé :** Le code client peut changer de famille d'implémentations sans modifier sa logique, avec la garantie que les objets utilisés ensemble restent compatibles.
- **À ne pas confondre avec :** **Factory Method**. La factory method crée un produit par une méthode spécialisée ; l'abstract factory fournit plusieurs produits apparentés destinés à fonctionner ensemble.

## Prototype

- **Accroche :** Créer en copiant l'existant
- **Analogie :** Pour préparer dix fiches identiques, on photocopie un modèle déjà rempli puis on change seulement le nom, au lieu de tout réécrire. Le prototype crée un nouvel objet en copiant un exemplaire existant, puis on adapte la copie.
- **Apport clé :** Des objets complexes se multiplient sans reconstruire toute leur configuration ni multiplier les classes responsables de leur création.
- **À ne pas confondre avec :** **Builder**. Le builder assemble un objet étape par étape ; le prototype part d'une copie déjà initialisée.

## Bridge

- **Accroche :** Séparer abstraction et implémentation
- **Analogie :** Un stylo accepte différentes recharges sans que son corps doive être réinventé : l'ensemble et le mécanisme d'écriture peuvent évoluer séparément. Le bridge sépare de la même façon une abstraction de son implémentation.
- **Apport clé :** Une interface et ses implémentations évoluent indépendamment, sans explosion de sous-classes pour chaque combinaison.
- **À ne pas confondre avec :** **Adapter**. L'adapter connecte après coup deux interfaces incompatibles ; le bridge sépare dès la conception ce qui doit pouvoir varier indépendamment.

## Composite

- **Accroche :** Traiter feuilles et groupes uniformément
- **Analogie :** Une playlist peut contenir des chansons ou d'autres playlists ; pour connaître sa durée totale, on additionne les durées de chaque élément sans traitement particulier. Le composite applique la même interface à un objet seul et à un groupe d'objets.
- **Apport clé :** Les structures imbriquées se parcourent avec du code simple, sans multiplier les cas particuliers pour les groupes et les éléments.
- **À ne pas confondre avec :** **Decorator**. Le decorator ajoute des responsabilités autour d'un objet ; le composite organise des objets en arbre derrière une interface commune.

## Flyweight

- **Accroche :** Partager l'état commun
- **Analogie :** Sur une immense grille de morpion, toutes les cases peuvent partager les mêmes dessins de croix et de ronds ; seule leur position change. Le flyweight partage ces données identiques au lieu de les copier dans chaque objet.
- **Apport clé :** Un très grand nombre d'objets apparentés reste léger en mémoire, car leurs données communes ne sont stockées qu'une fois.
- **À ne pas confondre avec :** **Prototype**. Le prototype duplique un objet existant ; le flyweight évite les doublons en partageant ce qui est identique.

## Chain of Responsibility

- **Accroche :** Transmettre la demande en chaîne
- **Analogie :** Dans une entreprise, une demande de congé passe par le chef d'équipe, puis par le directeur si nécessaire : chacun peut la traiter ou la transmettre. La chain of responsibility fait circuler une demande jusqu'à ce qu'un maillon la prenne en charge.
- **Apport clé :** L'émetteur ne connaît pas le destinataire final : on ajoute ou réordonne les traitements sans modifier le code qui formule la demande.
- **À ne pas confondre avec :** **Observer**. L'observer notifie tous les abonnés ; la chain of responsibility transmet une demande le long d'une chaîne, où un maillon peut la traiter.

## Command

- **Accroche :** Transformer une demande en objet
- **Analogie :** Au restaurant, le serveur transmet un bon qui contient la demande du client : il peut attendre en cuisine, être retrouvé ou être annulé. La command représente une action à exécuter sous forme d'objet autonome.
- **Apport clé :** Les actions deviennent stockables, transmissibles, journalisables et annulables, puisqu'elles sont manipulées comme des objets.
- **À ne pas confondre avec :** **Strategy**. La strategy choisit comment exécuter un algorithme ; la command représente quoi faire, parfois pour plus tard ou pour permettre une annulation.

## Interpreter

- **Accroche :** Évaluer les phrases d'un langage
- **Analogie :** Avec des cartes « chat », « mange » et « souris », on compose une phrase dont le sens dépend des cartes et de leur ordre. L'interpreter représente les règles d'un petit langage par des objets capables d'évaluer une phrase.
- **Apport clé :** Un langage métier — expressions, règles ou requêtes — devient exécutable sans écrire un analyseur monolithique.
- **À ne pas confondre avec :** **Composite**. Le composite organise des objets en arbre ; l'interpreter utilise souvent une telle structure pour représenter et évaluer une grammaire.

## Iterator

- **Accroche :** Parcourir sans révéler le rangement
- **Analogie :** Dans un musée, l'audioguide présente les œuvres une par une sans demander au visiteur de connaître le plan des réserves. L'iterator parcourt une collection sans révéler comment ses éléments sont rangés.
- **Apport clé :** Le même code de parcours fonctionne sur des listes, des arbres ou d'autres structures sans dépendre de leur organisation interne.
- **À ne pas confondre avec :** **Stream**. Le stream enchaîne des traitements sur les données ; l'iterator donne simplement accès aux éléments successivement, sans exposer la collection.

## Mediator

- **Accroche :** Centraliser les interactions entre objets
- **Analogie :** Dans une tour de contrôle, les avions ne se coordonnent pas tous directement : ils passent par le contrôleur, qui organise les atterrissages. Le mediator centralise les échanges entre objets au lieu de multiplier leurs références croisées.
- **Apport clé :** Les dépendances croisées diminuent : une règle de coordination peut évoluer sans imposer de modifier chaque objet participant.
- **À ne pas confondre avec :** **Facade**. La facade simplifie l'accès à un sous-système ; le mediator coordonne les interactions entre des objets qui collaborent.

## Memento

- **Accroche :** Sauvegarder et restaurer l'état
- **Analogie :** Dans un jeu vidéo, une sauvegarde manuelle conserve la partie à un instant précis pour y revenir plus tard, sans réécrire le programme. Le memento garde un instantané de l'état d'un objet afin de le restaurer ensuite.
- **Apport clé :** On peut créer des points de restauration ou revenir en arrière sans exposer les détails internes de l'objet.
- **À ne pas confondre avec :** **Command**. La command représente une action à exécuter ou annuler ; le memento conserve un instantané de l'état pour le restaurer.

## State

- **Accroche :** Changer de comportement selon l'état
- **Analogie :** Un distributeur automatique ne réagit pas pareil selon qu'il attend une carte, un code ou un retrait : chaque étape autorise des actions différentes. Le state confie ces comportements à un objet qui représente l'état courant.
- **Apport clé :** Les longs enchaînements de conditions liés à l'état sont remplacés par des comportements localisés, plus faciles à faire évoluer.
- **À ne pas confondre avec :** **Strategy**. La strategy choisit un algorithme interchangeable ; le state fait varier le comportement selon l'état interne de l'objet.

## Visitor

- **Accroche :** Ajouter des opérations de l'extérieur
- **Analogie :** Dans un atelier de réparation, chaque appareil accepte le diagnostic du technicien, qui applique le test correspondant à son type ; ajouter un contrôle ne modifie pas l'appareil. Le visitor ajoute ainsi une opération à une structure sans changer les classes de ses éléments.
- **Apport clé :** De nouvelles opérations s'ajoutent à une structure stable sans disperser leur code dans toutes les classes visitées.
- **À ne pas confondre avec :** **Composite**. Le composite décrit une structure d'objets imbriqués ; le visitor ajoute une opération externe à cette structure sans modifier ses éléments.
