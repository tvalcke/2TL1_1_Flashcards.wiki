### **Cahier des charges de l'application de flashcards pour Jean-Révise Mémorator**

**Client** : Jean-Révise Mémorator  
**Produit** : Application de flashcards pour ordinateur  
**Date** : 14 octobre 2024  
**Budget estimé** : 10 000 - 15 000 EUR  
**Durée estimée de développement** : 3 à 6 mois

**Les Prestataires** : Préat Thomas - Hertmans Mathéo - Valcke Tristan - Colson Nathan (2TL1-1)

**Lien du chatbot** : https://chatgpt.com/share/6727841a-d38c-8011-9729-540a1f88eff7


---

## 1. Contexte et présentation du client

Jean-Révise Mémorator est un passionné de savoir, constamment à la recherche d'un moyen d'organiser et de mémoriser plus efficacement les informations qu’il acquiert. Son besoin central est de disposer d'une **application de flashcards locale** qui permet une gestion autonome de ses connaissances sans connexion internet. 

Cette application devra être **ludique**, **interactive** et centrée sur des techniques de mémorisation actives pour une expérience d’apprentissage optimisée et plaisante. Jean-Révise recherche une solution simple mais puissante, sans interface mobile ni web, et dédiée exclusivement aux ordinateurs.

---

## 2. Objectifs du projet

L’objectif est de créer un outil unique pour :
- **Autonomie complète hors ligne** : Une application utilisable sans connexion internet.
- **Interface intuitive et ludique** : Faciliter la prise en main avec des éléments gamifiés.
- **Optimisation de la mémorisation** : Basée sur la **répétition espacée (SRS)** et la personnalisation des contenus.
- **Personnalisation des cartes** : Possibilité d’ajouter du texte, des images et du son pour varier les supports de mémorisation.

---

## 3. Utilisateurs et cible

L’utilisateur principal est Jean-Révise Mémorator, désireux d’optimiser sa révision de manière interactive. Il cherche un outil **simple à utiliser** et qui ne demande pas de connaissances techniques. Son besoin repose sur une application locale qui centralise toutes ses informations sans dépendance à une connexion externe.

---
## 4. Structure d'une flashcard 

### Recto de la flashcard
Le recto de chaque carte devrait contenir les éléments suivants :
   - **Question principale ou prompt** : Un texte clair (question, définition, mot à traduire, etc.) placé de manière centrale.
   - **Image ou icône** (optionnel) : Une image associée, si besoin, pour illustrer le sujet ou aider à la mémorisation.
   - **Indice ou petit rappel** (optionnel) : Pour les cartes plus complexes, un indice facultatif en petit en bas de la carte.
   - **Son ou prononciation** (optionnel) : Un bouton pour jouer un fichier audio, utile pour les langues ou pour mémoriser des sons spécifiques.

### Verso de la flashcard
Le verso présente les éléments de réponse ou de clarification :
   - **Réponse principale** : La réponse ou l’information clé, mise en évidence.
   - **Explication détaillée** (optionnelle) : Un texte plus détaillé pour approfondir la réponse si nécessaire.
   - **Image supplémentaire** (optionnelle) : Pour apporter un visuel complémentaire si le sujet le nécessite.
   - **Son ou prononciation** (optionnel) : Le bouton audio reste accessible pour écouter la prononciation de la réponse ou un autre son lié.


---
## 5. Demandes fonctionnelles

Les fonctionnalités sont organisées pour couvrir uniquement les besoins de Jean-Révise en matière de création, organisation, révision et suivi de progression. Seul Jean-Révise ne pourra utiliser le logiciel

#### **4.1 Gestion des flashcards**
   - **Création de flashcards** : Jean-Révise pourra concevoir des cartes intégrant du texte, des images et des sons pour des révisions enrichies.
   - **Organisation par sets et tags** : Les cartes pourront être regroupées par thèmes, catégories ou tags pour une gestion structurée.
   - **Import/Export** : Formats compatibles (CSV, Excel) pour partager, sauvegarder ou ajouter des contenus externes.
   - **Révision des flashcards** : Options de visualisation (recto, verso, avec ou sans média associé).

#### **4.2 Répétition espacée (SRS)**
   - **Algorithme SRS** : Adaptation automatique de la fréquence de révision en fonction des performances, permettant une rétention optimisée. Plusieurs mode disponible (lent, basique, rapide et expert).
   - **Suivi des performances** : Suivi statistique du taux de rétention et des cartes maîtrisées.

#### **4.3 Modes de révision**
   - **Mode standard** : Affichage recto/verso.
   - **Mode actif** : L’utilisateur doit entrer une réponse pour valider ses connaissances.
   - **Mode chronométré** : Révision en temps limité pour une mémorisation rapide.
   - **Mode "révision surprise"** : Mélange de cartes de plusieurs sets pour une révision croisée.
   - **Défis quotidiens** : Objectifs de révision définis (ex : 50 cartes par jour).

#### **4.4 Gamification**
   - **Badges et récompenses** : Déblocage de badges pour accomplissements spécifiques (ex : mémoriser toutes les capitales).
   - **Progression visible** : Barres de progression par set, rendant la progression motivante.

#### **4.5 Statistiques d’apprentissage**
   - **Suivi des sessions** : Temps de révision, taux de bonnes réponses.
   - **Visualisation graphique** : Graphiques montrant les performances et les progrès dans le temps.
   - **Analyse des erreurs** : Mise en avant des cartes souvent oubliées pour une révision ciblée.

#### **4.6 Notifications et rappels**
   - **Rappels quotidiens** : Notifications pour assurer une régularité dans les révisions.
   - **Alertes de révision optimale** : Propositions de révision basées sur l’algorithme SRS et les performances.

---

## 6. Exigences non fonctionnelles

#### **5.1 Spécifications techniques**
   - **Plateforme cible** : Compatible avec **Windows**, **MacOS** et éventuellement **Linux**.
   - **Langages et technologies** : python3 recommandé pour assurer la maintenabilité.
   - **Mode hors ligne** : Totalement autonome une fois installée.
   - **Installation** : Simple, via un exécutable ou un package en fonction du système.
   - **Mise à jour** : Via fichier téléchargé manuellement (pas d'accès direct internet).

#### **5.2 UI/UX (Interface et expérience utilisateur)**
   - **Interface ludique** : Interactive, avec badges, icônes, et choix de thèmes visuels (ex : "Savant", "Explorateur").
   - **Accessibilité** : Utilisation de raccourcis clavier pour naviguer rapidement.
   - **Mode nuit et jour** : Pour éviter la fatigue visuelle lors de sessions prolongées.
   - **Affichage des statistiques** : Tableau de bord clair et intuitif.

#### **5.3 Contraintes**
   - **Fonctionnement local** : Aucune donnée n’est stockée en ligne.
   - **Performance** : L’application doit être légère et fluide, sans ralentir le système.

---

## 7. Enveloppe budgétaire

Le budget alloué est de **10 000 à 15 000 EUR** pour l’ensemble des phases de développement : conception, tests, assurance qualité, et conception de l’interface.

---

## 8. Échéancier et gestion du projet

Voici les moments clés où un retour serait idéal :

- Après la conception et le maquettage initial (fin du 1er mois) : Pour valider le design général, l’interface, et les fonctionnalités principales sur maquette.

- À mi-parcours du développement fonctionnel (fin du 2e mois) : Permet d’évaluer les fonctionnalités de base déjà intégrées, comme la création de flashcards et l’organisation en sets.

- Avant les tests utilisateurs (fin du 4e mois) : Un retour ici permettra de vérifier l’application presque finalisée, avant qu’elle ne soit testée en conditions réelles.

- Pendant la phase de tests utilisateurs et ajustements (5e à 6e mois) : Des retours réguliers durant les tests pour ajuster l’application en fonction des réactions et des suggestions de Jean-Révise.


---
## 9.Prototype/MVP

Contenu du MVP :
Création et gestion de flashcards :

- Fonctionnalité de création de cartes avec du texte simple.
- Organisation des cartes en sets pour regrouper par thèmes ou matières.
Mode de révision basique :

- Un mode standard permettant la révision en recto/verso, où Jean-Révise peut afficher une question sur le recto et vérifier sa réponse en retournant la carte.
- Algorithme de répétition espacée (SRS) basique :

Une première version simple du SRS, qui ajuste la fréquence des révisions en fonction des réussites et erreurs de Jean-Révise.
Statistiques minimales :

- Affichage d’informations basiques sur le nombre de cartes révisées et le pourcentage de bonnes réponses pour un suivi élémentaire des progrès.
Objectif du MVP :
- L’objectif est de tester la création, la gestion et la révision des flashcards, ainsi que de vérifier la logique de répétition espacée pour voir si elle répond aux attentes de Jean-Révise en matière de mémorisation.

---

## 10. Critères de succès

L'application sera considérée réussie si elle :
- **Fonctionne sans connexion** sur un ordinateur.
- **Assure une création, organisation et révision fluide des flashcards**.
- **Intègre efficacement le SRS** pour une mémorisation optimale.
- **Fournit une interface intuitive et engageante** avec des options de suivi de progression motivantes. 

