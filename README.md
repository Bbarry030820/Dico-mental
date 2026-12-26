# Dico-mental

Une bibliothèque personnelle de concepts complexes distillés en **accroches de 3 à 5 mots** et **analogies concrètes** — conçue pour comprendre en profondeur et poser des frontières mentales claires.

## Format des fiches

Chaque fiche de concept suit la même structure en quatre parties :

- **Accroche :** 3 à 5 mots, fonctionnels et valables même dans les cas limites (décrit ce que le concept *fait*, jamais une liste de composants).
- **Analogie :** 1 à 2 phrases qui relient le mécanisme central à une situation concrète du quotidien.
- **Apport clé :** 1 phrase sur ce que la compréhension du concept débloque.
- **À ne pas confondre avec :** le concept voisin le plus proche plus une distinction en 1 ligne.

## Conventions

1. Garder chaque accroche entre 3 et 5 mots et résistante aux cas limites.
2. Écrire dans un français simple et naturel, accessible aux ados et aux grands débutants — sans jargon inexpliqué, et sans parler au lecteur comme à un enfant. Employer le registre « on » / impersonnel, des phrases courtes et des ouvertures variées (ne pas commencer chaque analogie par « Comme »).
3. Tenir à jour le tableau récapitulatif en haut de chaque fichier domaine (et le tableau `Domaines` ci-dessous) à chaque ajout ou modification d'un concept.

## Domaines

| Domaine | Fichier | Concepts |
| --- | --- | --- |
| IA | [ia/concepts-cles.md](ia/concepts-cles.md) | Attention, Embeddings, RAG, MCP, Skills, Harness, Fine-Tuning, Grounding, Sandbox, Inférence, Hallucination |
| Informatique | [informatique/concepts-cles.md](informatique/concepts-cles.md) | Récursivité, Hachage, Notation Big-O, Cache, Concurrence |
| Java | [java/concepts-cles.md](java/concepts-cles.md) | JVM, Classe, Objet, Encapsulation, Héritage, Polymorphisme, Interface, Exception, Ramasse-miettes, Génériques, Classe abstraite, Constructeur, Statique, Package, Collections, Lambda, Stream, Optional, Thread, Annotation, Bytecode, Type primitif, Final, Enum, Record, Immutabilité, Pool de chaînes, Surcharge, Redéfinition, Synchronisation |
| Design Patterns | [design-patterns/concepts-cles.md](design-patterns/concepts-cles.md) | Singleton, Factory Method, Builder, Adapter, Decorator, Facade, Proxy, Observer, Strategy, Template Method, Abstract Factory, Prototype, Bridge, Composite, Flyweight, Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, State, Visitor |

## Interface de recherche

Lancez le serveur local pour rechercher dans les concepts directement depuis vos fichiers Markdown, dans le navigateur :

```sh
python3 serve.py --open
```

La page lit automatiquement chaque fichier `.md` de domaine (et fonctionne aussi sur n'importe quel hébergeur statique comme GitHub Pages en lisant le tableau `Domaines` ci-dessus).
