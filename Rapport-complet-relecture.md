## Vélo d'Appartement Connecté Simulant Production et Consommation d'Énergie

---

## 1. CONTEXTE ET PROBLÉMATIQUE

### 1.1 Contexte général

Monsieur Dimitri de Smet souhaite développer un prototype de vélo d'appartement connecté capable de simuler la production et la consommation d'énergie électrique. Ce projet a pour but d'être utilisé lors d'évènements technologiques et sportifs.

Le système doit permettre aux utilisateurs de visualiser en temps réel l'équivalence entre l'effort physique fourni et la consommation énergétique d'appareils du quotidien, transformant ainsi une activité sportive en une expérience interactive et éducative.

Une partie existe déjà, c'est une boîte en bois qui contient une batterie fictive. Sur cette boîte on retrouve une jauge du niveau de cette batterie. C'est cette batterie qui se fera chargé fictivement par l'énergie produite lors du pédalage sur le vélo.

Voici une photo de ce à quoi elle ressemble :

@Ajouter photo

### 1.2 Objectifs du projet

L'objectif principal est de concevoir et développer un **prototype fonctionnel** combinant :

- **Mesure et calcul** : calcul de la puissance de pédalage grâce à la cadence et le freinage magnétique. Cette étape se fera grâce aux mesures réalisées avec les pédales avec capteur de puissance qui seront ensuite remplacées par des pédales classiques.
- **Simulation énergétique** : gestion d'une batterie virtuelle dont le niveau varie en fonction de la production d'énergie mécanique et de la consommation simulée d'appareils électriques.
- **Interface d'affichage** : application affichée sur un écran externe, fonctionnant comme un compteur intelligent capable de présenter les données en temps réel.
- **Contrôle automatique de la résistance** : ajustement dynamique de la résistance magnétique pour maintenir une puissance optimale en fonction de la cadence de l'utilisateur.
- **Tests de performance** : possibilité de lancer un test FTP (Functional Threshold Power) standard permettant d'évaluer la performance maximale soutenable de l'utilisateur.

### 1.3 Contextes d'utilisation

Le système sera présenté comme vitrine pédagogique et démonstration technologique lors de manifestations et événements :

- 24h Vélo Louvain-la-Neuve
- Événements TI
- Foires scientifiques
- Fête de l'Iris
- I Love Science
- Printemps des Sciences (objectif de démonstration fin mars)
- ...

---

## 2. IDENTIFICATION DES INTERVENANTS

### 2.1 Client

**Client** : Monsieur de Smet Dimitri de l'EPHEC Louvain-la-Neuve, en rôle de client. Personne avec expertise informatique capable d'évaluer les choix techniques et de valider l'avancement.

### 2.2 Utilisateurs finaux

- Visiteurs d'événements (grand public de tous âges)
- Étudiants lors de démonstrations pédagogiques

---

## 3. BESOINS ET FONCTIONNALITÉS

Le projet est structuré en **quatre phases successives** (les phases 1 et 2 constituent le **MVP**).  
Les besoins sont regroupés par **EPIC** :
- **EPIC A — Page pédagogique (énergie)** : affichage de la production, consommation d'énergie, équivalences, sensibilisation.
- **EPIC B — Entraînement structuré (sans contrôle auto)** : sessions guidées et test FTP, avec résistance ajustée manuellement.
- **EPIC C — Simulation de parcours (avec contrôle auto)** : simulation de pente et adaptation automatique de la résistance.
- **EPIC D — Tests & finitions** : fréquence cardiaque, finition de la documentation.

---

### PHASE 1 : MVP (Page pédagogique + entraînement structuré de base)

**Objectif** : délivrer un prototype fonctionnel démontrant les capacités essentielles (mesure, affichage temps réel, contrôle manuel, simulation énergétique) ainsi que la création et implémentation d'un PCB.

#### EPIC A — Page pédagogique (énergie)

| US | User Story (format court) | Priorité | Complexité |
|----|----------------------------|----------|------------|
| US-001 | En tant qu’utilisateur, je veux voir ma cadence en temps réel afin de comprendre à quelle vitesse je pédale. | 100 | 25 |
| US-002 | En tant qu’utilisateur, je veux voir la puissance produite (W) afin de visualiser mon effort instantané. | 95 | 45 |
| US-003 | En tant qu’utilisateur, je veux voir le niveau d’une batterie virtuelle (%) afin de comprendre l’équilibre production/consommation. | 90 | 40 |
| US-004 | En tant qu’utilisateur, je veux voir l’énergie cumulée (Wh) afin de quantifier mon effort global. | 80 | 12 |
| US-005 | En tant qu’utilisateur, je veux voir le temps écoulé afin de suivre la durée de ma session. | 70 | 8 |
| US-006 | En tant qu’utilisateur, je veux voir le solde (production - consommation) afin de comprendre si la batterie virtuelle charge ou décharge. | 85 | 20 |
| US-007 | En tant qu’utilisateur, je veux voir des équivalences (usages du quotidien) afin d’avoir des repères concrets. | 88 | 28 |
| US-008 | En tant qu’utilisateur, je veux comparer « énergie IA » vs « énergie pédalée » afin de visualiser l’impact énergétique du numérique. | 75 | 30 |

#### EPIC B — Entraînement structuré (base, sans contrôle auto)

| US | User Story (format court) | Priorité | Complexité |
|----|----------------------------|----------|------------|
| US-009 | En tant qu’utilisateur, je veux régler manuellement la résistance afin d’adapter mon effort. | 95 | 35 |
| US-010 | En tant qu’utilisateur, je veux voir le niveau de résistance afin de connaître la difficulté actuelle. | 80 | 15 |
| US-011 | En tant qu’utilisateur, je veux un tableau de bord clair sur l’écran externe afin de comprendre rapidement les données principales. | 92 | 50 |
| US-012 | En tant qu’utilisateur, je veux démarrer/arrêter une session facilement afin de contrôler le début/fin des mesures. | 90 | 15 |

---

### PHASE 2 : MVP (Entraînements guidés + FTP + pédagogie)

**Objectif** : enrichir le MVP avec des entraînements guidés (sans contrôle auto de résistance) et un test FTP basique.

#### EPIC B — Entraînement structuré (guidé)

| US | User Story (format court) | Priorité | Complexité |
|----|----------------------------|----------|------------|
| US-201 | En tant qu’utilisateur, je veux choisir un mode d’entraînement prédéfini afin de suivre un effort guidé. | 90 | 38 |
| US-202 | En tant qu’utilisateur, je veux lancer un test FTP basique afin d’estimer ma puissance soutenable. | 100 | 65 |

#### EPIC A — Page pédagogique (compléments)

| US | User Story (format court) | Priorité | Complexité |
|----|----------------------------|----------|------------|
| US-203 | En tant qu’utilisateur, je veux une page pédagogique dédiée aux équivalences afin de comprendre les ordres de grandeur. | 85 | 28 |

---

### PHASE 3 : Simulation de parcours (contrôle auto de la résistance)

**Objectif** : ajouter l’immersion via un parcours virtuel et adapter **automatiquement** la résistance en fonction de la pente simulée.

#### EPIC C — Simulation de parcours

| US | User Story (format court) | Priorité | Complexité |
|----|----------------------------|----------|------------|
| US-301 | En tant qu’utilisateur, je veux visualiser un parcours 2D (distance/pente) afin de voir ma progression. | 80 | 78 |
| US-302 | En tant qu’utilisateur, je veux que la vitesse soit adapté par rapport à la pente/résistance utilisé pour ressentir le relief | 100 | 85 |
| US-303 | En tant qu’utilisateur, je veux simuler le parcours des 24h vélo afin de me projeter dans un événement réel. | 75 | 85 |

---

### PHASE 4 : Tests, fréquence cardiaque et finitions

**Objectif** : compléter l’aspect performance et finaliser un produit stable et démontrable.

#### EPIC D — Tests & fréquence cardiaque

| US | User Story (format court) | Priorité | Complexité |
|----|----------------------------|----------|------------|
| US-401 | En tant qu’utilisateur, je veux voir ma fréquence cardiaque en temps réel afin de mieux contrôler mon intensité. | 80 | 40 |
| US-402 | En tant qu’utilisateur, je veux réaliser un test combinant puissance et fréquence cardiaque afin d’évaluer ma performance. | 85 | 55 |

#### EPIC D — Finitions (robustesse / doc)

| US | User Story (format court) | Priorité | Complexité |
|----|----------------------------|----------|------------|
| US-403 | En tant qu’animateur, je veux une interface fluide, lisible et stable afin de l’utiliser sans souci devant un public. | 100 | 48 |
| US-404 | En tant que système, je veux gérer les erreurs et cas limites afin d’éviter les interruptions en démonstration. | 90 | 62 |
| US-405 | En tant qu’animateur/mainteneur, je veux une documentation claire afin d’installer, utiliser et dépanner le système. | 85 | 55 |


## 4. CONTRAINTES

### 4.1 Contraintes matérielles

- Vélo d'appartement ancien avec système de résistance magnétique (aimant) existant
- Capteurs de cadence et capteurs de puissance (pédales) pré-existants (utilisés temporairement pour calibration)
- Boîte en bois existante avec jauge de batterie fictive
- Écran embarqué pour affichage
- Une unité de calcul embarquée (type micro-ordinateur ou carte de développement) sera utilisée pour réaliser les acquisitions, les calculs et l'hébergement du site/application permettant l'affichage des données sur l'écran embarqué. 
- PCB custom à concevoir (machine fabrication disponible à l'EPHEC)

### 4.2 Contraintes temporelles

- Durée totale : 09/02/2026 à 24/05/2026 (~15 semaines)
- Points d'avancement : réunions hebdomadaires le vendredi à 11h

### 4.3 Contraintes techniques

- Technologies maintenables
- Latence d'affichage < 1 seconde
- La connexion aux données des capteurs se fait via un câble ethernet déjà existant. Ces données sont envoyé vers la "B-Watt" où se trouve une unité de calcul embarqué (à remplacer). Les différents calculs sont fait sur celui-ci.
- Communication en temps réel entre la partie calcul/commande et l’interface d’affichage (protocole à définir en phase d’analyse)
- Code versionnée avec Git

---

## 5. SPÉCIFICATIONS TECHNIQUES

### 5.1 Architecture générale

**Composants principaux** :
- Capteurs (cadence, puissance - dans un premier temps pour calibration)
- Plateforme de calcul locale (calculs + logique de contrôle)
- Moteur contrôlant l'aimant (PWM)
- Écran d'affichage
- PCB custom (interconnexion)

### 5.2 Flux de données

Capteurs → Plateforme de calcul locale → Calcul puissance/batterie → Contrôle aimant → Affichage écran

### 5.3 Plateforme de déploiement

- Hébergement en ligne de l'affichage
- Affichage sur écran externe (connexion directe a la plateforme de calcul)

---

## 6. ANALYSE DE SÉCURITÉ ET RGPD

### 6.1 Contexte

Système destiné à usage public et démonstratif. Enjeu de sécurité faible.

### 6.2 Données collectées

Les données sont uniquement traitées et affichées **en temps réel** :
- Performance de pédalage (cadence, puissance, énergie)
- Consommation énergétique (virtuelle ou réelle)
- Fréquence cardiaque (phase 4)

Aucune donnée personnelle (profil, mot de passe, historique) n’est prévue dans cette version.

### 6.3 Risques identifiés

- Dysfonctionnement du système de résistance (inconfort utilisateur, arrêt démonstration)
- Perte de communication entre composants (dégradation du temps réel)
- Affichage erroné (perte de crédibilité pédagogique)

---

## 7. MÉTHODOLOGIE ET GESTION DE PROJET

### 7.1 Approche méthodologique

**Agile/Scrum** :
- Chaque phase combine : planification - développement - validation
- Outil de suivi : GitHub Projects
- Versioning : Git avec commits réguliers
- Complexité : échelle 1-100 (1=trivial, 100=très complexe)

### 7.2 Phases de réalisation

> Les phases 1 et 2 constituent le **MVP** (objectif : démonstration fin mars).

| Phase | Nombre US | Complexité totale | Objectif |
|-------|----------:|------------------:|----------|
| **Phase 1 : MVP** | 12 | ~323 | Page pédagogique + entraînement structuré (base) |
| **Phase 2 : MVP** | 3 | ~131 | FTP + modes + pédagogie (compléments) |
| **Phase 3 : Parcours** | 3 | ~248 | Simulation de parcours et contrôle auto résistance (pente) |
| **Phase 4 : Tests & finitions** | 5 | ~260 | FC, tests, robustesse, documentation |

**TOTAL** : 23 US | Complexité cumulative : ~962

### 7.3 Points d'avancement et validation

- **Réunion hebdomadaire** : vendredi à 11h (présentation avancement, questions, ajustements)
- **Démonstrations fonctionnelles** : fin de chaque phase
- **Documentation progressive** : wiki github

### 7.4 Outils et infrastructure

- **Versioning** : Git/GitHub
- **Suivi tâches** : GitHub Projects
- **Communication** : réunions en personne ou Teams
- **Matériel** : vélo, écran, plateforme de calcul locale, machine PCB EPHEC

### 7.5 Calendrier prévisionnel

- **À partir du 09/02** : début de la phase d'analyse (besoins techniques, stratégie de calcul de puissance, stratégie de contrôle de résistance, définition des échanges temps réel).
- **Du 09/02 au 20/02** : estimation de la puissance (calibration via pédales connectées, cadence, freinage magnétique) et premiers tests de contrôle manuel de résistance.
- **Du 20/02 au 13/03** : mise en place de la communication temps réel et du premier affichage pédagogique.
- **Jusqu'à fin mars** : finalisation du **MVP (phases 1 et 2)** pour une utilisation lors du Printemps des Sciences.
- **Avril – mai** : simulation de parcours avec contrôle automatique de résistance, tests avancés, fréquence cardiaque, finitions et documentation.

---

## 8. CONCLUSION

Ce cahier des charges définit un système complet intégrant hardware, firmware et software, transformant un vélo d'appartement basique en un vélo connecté pour des démonstrations ludiques et éducatives.

Le projet progresse en quatre phases successives (23 US, complexité totale ~962), avec réunions de suivi hebdomadaires et démonstrations à la fin de chaque phase.

---

# Analyse du cahier des charges — Vélo d’appartement connecté simulant production/consommation d’énergie

> Ce document constitue **l’analyse** du cahier des charges et intègre les éléments attendus par la grille (intervenants, fonctionnalités avec cas d’utilisation, critères d’acceptation, positionnement vs existant, analyse technique justifiée, stratégie de validation, sécurité/RGPD).

***

## 1) Contexte, problématique et intervenants

### 1.1 Problématique et contexte
Le projet vise à concevoir un prototype de vélo d’appartement connecté capable de **simuler** la production d’énergie liée à l’effort de pédalage et la **consommation** d’appareils du quotidien, avec affichage en temps réel et scénarios pédagogiques (équivalences, comparaison “énergie IA” vs “énergie pédalée”).  
Le système est destiné à des événements technologiques et sportifs, donc l’usage est souvent court, par des publics variés. Il doit rester compréhensible sans avoir de longue explications.

### 1.2 Enjeux et objectifs
- Pédagogie : rendre l’énergie tangible (W, Wh, batterie virtuelle, repères concrets).
- Démonstration : expérience fiable et lisible, y compris dans un environnement bruyant et imprévisible (affluence, interruptions, manipulations).
- Technique : acquisition de capteurs + calculs + diffusion à l’affichage en temps réel, puis modification  automatique de la résistance (phase 3) en fonction de la pente.

### 1.3 Objectifs mesurables
- Latence globale “capteur → affichage” : < 1 seconde (exigence du CDC).  
- Continuité de démonstration : objectif 2 heures d’utilisation enchaînée sans crash bloquant (objectif de robustesse).
- Reprise incident : redémarrage complet < 2 minutes(objectif d’exploitabilité).

### 1.4 Intervenants (rôles, objectifs, impacts)

| Rôle | Objectifs | Impacts fonctionnels |
|---|---|---|
| Client (Dimitri de Smet) | Valider les besoins, arbitrer les choix techniques, valider les livrables | Priorisation des phases, validation des écrans pédagogiques, arbitrage précision vs simplicité |
| Visiteur (grand public) | Comprendre vite, expérience ludique, usage court | Interface lisible, parcours utilisateur simple, feedback immédiat |
| Étudiants (démos TI) | Support pédagogique, visuel de ce qui est possible de faire dans le cursus | Visualisation des diverses fonctionnalités implémenté |
| Animateur (stand) | Démarrer/arrêter, enchaîner des sessions, dépanner rapidement | Messages d’erreur clairs, reset rapide, diagnostic minimal |
| Thibault Delime (réalisation) | Installer, calibrer | Logs, scripts, documentation, tests, versioning propre |

***

## 2) Fonctionnalités : use cases et critères d’acceptation

### 2.1 Périmètre fonctionnel par phases
- Phase 1 : page pédagogique (énergie) + entraînement structuré de base, contrôle **manuel** de la résistance.  
- Phase 2 : entraînements guidés + test FTP basique + compléments pédagogiques.  
- Phase 3 : simulation de parcours + contrôle **automatique** de la résistance.  
- Phase 4 : fréquence cardiaque + tests avancés + robustesse + documentation.

### 2.2 Cas d’utilisation (Use Cases)
#### Acteurs
- **Utilisateur** (visiteur / participant)
- **Animateur**
- **Système** (capteurs, calculs, commande résistance, affichage)

#### Use Cases
- UC-01 : Démarrer une session.  
- UC-02 : Arrêter une session et remettre à zéro l’affichage.  
- UC-03 : Afficher les métriques temps réel (cadence, puissance, Wh, temps).  
- UC-04 : Afficher la batterie virtuelle et son évolution (charge/décharge).  
- UC-05 : Choisir une consommation (appareil du quotidien) et visualiser l’impact.  
- UC-06 : Afficher des équivalences pédagogiques (ordres de grandeur).  
- UC-07 : Afficher la comparaison “énergie IA” (modèles IA) vs énergie pédalée.  
- UC-08 : Régler la résistance **manuellement** via boutons physiques.  
- UC-09 : Lancer un entraînement guidé (mode prédéfini).  
- UC-10 : Lancer un test FTP basique et afficher un résultat.  
- UC-11 : Visualiser un parcours 2D (distance / pente) et la progression.  
- UC-12 : Activer la résistance **automatique** selon la pente simulée (ressenti relief).  
- UC-13 : Simuler un parcours spécifique (ex. 24h vélo) et le suivre.  
- UC-14 : Afficher la fréquence cardiaque en temps réel (phase 4).  
- UC-15 : Lancer un test combinant puissance et fréquence cardiaque.  
- UC-16 : Mode animateur : diagnostic rapide (états capteurs, latence, erreurs) et reset.  
- UC-17 : Gestion des erreurs et cas limites (capteur perdu, valeurs aberrantes, blocage) sans interruption de démo.

### 2.3 Critères d’acceptation (CA) — par EPIC / phase

#### EPIC A — Page pédagogique (énergie) (Phase 1 + compléments Phase 2)
- **US-001 (Cadence en temps réel)**
  - CA1 : la cadence est affichée en temps réel avec une mise à jour ≥ 2 fois/seconde.
  - CA2 : si le capteur cadence est indisponible > 2 s, l’UI affiche un état explicite (“capteur cadence indisponible”) et remplace la valeur par “—”.

- **US-002 (Puissance produite en W)**
  - CA1 : la puissance est affichée en W avec une mise à jour ≥ 2 fois/seconde.
  - CA2 : la latence capteur→affichage reste < 1 seconde.
  - CA3 : si les entrées nécessaires au calcul sont invalides, la puissance passe en état “non disponible” sans crash.

- **US-003 (Batterie virtuelle en %)**
  - CA1 : le niveau est borné à [0% ; 100%].
  - CA2 : la batterie évolue selon une règle documentée (production – consommation) et cohérente avec le solde affiché.
  - CA3 : à 0%, la consommation simulée arrêtée est arrêté.

- **US-004 (Énergie cumulée en Wh)**
  - CA1 : l’énergie cumulée augmente lorsque la puissance est positive.
  - CA2 : l’énergie cumulée est remise à zéro à chaque nouvelle session (sauf si une option “continuer” est explicitement ajoutée).

- **US-005 (Temps écoulé)**
  - CA1 : le temps démarre au début de session et s’arrête à la fin.
  - CA2 : précision d’affichage ± 1 seconde.

- **US-006 (Solde production – consommation)**
  - CA1 : le solde est affiché clairement (positif/négatif) et cohérent avec l’évolution de la batterie.
  - CA2 : si consommation et production sont nulles/indisponibles, l’UI indique l’état plutôt que d’afficher une valeur incohérente.

- **US-007 (Équivalences usages du quotidien)**
  - CA1 : afficher une liste d’équivalences (nombre minimal à valider avec le client) avec unité et ordre de grandeur.
  - CA2 : chaque équivalence est compréhensible en une phrase (courte description).

- **US-008 (Comparaison “énergie IA” vs “énergie pédalée”)**
  - CA1 : l’UI affiche une comparaison entre énergie pédalée (session réalisé) et une **valeur statique** de consommation IA (par prompt / par action), stockée en configuration.
  - CA2 : l’UI affiche la source (référence courte) et la date de l’estimation associée à chaque valeur IA (ex. GPT-5.2, Grok, etc.).

- **US-203 (Page équivalences dédiée)**
  - CA1 : une page dédiée regroupe les équivalences avec un texte explicatif court.
  - CA2 : la navigation vers/depuis cette page se fait en ≤ 2 actions.

#### EPIC B — Entraînement structuré (Phase 1 + Phase 2)
- **US-009 (Régler manuellement la résistance)**
  - CA1 : la résistance est modifiable via les **boutons physiques existants** (sans passer par un écran tactile).
  - CA2 : après appui sur un bouton, la nouvelle consigne (ou le nouveau niveau) est visible sur l’affichage en < 1 seconde.
  - CA3 : le niveau est borné (min/max) et empêche des réglages incohérents.

- **US-010 (Voir le niveau de résistance)**
  - CA1 : l’affichage montre un niveau de résistance (ex. 1–10 ou 0–100%) synchronisé avec la consigne réelle.

- **US-011 (Dashboard clair)**
  - CA1 : l’écran principal affiche 3–6 métriques clés fixes (pas de scrolling).
  - CA2 : la lisibilité est suffisante pour l’utilisateur sur le vélo et une personne à côté (contraste, tailles, hiérarchie visuelle).

- **US-012 (Démarrer/arrêter une session facilement)**
  - CA1 : démarrage et arrêt accessibles en une action (bouton UI ou action dédiée).
  - CA2 : l’arrêt est “propre” : les calculs s’arrêtent, l’affichage passe à un écran de fin, puis permet un reset.

- **US-201 (Choisir un mode d’entraînement prédéfini)**
  - CA1 : l’utilisateur peut sélectionner un mode dans une liste (au moins 2 modes).
  - CA2 : l’écran affiche les consignes et le temps restant/étape en cours.

- **US-202 (Test FTP basique)**
  - CA1 : le protocole du test est décrit à l’écran (phases + consignes).
  - CA2 : un résultat de FTP estimé est calculé et affiché avec une explication courte (“estimation”).

#### EPIC C — Simulation de parcours + contrôle auto (Phase 3)
- **US-301 (Visualiser un parcours 2D distance/pente)**
  - CA1 : affichage d’un profil 2D minimal (pente vs distance) et position de l’utilisateur.
  - CA2 : le parcours progresse en fonction du temps ou de la distance estimée (règle documentée).

- **US-302 (Résistance automatique selon pente)**
  - CA1 : la vitesse et la résistance varie automatiquement selon la pente virtuelle, avec variation progressive (pas de “sauts” brutaux).
  - CA2 : possibilité de changer la résistance pour produire +/- de watt (change la vitesse en fonction de la résistance et la pente)
  - CA2 : une limite de variation (vitesse de changement) est appliquée pour le confort.
  - CA3 : en cas de capteurs invalides ou d’erreur, le système bascule en mode dégradé (résistance fixe ou retour manuel) et l’indique clairement.

- **US-303 (Simuler le parcours des 24h vélo)**
  - CA1 : le parcours “24h vélo” est sélectionnable et identifiable (nom, longueur, durée approximative).

#### EPIC D — Tests, fréquence cardiaque, robustesse, documentation (Phase 4)
- **US-401 (Fréquence cardiaque en temps réel)**
  - CA1 : la fréquence cardiaque (FC) s’affiche en temps réel si capteur disponible.
  - CA2 : la FC est **affichée uniquement** (pas de stockage).
  - CA3 : si capteur FC absent, l’UI affiche “FC non disponible” sans dégrader les autres mesures.

- **US-402 (Test combinant puissance et FC)**
  - CA1 : un test guidé qui affiche les consignes et affiche une synthèse en fin de test (ex. puissance moyenne, FC moyenne/max, commentaire simple).
  - CA2 : en cas d’interruption, le test se termine proprement et propose relance.

- **US-403 (Interface fluide, lisible et stable)**
  - CA1 : sur une démonstration de 2 h (enchaînement de sessions), aucun crash bloquant.
  - CA2 : les écrans critiques restent accessibles même en cas de capteur indisponible.

- **US-404 (Gestion des erreurs et cas limites)**
  - CA1 : toute erreur critique affiche un message clair (quoi faire) et enregistre un log (timestamp + composant).
  - CA2 : une action “reset” ramène à un état utilisable en < 30 secondes (objectif interne).

- **US-405 (Documentation installation/usage/dépannage)**
  - CA1 : documentation d’installation (matériel, branchements, démarrage logiciel).
  - CA2 : documentation “usage en événement” (checklist avant démo, reset, diagnostic).
  - CA3 : documentation “dépannage” (pannes fréquentes, symptômes, actions).

***

## 3) Positionnement et analyse technique (comparatifs + choix)

### 3.1 Positionnement par rapport à l’existant (solutions concurrentes)
- **Vélos d’appartement connectés grand public** : très orientés fitness et écosystèmes propriétaires; ils n’adressent pas l’objectif central : pédagogie sur l'énergie utilisé au quotidien (équivalences, batterie virtuelle, scénarios IA).  
- **Home trainers “smart”** : très bons pour la mesure et la résistance contrôlée, mais centrés sur l’entraînement cycliste plutôt que sur la démonstration pédagogique et l’intégration dans un vélo existant.  
- **Solutions pédagogiques énergie (génériques)** : souvent peu intégrées au vélo et moins adaptées au contrôle de résistance/aux interactions “sport” en temps réel.

**Pourquoi une solution sur mesure est pertinente**
- Intégration à un vélo et à un dispositif existant (boîte batterie, jauge).
- Contenu pédagogique personnalisable (équivalences, scénarios “IA”).
- Fonctionnement local autonome et démontrable, sans dépendance forte au réseau.
- Présentation pour les futurs IT de ce qu'ils vont être capable de faire.

### 3.2 Besoins techniques identifiés
- Acquisition : cadence + capteur de puissance temporaires pour calibration et validation du modèle.
- Calcul : puissance (W), énergie (Wh), batterie virtuelle (%), solde, scénarios de consommation (appareils + IA).
- Actionnement : résistance magnétique commandable via boutons physiques.
- Affichage : écran intégré sur le vélo, application locale (web auto-hébergée ou application locale).
- Communication : échanges internes temps réel (capteurs/calcul/affichage/commande) avec latence < 1 s.
- Exploitabilité : logs, diagnostic, procédure de déploiement, documentation.

### 3.3 Comparatif technologique (options, critères, recommandation)

#### A) Plateforme de calcul / contrôleur principal
Objectif : plateforme capable d’acquérir des entrées (capteurs + boutons), d’effectuer les calculs, de publier les données (vers affichage) et de gérer la logique de contrôle.

| Option | Points forts | Points faibles | Pertinence projet |
|---|---|---|---|
| **Raspberry Pi 5** (Linux) | Bon support logiciels, puissance suffisante pour UI + calculs, GPIO pour boutons/IO, logs/maintenance faciles | OS généraliste, nécessite durcissement (services, reboot), temps de boot | Très adapté au besoin “local + maintenance + IO + affichage” |
| Autre SBC Linux (Pi-like) | Similaire au Pi, parfois eMMC, options industrielles | Coût/availability variables, écosystème parfois plus faible | Pertinent selon disponibilité/fiabilité |
| Mini PC x86 (Linux/Windows) | Puissant, stockage/IO via USB | Moins intégré (GPIO), encombrement, consommation | Pertinent si beaucoup d’UI/visualisations |
| Microcontrôleur (ESP32, etc.) | Excellent temps réel, faible conso, simple I/O | UI riche plus complexe, maintenance/logs plus délicats, stockage limité | Pertinent si UI très minimaliste et exigences temps réel strictes |

**Conclusion** : un contrôleur de type SBC Linux convient au projet car il combine puissance de calcul, facilité de développement, maintenance et intégration IO; dans cette famille, le **Raspberry Pi 5** correspond aux besoins identifiés (local, IO boutons, logique de contrôle, publication des données, affichage).  

#### B) Communication interne et temps réel (capteurs / calcul / affichage)

| Option | Points forts | Points faibles | Pertinence projet |
|---|---|---|---|
| **MQTT (broker local)** | Découplage, modèle pub/sub, facile d’ajouter capteurs/modules, standard en domotique/IoT | Besoin d’un broker, design des topics à faire | Très bon pour extensibilité (capteurs, tests, UI, monitoring) |
| WebSocket direct | Faible latence, simple pour UI temps réel | Couplage plus fort, moins “IoT” pour capteurs multiples | Pertinent si architecture très simple |
| HTTP polling | Simple | Latence et charge, moins fluide | Peu adapté au temps réel |
| Serial/IPC direct | Très faible latence | Couplage, moins flexible | Possible entre modules bas niveau |

**Recommandation** : MQTT en local comme bus d’événements (capteurs et calcul publient des topics, UI et logs s’abonnent), ce qui facilite l’extension “capteurs” et “domotique” et rend la solution plus modulaire.  

#### C) Technologie d’affichage
Contrainte : l’affichage est sur un écran intégré, et l’application doit être auto-hébergée localement (web) ou tourner localement (native)

| Option | Points forts | Points faibles | Pertinence projet |
|---|---|---|---|
| Application web locale (serveur sur Pi + UI) | Déploiement simple, mise à jour facile, UI riche, multi-écrans possible | Nécessite navigateur/stack web | Très adaptée aux dashboards |
| Application native locale | Performances, contrôle total | Dev plus long, packaging dépend OS | Pertinent si contraintes UI spécifiques |


### 3.4 Limites et hypothèses techniques
- La puissance “estimée” via cadence + modèle de résistance dépend d’une calibration initiale; la précision réelle sera validée par tests comparatifs avec les pédales avec capteur de puissance.
- Les valeurs “énergie IA par prompt” doivent être **sourcées**; elles seront stockées comme données statiques configurables (table) et affichées avec leur référence.
- En phase 3, le contrôle automatique de résistance doit être stabilisé (confort + sécurité) et doit prévoir un mode dégradé (retour manuel).

***

## 4) Méthodologie, organisation et stratégie de validation

### 4.1 Organisation du travail
- Approche itérative par phases : chaque phase se termine par une version démontrable et une revue avec le client.
- Suivi : Git (commits réguliers) + outil de gestion (ex. GitHub Projects) + points hebdomadaires.

### 4.2 Mise en œuvre concrète 
Pour une User Story “terminée” :
- Fonction implémentée + gestion des erreurs principales.
- Critères d’acceptation passés (checklist).
- Logs minimaux (au moins erreurs/états capteurs).
- Documentation courte (README / wiki) mise à jour.

### 4.3 Stratégie de validation (variée, par couches)

#### A) Tests unitaires
- Calcul Wh, batterie virtuelle, solde, conversion/filtrage des mesures, bornes.
- Gestion des valeurs aberrantes (ex. cadence impossible, puissance négative).

#### B) Tests d’intégration
- Capteurs (réels ou simulés) → publication MQTT → module calcul → publication résultats → UI.
- Scénarios d’erreur : capteur absent, reprise, broker indisponible, latence.

#### C) Tests hardware / IO
- Lecture boutons physiques.
- Sortie commande résistance (bornes, mode dégradé).
- Stabilité électrique et comportement au redémarrage.

#### D) Tests d’acceptation
- Checklist reprenant les CA de chaque US de la phase, exécutée avant la démo client.

#### E) Tests “événement” (robustesse)
- Scénario 2 heures : enchaîner des sessions, simuler pertes capteur, faire des resets, vérifier la reprise.

***

## 5) Sécurité & RGPD (risques, contre-mesures, résiduel)

### 5.1 Biens à protéger
- Disponibilité du démonstrateur (éviter arrêt de démo).
- Intégrité des informations affichées (crédibilité pédagogique).
- Configuration système (calibration, paramètres, valeurs statiques IA).

### 5.2 Menaces
| Menace | Impact | Probabilité | Priorité |
|---|---:|---:|---:|
| Résistance incontrôlée / variation brutale | Élevé | Moyen | Haute |
| Perte capteur / données incohérentes | Moyen | Élevé | Haute |
| Freeze UI / crash logiciel | Élevé | Moyen | Haute |
| Mauvaise calibration puissance | Moyen | Moyen | Moyenne |
| Mauvaise config des valeurs IA (sources/valeurs) | Faible | Faible | Faible |

### 5.3 Contre-mesures
- Résistance : bornes min/max, variation progressive, mode dégradé (retour manuel) en cas d’anomalie.
- Capteurs : timeouts, états explicites, filtrage valeurs aberrantes, reprise automatique.
- Robustesse : logs, bouton reset animateur, procédure de redémarrage.

### 5.4 RGPD (données personnelles)
- Données de performance (cadence, puissance, énergie) : affichage temps réel, sans compte utilisateur.
- Fréquence cardiaque (phase 4) : **affichage uniquement**, sans stockage. Le seul stockage qui peut être fait est le récapitulative de séance pour afficher le FC moyenne/max.

--- 
# Réalisation 
### 1.1 Éléments préexistants et périmètre de mon travail

Le projet ne partait pas d’une page blanche. Avant le début de mon TFE, plusieurs éléments existaient déjà autour du vélo d’appartement, notamment une partie du matériel, la boîte en bois jouant le rôle de batterie fictive, ainsi qu’une première base de code embarqué pour le Raspberry Pi Pico.
M. de Smet m’a fourni plusieurs fichiers déjà présents dans l’environnement du vélo, en particulier des modules pour l’afficheur LCD, les afficheurs 7 segments, la jauge linéaire à LEDs, les cadrans analogiques et un premier contrôle de la résistance mécanique.

Mon travail a consisté à reprendre cette base, à la comprendre, à la compléter et à l’intégrer dans une solution cohérente répondant au cahier des charges. J’ai notamment stabilisé le firmware, calibré la cadence, mis en place l’estimation de puissance, intégré la communication MQTT, développé la partie applicative sur Raspberry Pi 5 et exploité un parcours GPX correspondant au tracé des 24h vélo de Louvain-la-Neuve.

TODO : Ajouter ici une photo du vélo et de la boîte BWatt

### 1.2 Architecture réalisée

La solution finale repose sur une architecture distribuée entre un Raspberry Pi Pico 2 W installé sur le vélo et un Raspberry Pi 5 utilisé comme plateforme applicative locale. Le Pico prend en charge les tâches proches du matériel, tandis que le Pi 5 centralise les échanges, la logique de parcours et l’interface web.
Cette séparation permet d’isoler les traitements embarqués, sensibles au temps réel, des traitements de plus haut niveau comme la gestion d’état, le calcul de pente et l’affichage dans le navigateur.

Sur le Pico, le firmware lit les capteurs, calcule la cadence, estime la puissance, met à jour l’énergie, pilote le moteur de résistance, alimente les afficheurs locaux et publie une télémétrie périodique lorsque le système est connecté au réseau.
Sur le Raspberry Pi 5, l’application Flask reçoit cette télémétrie via MQTT, met à jour un état partagé, calcule la pente à partir d’un fichier GPX, renvoie cette pente vers le Pico et diffuse les données vers l’interface web au moyen de Socket.IO.

Cette architecture correspond aux contraintes du cahier des charges, qui prévoyaient une communication temps réel entre la partie calcul/commande et l’interface d’affichage, avec une latence inférieure à une seconde et une solution locale démontrable.

<img width="1681" height="614" alt="Screenshot 2026-05-11 at 11 27 06" src="https://github.com/user-attachments/assets/7dcbb82b-63c4-4d2f-abc7-af0334eb3930" />

### 1.3 Prise en main du Raspberry Pi Pico

Au début du TFE, j’avais très peu d’expérience avec les microcontrôleurs. Avant de travailler directement sur le vélo, j’ai commencé par une phase de prise en main destinée à comprendre le fonctionnement du matériel et l’environnement MicroPython.
Pour cela, j’ai utilisé un Pico 2 W que M. de Smet m'a prêté avec une breadboard et un bouton poussoir, afin de réaliser plusieurs tests simples sans dépendre immédiatement du vélo réel.

Cette phase m’a permis de valider la communication avec Thonny et de simuler un capteur de cadence à l’aide d’un bouton. Le bouton a été utilisé comme source d’impulsions pour reproduire un tour de pédale et calculer une cadence en temps réel.
Même si ce prototype n’était pas destiné à la production, il m’a permis de me familiariser avec les interruptions, l’anti-rebond logiciel et les contraintes propres à l’embarqué avant d’intervenir sur le système réel.

TODO : ajouter ici une photo du prototype Pico sur breadboard avec le bouton poussoir.

### 1.4 Firmware embarqué sur le Pico

Une fois cette prise en main effectuée, le travail s’est concentré sur le firmware exécuté sur le Pico qui est installé dans la boîte reliée au vélo. Ce code reprend une base existante et l’étend en une logique plus complète combinant acquisition des mesures, calculs physiques, contrôle de la résistance, affichage local et communication réseau.
Le programme est structuré en plusieurs blocs clairs : configuration du bus I2C, gestion des afficheurs, lecture des boutons, pilotage du moteur de résistance, lecture de la position du potentiomètre, calcul cyclique et publication MQTT.

La boucle de traitement repose sur deux interruptions périodiques. Une interruption haute fréquence à 786 Hz sert à échantillonner rapidement le courant en sortie afin de calculer ensuite une valeur exploitable de courant efficace, puis la puissance consommée par la charge.
Concrètement, cette interruption lit de très nombreuses fois l’entrée analogique dédiée au courant et accumule les mesures. Ces échantillons sont ensuite exploités pour calculer un courant efficace, puis la puissance de sortie.
Une seconde interruption, plus lente, à 2 Hz, regroupe les traitements moins sensibles au temps réel strict, comme la cadence, la puissance d’entrée, l’énergie, la vitesse simulée et la consigne de résistance.

J'ai du réaliser plusieurs changement pour la mesure de la cadence. Le capteur à lame souple placé sur le pédalier peut produire des variations irrégulières d’une impulsion à l’autre, notamment parce que le système repose sur un seul passage magnétique par tour.
Pour éviter un affichage trop instable, j’ai ajouté un filtrage par moyenne exponentielle avec le paramètre `EMA_CADENCE = 0.60`. Cette valeur n’a pas été choisie arbitrairement : j'ai du faire de nombreux essais, afin d’obtenir un compromis acceptable entre réactivité et stabilité de la cadence affichée.
Avec une valeur trop faible, la cadence restait trop nerveuse et variait trop fortement d’un cycle à l’autre ; avec une valeur trop élevée, l’affichage devenait trop lent et ne reflétait plus correctement les changements de rythme du cycliste.

La détection des impulsions de cadence elle-même repose sur une interruption du reed switch. Le firmware ignore les intervalles trop courts, inférieurs à 80 ms, pour éviter les faux déclenchements, et traite aussi le cas des longues pauses pour remettre proprement la mesure à zéro lorsque le pédalage s’arrête.
Cette combinaison entre l'anti-rebond, la remise à zéro en cas d’arrêt et filtrage EMA m’a permis d’obtenir une cadence plus stable et plus crédible pour l’utilisateur final.

<img width="1610" height="363" alt="Screenshot 2026-05-11 at 11 52 15" src="https://github.com/user-attachments/assets/70c457b5-4574-4685-9716-3d8f8e41745e" />

### 1.5 Estimation de la puissance produite

L’un des enjeux du projet était d’estimer la puissance de pédalage sans conserver en permanence un capteur de puissance externe sur le vélo. La solution retenue repose sur un modèle empirique liant la cadence de pédalage à la position du système de résistance.
Le principe est qu’une même cadence ne correspond pas à la même puissance si la résistance appliquée au vélo change, ce qui imposait un modèle dépendant à la fois de la cadence et de la position de l’aimant.

Pour construire ce modèle, j’ai utilisé temporairement des pédales capteur de puissance, qui servaient aussi de référence pour la cadence. Elles m’ont permis à la fois de calibrer la lecture de cadence du système et de vérifier la cohérence de la puissance estimée par rapport à une mesure de référence.
Les données issues des séances de test ont ensuite été exploitées pour établir une relation mathématique entre cadence, résistance et puissance. Le travail de traitement a consisté à extraire les données utiles, nettoyer les séries, regrouper les mesures par plages de cadence et ajuster une régression quadratique pour plusieurs positions de résistance.

Le modèle embarqué suit une expression de la forme $P(c,u)=a_0(u)c+0.8a_1(u)c^2$, où $c$ désigne la cadence et $u$ la tension associée à la position du potentiomètre.
Les coefficients $a_0$ et $a_1$ ne sont pas constants : une table de valeurs calibrées est définie pour plusieurs tensions comprises entre 0.4 V et 1.4 V, puis le firmware interpole linéairement entre deux niveaux voisins quand la tension mesurée se situe entre deux points de calibration.
Cette approche permet d’obtenir une estimation continue de la puissance sans recalculer de régression complète sur le Pico, ce qui reste compatible avec les contraintes de calcul de l’embarqué.

Dans le firmware, cette estimation est utilisée à chaque cycle via l’appel `power_model.compute(prev_res_pot, speed_rpm)`. La puissance d’entrée calculée est ensuite exploitée pour l’affichage, le calcul d’énergie et la vitesse simulée.

<img width="1000" height="600" alt="regression_toutes_positions" src="https://github.com/user-attachments/assets/2a9c53e4-992a-4aad-af83-b893a072b606" />

| position | a1 | a2|
| :-- | --: | --:
| 0.40 | 0.5086 | 0.003945 |
| 0.60 | 1.1188 | 0.003295 |
| 0.80 | 1.4805 | 0.006529 |
| 1.00 | 1.5668 | 0.016141 |
| 1.22 | 2.3031 | 0.030249 | 
| 1.41 | 3.7679 | 0.033727 |

### 1.6 Contrôle manuel de la résistance et stabilité du système

Le vélo possède un système de résistance magnétique commandé par un moteur. Dans le firmware, cette résistance est représentée par la tension lue sur un potentiomètre.
Cette tension est également utilisée comme représentation du braquet choisi par l’utilisateur : plus la consigne en volts est élevée, plus la résistance demandée est importante.

Au démarrage, le firmware lit immédiatement la position physique du potentiomètre et initialise la consigne sur cette base. Ce choix évite qu’un correcteur ne force brutalement le moteur dès le boot alors que le système se trouve déjà dans une position mécanique valide.
Le braquet peut ensuite être modifié à l’aide des boutons physiques du vélo par pas de 0.1 V, avec un anti-rebond logiciel de 400 ms.

La principale difficulté rencontrée dans cette partie a été la stabilité du système. Il ne suffisait pas de faire bouger le moteur : il fallait surtout empêcher la résistance de dériver, d’osciller ou de continuer à corriger alors que la bonne position était déjà atteinte.
Pour résoudre ce problème, j’ai mis en place un correcteur PI avec plusieurs garde-fous : limitation de l’intégrale, saturation du duty cycle, seuil minimal de commande, remise à zéro de l’intégrale lors d’un changement de braquet et arrêt du moteur lorsque l’erreur reste faible pendant plusieurs cycles consécutifs.

TODO : Photo de la résistance
TODO : Photo de log montrant la mesure, la consigne et l’arrêt du moteur lorsque la position est atteinte.

### 1.7 Communication MQTT et mode connecté

Pour la communication entre le vélo et la partie applicative, j’ai utilisé MQTT. Ce choix était adapté à un système local temps réel où plusieurs composants doivent publier et recevoir des messages de manière souple, sans couplage fort entre l’émetteur et le récepteur.
Dans l’architecture mise en place, le Pico se connecte d’abord au réseau local émis par le Pi 5, puis au broker MQTT local utilisé comme point central d’échange.

Ce mode publish/subscribe convenait mieux qu’un échange purement requête/réponse, car le Pico doit envoyer régulièrement de la télémétrie, recevoir la pente calculée par le Pi 5 et continuer à fonctionner même si l’interface web n’est pas directement interrogée à ce moment-là.
Si la connexion Wi-Fi ou MQTT échoue, le vélo reste capable de fonctionner en mode hors connexion. Ce mode hors connexion améliore la robustesse du démonstrateur et évite qu’un problème réseau ne rende tout le système inutilisable.

Lorsque MQTT est actif, le Pico publie une télémétrie toutes les 200 ms contenant notamment l’identifiant de session, la cadence, la vitesse simulée, la résistance mesurée, la consigne de résistance, le braquet, l’offset de pente, la pente courante, la puissance et l’énergie.
C'est le Pi 5 qui se charge de la synchronisation temporelle qui est publié périodiquement afin de fournir au Pico une base de temps commune, ce qui facilite l’horodatage cohérent des échanges.

### 1.8 Application locale sur Raspberry Pi 5

Côté Raspberry Pi 5, j’ai développé une application locale chargée de centraliser la télémétrie, de maintenir l’état de session et de fournir l’interface web du système. Cette application repose sur Flask pour les routes HTTP et sur Flask-SocketIO pour la diffusion temps réel vers le navigateur.
Elle constitue le point de jonction entre les données issues du Pico, la logique de simulation de parcours et les pages affichées à l’utilisateur.

Deux vues principales sont proposées. La première est un tableau de bord synthétique affichant la vitesse simulée, la cadence, la puissance, la résistance et l’énergie de la batterie fictive, tandis que la seconde est une page de parcours permettant de visualiser la progression sur le tracé des 24h vélo, la pente courante, l’altitude et l’état de la simulation.
Cette séparation permet de proposer à la fois une vue simple pour une démonstration rapide et une vue plus immersive pour illustrer le comportement du vélo sur un tracé réel.

<img width="2032" height="1162" alt="Screenshot 2026-05-11 at 11 57 35" src="https://github.com/user-attachments/assets/f809bd27-d277-4764-93ac-0440ce36e07c" />

### 1.9 Gestion de l’état côté Pi 5

La réception des données du Pico est assurée par `mqtt_client.py`. Ce module s’abonne aux topics de télémétrie et de statut, décode les messages JSON reçus, ajoute un horodatage côté application, puis met à jour un état partagé via `session_store.py`.
L’usage d’un stockage d’état centralisé permet de découpler la réception MQTT, le calcul de parcours et l’interface utilisateur.

Le module `session_store.py` conserve notamment la dernière télémétrie reçue, le dernier statut système, la distance simulée parcourue, la pente courante et la position sur le parcours.
La distance simulée est calculée à partir de la vitesse simulée transmise par le Pico, puis accumulée dans l’état global. Cette distance est ensuite utilisée comme variable d’entrée par le contrôleur de pente, ce qui relie directement l’effort produit sur le vélo à la progression virtuelle sur le tracé GPX.

<img width="1753" height="347" alt="Screenshot 2026-05-11 at 11 54 55" src="https://github.com/user-attachments/assets/3b9acee0-224b-4f1a-abca-07d7dba67465" />

### 1.10 Simulation de parcours et calcul de pente

La simulation de parcours est la fonctionnalité qui exploite réellement l’ensemble des briques mises en place dans le projet. Elle combine la télémétrie du Pico, l’état partagé sur le Raspberry Pi 5, le calcul de pente depuis un fichier GPX et le renvoi de cette pente vers le vélo pour produire un effet sensible sur la résistance.

Le module `slope_controller.py` charge le fichier GPX, calcule la distance cumulée grâce à la formule de Haversine, puis estime la pente de chaque segment à partir du dénivelé et de la distance horizontale. Afin d’éviter des variations trop brusques, la pente est ensuite lissée localement avant d’être associée aux différents points du parcours.
À l’exécution, le contrôleur retrouve la pente correspondant à la distance simulée courante et interpole également la latitude, la longitude et l’altitude, ce qui permet d’obtenir une position continue dans l’interface.

Tant que le parcours n’est pas activé, le contrôleur peut continuer à fournir la position au front-end pour l’affichage. En revanche, la pente n’est envoyée au Pico que lorsque le parcours est réellement démarré, ce qui corrige le comportement indésirable observé auparavant où une pente pouvait influencer la résistance alors qu’aucun parcours n’avait encore été lancé.

<img width="2032" height="1162" alt="Screenshot 2026-05-11 at 12 01 34" src="https://github.com/user-attachments/assets/865ae2a8-504c-41d7-b71b-9789a3e6edb3" />

### 1.11 Intégration de la pente dans la résistance du vélo

Lorsque le Raspberry Pi 5 publie une pente via MQTT, le Pico met à jour la variable `slope_pct` puis calcule un offset de résistance. En montée, cet offset augmente la consigne. En descente, il la réduit, avec des bornes explicites pour éviter des comportements trop extrêmes.
La consigne finale de résistance est donnée par la somme du braquet utilisateur et de l’offset de pente, tout en restant bornée dans la plage utile du système.

Cette approche est importante parce qu’elle repose sur une seule grandeur physique de commande : la position cible du potentiomètre de résistance. Le braquet choisi par l’utilisateur et l’effet du relief ne pilotent donc pas deux systèmes séparés, mais se combinent dans une même consigne cohérente.
L’utilisateur garde donc la possibilité de modifier le braquet pendant la simulation, ce qui influence l’effort demandé, la puissance estimée et donc la vitesse simulée.

La vitesse simulée est elle aussi calculée dans le firmware à partir d’un modèle simplifié dépendant de la puissance d’entrée et de la pente. En montée, la vitesse diminue davantage ; en descente, elle bénéficie d’un allègement plus progressif, puis elle est lissée par une inertie afin d’éviter des transitions trop brusques.
Ce modèle n’a pas pour but de reproduire exactement la physique d’un vélo de route, mais de fournir un comportement cohérent, lisible et suffisamment crédible pour une démonstration pédagogique.

<img width="1649" height="322" alt="Screenshot 2026-05-11 at 11 55 54" src="https://github.com/user-attachments/assets/1bb68a29-1190-4d99-bb9a-90eb31a65240" />

### 1.12 Validation de la réalisation

La validation des différents éléments a été menée principalement sous forme de tests fonctionnels et de tests physiques sur le vélo. J’ai vérifié le comportement du système directement sur le matériel, ce qui était particulièrement important pour la résistance, les capteurs, l’affichage et la cohérence globale du démonstrateur.
Cette approche est cohérente avec la nature très intégrée du projet, où une grande partie des problèmes apparaissent à l’intersection entre mécanique, électronique et logiciel.

Sur la partie embarquée, j’ai contrôlé la lecture de la cadence, la stabilité du filtrage EMA, la cohérence des mesures, la réaction aux boutons physiques, la stabilité du correcteur PI et l’évolution de l’énergie affichée. Les logs série du Pico m’ont permis de suivre la tension mesurée, la consigne de résistance, la puissance estimée, la pente reçue et l’état du système pendant les essais.
La cadence a été calibrée à l’aide de pédales capteur de puissance, qui fournissaient également la cadence.

Sur la partie connectée, j’ai validé la réception des messages MQTT, la mise à jour de l’état de session sur le Pi 5, la diffusion des données vers le navigateur et le calcul de la pente à partir du GPX. La simulation de parcours a ensuite été testée en conditions réelles afin de vérifier que la pente se ressentait bien dans la résistance du vélo et que la vitesse simulée réagissait de manière cohérente.

### 1.13 Maintenance et pérennité

Pour assurer la pérennité de la solution, plusieurs points devront être maintenus au-delà du TFE. Le premier concerne la calibration du modèle de puissance : toute modification mécanique du système de résistance, du potentiomètre ou du comportement du vélo peut nécessiter une nouvelle calibration et une mise à jour des coefficients de `power_model.py`.

Le second point concerne l’architecture logicielle locale. Le système repose sur plusieurs composants complémentaires, à savoir le firmware du Pico, le broker MQTT, l’application Flask, le contrôleur de pente et l’interface web, qui doivent être documentés et redémarrables rapidement.
Dans un contexte de démonstration publique, une procédure simple de diagnostic et de relance est indispensable pour limiter l’impact d’un blocage logiciel ou d’une panne de communication.

Enfin, la pérennité implique aussi de préserver les mesures de stabilité et de sécurité fonctionnelle déjà mises en place. Les bornes de résistance, la limitation du duty cycle, l’arrêt du moteur lorsque la consigne est atteinte, le mode hors connexion en cas d’échec réseau et la séparation des rôles entre le Pico et le Pi 5 doivent être conservés lors des évolutions futures, car ils contribuent directement à la fiabilité du système.

