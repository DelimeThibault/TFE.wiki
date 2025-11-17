## Vélo d'Appartement Connecté Simulant Production et Consommation d'Énergie

---

## 1. CONTEXTE ET PROBLÉMATIQUE

### 1.1 Contexte général

Monsieur Dimitri De Smet souhaite développer un prototype de vélo d'appartement connecté capable de simuler la production et la consommation d'énergie électrique. Ce projet a pour but d'être utilisé lors d'évènements technologiques et sportifs.

Le système doit permettre aux utilisateurs de visualiser en temps réel l'équivalence entre l'effort physique fourni et la consommation énergétique d'appareils du quotidien, transformant ainsi une activité sportive en une expérience interactive et éducative.

### 1.2 Objectifs du projet

L'objectif principal est de concevoir et développer un **prototype fonctionnel** combinant :

- **Mesure et calcul** : calcul de la puissance de pédalage grâce à la cadence et le freinage magnétique. Cette étape se fera grâce aux mesures réalisées avec les pédales connectées.
- **Simulation énergétique** : gestion d'une batterie virtuelle dont le niveau varie en fonction de la production d'énergie mécanique et de la consommation simulée d'appareils électriques.
- **Interface d'affichage embarquée** : application affichée sur un écran installé sur le vélo, fonctionnant comme un compteur intelligent capable de présenter les données en temps réel.
- **Contrôle automatique de la résistance** : ajustement dynamique de la résistance magnétique pour maintenir une puissance optimale en fonction de la cadence de l'utilisateur.
- **Tests de performance** : possibilité de lancer un test FTP (Functional Threshold Power) standard permettant d'évaluer la performance maximale soutenable de l'utilisateur.

### 1.3 Contextes d'utilisation

Le système sera présenté comme vitrine pédagogique et démonstration technologique lors de manifestations et événements :

- 24h Vélo Louvain-la-Neuve
- Événements TI
- Foires scientifiques
- Fête de l'Iris
- I Love Science
- ...

---

## 2. IDENTIFICATION DES INTERVENANTS

### 2.1 Client

**Client** : Monsieur De Smet Dimitri de l'EPHEC Louvain-la-Neuve, en rôle de client. Personne avec expertise informatique capable d'évaluer les choix techniques et de valider l'avancement.

### 2.2 Utilisateurs finaux

- Visiteurs d'événements (grand public de tous âges)
- Étudiants lors de démonstrations pédagogiques

---

## 3. BESOINS ET FONCTIONNALITÉS

Le projet est structuré en quatre phases successives. Les fonctionnalités sont listées par phase.

### PHASE 1 : MVP (Minimum Viable Product)

**Objectif** : délivrer un prototype fonctionnel démontrant les capacités essentielles du système (mesure, affichage temps réel, contrôle, simulation énergétique).

| US | Titre | Priorité | Complexité |
|----|----|----------|---------|
| US-001 | Mesure et affichage de la cadence de pédalage | 100 | 25 |
| US-002 | Estimation et affichage de la puissance mécanique produite | 100 | 45 |
| US-003 | Calcul et affichage du niveau de batterie virtuelle | 100 | 40 |
| US-004 | Affichage de l'énergie cumulée produite pendant la session | 90 | 12 |
| US-005 | Affichage du temps écoulé de la session | 90 | 8 |
| US-006 | Contrôle manuel de la résistance magnétique | 100 | 35 |
| US-007 | Contrôle automatique de la résistance basé sur cadence cible | 100 | 80 |
| US-008 | Affichage du niveau de résistance sur l'interface | 95 | 15 |
| US-009 | Mesure de la consommation énergétique virtuelle/réelle | 100 | 50 |
| US-010 | Calcul du solde énergétique (production - consommation) | 100 | 20 |
| US-011 | Prévision du temps restant avant décharge complète de la batterie | 85 | 22 |
| US-012 | Interface d'affichage embarquée - Dashboard temps réel | 100 | 50 |
| US-013 | Communication temps réel (WebSocket/MQTT) | 100 | 45 |
| US-014 | Page de démarrage/arrêt de session | 100 | 15 |

**Total Phase 1** : 14 US | Complexité cumulative : ~462

### PHASE 2 : Entraînements, tests et équivalences énergétiques

**Objectif** : enrichir le MVP avec des modes d'entraînement, tests FTP avec sauvegarde et sensibilisation énergétique ludique.

| US | Titre | Priorité | Complexité |
|----|----|----------|---------|
| US-201 | Modes d'entraînement prédéfinis | 75 | 38 |
| US-202 | Programmation d'entraînements avec variation de la résistance | 70 | 75 |
| US-203 | Test FTP avec échauffement et sauvegarde des données | 100 | 65 |
| US-204 | Affichage d'équivalences énergétiques simples | 75 | 28 |
| US-205 | Personnalisation des équivalences énergétiques | 50 | 15 |

**Total Phase 2** : 5 US | Complexité cumulative : ~221

### PHASE 3 : Gestion utilisateurs et tests avancés

**Objectif** : permettre le suivi multi-utilisateurs avec base de données locale et l'analyse de performance avancée.

| US | Titre | Priorité | Complexité |
|----|----|----------|---------|
| US-301 | Création et gestion de profils utilisateurs | 70 | 35 |
| US-302 | Authentification simple (login/mot de passe) | 65 | 15 |
| US-303 | Association des sessions aux utilisateurs | 70 | 12 |
| US-304 | Historique complet des sessions par utilisateur en DB local | 80 | 65 |
| US-305 | Calcul des zones d'entraînement via le test FTP | 80 | 42 |
| US-306 | Mode sombre et mode clair | 75 | 18 |
| US-307 | Classements et leaderboards entre utilisateurs | 60 | 25 |

**Total Phase 3** : 7 US | Complexité cumulative : ~212

### PHASE 4 : Simulation de parcours, graphiques et finitions

**Objectif** : ajouter l'immersion avec simulation de parcours réalistes, graphiques d'évolution et finaliser le système.

| US | Titre | Priorité | Complexité |
|----|----|----------|---------|
| US-401 | Simulation de parcours d'entraînement virtuel (2D) | 70 | 78 |
| US-402 | Simulation du parcours 24h Vélo Louvain-la-Neuve | 75 | 85 |
| US-403 | Affinage UI/UX et optimisations | 90 | 48 |
| US-404 | Robustesse et gestion des cas limites | 95 | 62 |
| US-405 | Documentation technique et guides utilisateur | 100 | 55 |
| US-406 | Graphiques d'évolution (cadence, puissance, énergie produite) | 65 | 60 |

**Total Phase 4** : 6 US | Complexité cumulative : ~388

---

## 4. CONTRAINTES

### 4.1 Contraintes matérielles

- Vélo d'appartement ancien avec système de résistance magnétique (aimant) existant
- Capteurs de cadence et capteurs de puissance (pédales) pré-existants
- Batterie externe réelle (servant de support visuel)
- Écran embarqué pour affichage
- Raspberry Pi 5 comme unité de contrôle
- PCB custom à concevoir (machine fabrication disponible à l'EPHEC)

### 4.2 Contraintes temporelles

- Durée totale : 09/02/2026 à 24/05/2026 (~15 semaines)
- Points d'avancement : réunions hebdomadaires ou bi-hebdomadaires

### 4.3 Contraintes techniques

- Technologies maintenables
- Latence d'affichage < 1 seconde
- Communication temps réel (WebSocket ou MQTT)
- Hébergement sur Raspberry Pi 5
- Code versionnée avec Git

---

## 5. SPÉCIFICATIONS TECHNIQUES

### 5.1 Architecture générale

**Composants principaux** :
- Capteurs (cadence, puissance - dans un premier temps)
- Raspberry Pi 5 (calcul, contrôle, hébergement)
- Moteur contrôlant l'aimant (PWM)
- Écran embarqué
- PCB custom (interconnexion)

### 5.2 Flux de données

Capteurs → Raspberry Pi → Calcul puissance/batterie → Contrôle aimant → Affichage écran

### 5.3 Plateforme de déploiement

- Hébergement sur Raspberry Pi 5 (système d'exploitation Linux)
- Affichage sur écran embarqué (connexion directe au Raspberry Pi)

---

## 6. ANALYSE DE SÉCURITÉ ET RGPD

### 6.1 Contexte

Système destiné à usage public et démonstratif. Données collectées minimales. Enjeu de sécurité faible.

### 6.2 Données collectées

- Performance pédalage (cadence, puissance, énergie)
- Résultats FTP et historiques de sessions
- Données profils utilisateurs (Nom, âge, poids, taille, mot de passe)

### 6.3 Risques identifiés

- Dysfonctionnement moteur
- Perte connexion

---

## 7. MÉTHODOLOGIE ET GESTION DE PROJET

### 7.1 Approche méthodologique

**Agile/Scrum** :
- Chaque phase combine : planning - développement - validation
- Outil de suivi : GitHub Projects
- Versioning : Git avec commits réguliers
- Complexité : Échelle 1-100 (1=trivial, 100=très complexe)

### 7.2 Phases de réalisation

| Phase | Durée estimée | Nombre US  | Complexité totale | Objectif |
|-------|---------------|----------|------------|----------|
| **Phase 1 : MVP** | ~6 semaines | 14 | ~462 | Mesure, affichage, contrôle, simulation énergétique |
| **Phase 2 : Entraînements & Tests** | ~3-4 semaines | 5 | ~221 | Modes d'entraînement, Test FTP avec sauvegarde, équivalences |
| **Phase 3 : Multi-utilisateurs & DB** | ~2-3 semaines | 7 | ~212 | Profils, DB locale, historiques, zones d'entraînement, leaderboards |
| **Phase 4 : Simulation & Finitions** | ~2-3 semaines | 6 | ~388 | Parcours virtuels, graphiques, optimisations |

**TOTAL** : 32 US | Complexité cumulative : ~1,283

### 7.3 Points d'avancement et validation

- **Réunions hebdomadaires ou bi-hebdomadaires** : présentation avancement, validation choix techniques, clarification blocages
- **Démonstrations fonctionnelles** : fin de chaque phase
- **Documentation progressive** : README, code commenté

### 7.4 Outils et infrastructure

- **Versioning** : Git/GitHub
- **Suivi tâches** : GitHub Projects
- **Communication** : réunions en personne ou Teams
- **Matériel** : vélo, Raspberry Pi 5, écran, machine PCB EPHEC

---

## 8. CONCLUSION

Ce cahier des charges définit un système complet intégrant les différentes parties du projet : hardware, firmware et software, transformant un vélo d’appartement basique en un vélo connecté pour des démonstrations ludiques et éducatives.

Le projet progresse en quatre phases successives (32 US, complexité totale ~1,283) du MVP fonctionnel à la simulation immersive, avec réunions de suivi hebdomadaires et démonstrations à la fin de chaque phase.

---
 
**Étudiant** : Delime Thibault  
**Client/Professeur** : De Smet Dimitri  
**Rapportrice** : Van Den Schrieck Virginie