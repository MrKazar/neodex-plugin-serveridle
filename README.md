# Server Idle

Un jeu idle de gestion de serveurs. Tu pars d'une petite baie et de quelques composants d'occasion, et tu finis avec un datacenter refroidi à l'azote liquide.

*English version: [README.en.md](README.en.md)*

## Le jeu

- **4 générations de racks** : chaque rack terminé débloque le suivant, plus grand, plus puissant et plus gourmand.
- **CPU, GPU, NPU et RAM**, chacun avec son emplacement et ses limites réalistes : cœurs, fréquence, cache, mémoire vidéo, latence, et son refroidissement (radiateur, watercooling, immersion, immersion diphasique, cryogénie). Le matériel change d'aspect à chaque amélioration.
- **Alimentation et refroidissement** du rack : certifications 80+, 48 V puis 380 V continu, pile à hydrogène ; groupes froids, échangeur, réservoir d'azote.
- **Clients** : des commandes à honorer avant l'échéance, des clients fidèles, des contrats SLA et une réputation.
- **Électricité** : heures creuses et pleines, panneaux solaires, contrat vert, délestage.
- **Pannes et incidents** : usure, garantie, canicule, coupure de courant (onduleur, groupe électrogène), attaques DDoS.
- **Équipe** : deux ingénieurs qui entretiennent et reconstruisent le matériel tout seuls, et un agent marketing qui attire les clients.
- **Recherche, salle serveur** (allées chaudes et froides), **graphes**, **vue thermique** et **prestige** : revends ton datacenter pour repartir avec un bonus permanent.
- Le premier rack se finit en une vingtaine de minutes, le jeu complet en une cinquantaine d'heures. Les gains continuent hors ligne (8 heures au plus).

## Commandes

- **Clic** : acheter, améliorer, ouvrir la fiche d'un composant.
- **1**, **2**, **3**, **4** : acheter un CPU, un GPU, un NPU ou une RAM.
- **U** : l'amélioration la moins chère du rack.
- **P** / **C** : alimentation / refroidissement.
- **Tab** : rack suivant.
- **R**, **S**, **D**, **G**, **E** : écrans racks, salle, recherche, graphes, équipe.
- **T** : vue thermique. **Échap** : retour.

## Sauvegarde

La partie est gardée dans le dossier du plugin toutes les 10 secondes et synchronisée par NeoDex : l'appareil qui a joué le plus récemment gagne.

## Technique

Le jeu est écrit en Rust (moteur de rendu maison, wgpu) et compilé en WebAssembly ; il dessine en WebGL2 dans le canvas du plugin. `index.js` contient le moteur compilé et l'amorce générée par wasm-bindgen. Il ne demande que l'autorisation `storage` et n'utilise pas Internet.

Quand NeoDex est en anglais, le jeu s'affiche en anglais : avant le démarrage, l'amorce remplace en mémoire chaque texte français du moteur par sa traduction (table `SI_EN` dans `index.js`).
