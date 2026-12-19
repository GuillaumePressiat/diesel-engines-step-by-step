# Moteur thermique, pas à pas

*Combustion engine, step by step · Der Verbrennungsmotor, Schritt für Schritt*

*[English below](#english) · Deutsch: siehe englische Fassung*

Petit site web statique qui explique le fonctionnement d'un moteur thermique de bout en bout, accompagné de vues 3D interactives inspirées des moteurs diesel BMW B47 (4 cylindres) et B57 (6 cylindres), et d'une chaîne de transmission de type F30. Disponible en français, anglais et allemand.

## Un side project, fait avec Claude

Ce dépôt est un **projet personnel**, mené sur mon temps libre, **par curiosité**. Il n'a aucun lien avec mon activité professionnelle ni avec mon employeur.

Le site, le code et les maquettes 3D ont été **réalisés avec Claude**, l'assistant IA d'Anthropic. J'ai défini le contenu attendu, orienté les choix, relu et corrigé, mais une grande partie du texte et du code a été générée par l'IA.

L'objectif était double :

- tester ce qu'un assistant IA permet de produire aujourd'hui sur un sujet technique ;
- explorer des **aspects didactiques** : comment rendre compréhensible le fonctionnement d'un moteur mécanique (cycle à quatre temps, distribution, injection, suralimentation, transmission jusqu'aux roues) en combinant texte progressif et manipulation 3D.

## Avertissements

**Pas de lien avec BMW.** Ce projet n'est ni affilié, ni approuvé, ni sponsorisé par BMW AG. « BMW », « B47 », « B57 » et « F30 » sont cités uniquement pour désigner les moteurs et le véhicule qui ont servi de référence. BMW est une marque déposée de BMW AG.

**Maquettes schématiques.** Les vues 3D sont des reconstitutions simplifiées construites à partir de formes géométriques. Elles ne reproduisent aucun plan, fichier CAO ou document constructeur, et leurs proportions, cotes et détails ne sont pas fidèles aux pièces réelles.

**Exactitude technique non garantie.** Le contenu, en partie généré par IA, peut contenir des erreurs ou des simplifications. Il a une visée pédagogique et **ne doit pas servir de référence pour l'entretien, le diagnostic ou la réparation** d'un véhicule. Pour cela, consulter la documentation du constructeur ou un professionnel. Les corrections sont bienvenues (issues ou pull requests).

## Utilisation

Le site est entièrement statique (HTML, CSS, JavaScript), sans étape de construction. Pour le publier, activer GitHub Pages sur la branche principale, dossier racine. Pour le consulter en local, lancer un petit serveur à la racine du dépôt (`python3 -m http.server`) puis ouvrir http://localhost:8000.

```
index.html          page principale (FR, EN, DE ; ?lang=en ou ?lang=de dans l'adresse)
b47/  b57/          maquettes 3D des deux moteurs
transmission/       vue 3D de la chaîne de transmission
fonts/  vendor/     polices et three.js, inclus dans le dépôt
```

Le site ne contient ni cookies, ni outil de mesure d'audience, et ne charge aucune ressource externe. Seul le choix de langue est gardé dans le navigateur (stockage local).

## Licence et crédits

- Code : licence MIT, voir [`LICENSE`](LICENSE).
- Textes et illustrations : licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr).
- Composants tiers inclus dans le dépôt, sous leur propre licence :
  - polices Barlow Condensed et IBM Plex Sans, SIL Open Font License 1.1, voir `fonts/OFL-*.txt` ;
  - three.js r128 et OrbitControls, licence MIT, voir `vendor/LICENSE-three.js.txt`.

Une partie du contenu ayant été générée par IA, il est possible qu'elle ne soit pas protégeable par le droit d'auteur. Les licences ci-dessus s'appliquent dans la mesure des droits existants.

Auteur : Guillaume Pressiat

---

## English

**Combustion engine, step by step.** A small static website explaining how an internal combustion engine works from end to end, with interactive 3D views inspired by the BMW B47 (4-cylinder) and B57 (6-cylinder) diesel engines and an F30-style drivetrain. Available in French, English and German.

**A side project, made with Claude.** This is a personal project, built in my spare time out of curiosity, unrelated to my job or employer. The site, code and 3D models were made with Claude, Anthropic's AI assistant: I set the goals, steered the choices, reviewed and corrected, but much of the text and code was AI-generated. The aim was to see what an AI assistant can produce on a technical topic, and to explore teaching approaches for explaining how a mechanical engine works by combining step-by-step text with hands-on 3D.

**Disclaimers.** Not affiliated with, endorsed or sponsored by BMW AG; "BMW", "B47", "B57" and "F30" are used only to identify the reference engines and vehicle, and BMW is a registered trademark of BMW AG. The 3D views are simplified geometric reconstructions, not based on any manufacturer drawing or CAD data, and are not dimensionally accurate. The content may contain errors and is not a reference for maintenance, diagnosis or repair. Corrections are welcome.

**License.** Code under MIT, text and illustrations under CC BY 4.0, bundled third-party components under their own licenses (see above). No cookies, no analytics, no external resources.
