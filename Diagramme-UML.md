
[Diag.drawio.pdf](https://github.com/user-attachments/files/17844838/Diag.drawio.pdf) - version PDF
--
![diag drawio](https://github.com/user-attachments/assets/890461f4-5658-44cf-9fac-5102d2cda808)


Pour réaliser ce diagramme UML, il a fallu faire de nombreux choix par rapport à la logistique entre chaque élément, voici quelques notes quant à notre réflexion :

Les groupe de cartes seront composés de plusieurs flashcards via une agrégation, ces mêmes groupes seront ceux utilisé par l’application pour les sessions de révision.
Pour les rappels et la révision SRS, nous avons décidé de faire 2 méthodes de création de rappels :
-	La première est un élément directement accessible dans l’application qui permettra de paramétrer l’heure des rappels journaliers.
-	La deuxième est une méthode autonome qui créera un rappel une fois la session de révision terminée, un groupe de révision sera créé à partir des cartes n’ayant pas eu un niveau de révision adéquat (Ce choix justifie le lien entre les rappels et les groupes, car ce sont les groupes qui déterminent les cartes à prioriser, et non les cartes individuellement.).

Le mode de révision sera simplement actualisé via l’application.

Les badges seront obtenables via les statistiques, l’application fera monter les points d’expérience dans les stats lors des activités de révision. Une fois un palier atteint, une demande sera automatiquement envoyée pour débloquer le prochain badge.
