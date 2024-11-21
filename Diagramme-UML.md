
[Diag.drawio.pdf](https://github.com/user-attachments/files/17844838/Diag.drawio.pdf) - version PDF
--
![diag drawio](https://github.com/user-attachments/assets/890461f4-5658-44cf-9fac-5102d2cda808)


Ce diagramme UML décrit une application de révision basée sur des flashcards, intégrant des rappels, des statistiques et des récompenses sous forme de badges.

1. **Application** est la classe principale, qui centralise les fonctionnalités de gestion des flashcards, des rappels, des badges et des statistiques. Elle peut créer des flashcards, importer des cartes à partir d'un fichier CSV, envoyer des rappels, débloquer des badges et afficher des statistiques de révision.

2. **Flashcard** représente une carte de révision, contenant un titre, une question, une réponse et un niveau de révision. Elle est associée à l'**Application**, qui peut en créer plusieurs. La classe contient des méthodes pour réviser (`review()`) et évaluer les réponses (`evaluate_response()`).

3. **Set** est un regroupement de plusieurs flashcards. La relation de composition entre **Set** et **Flashcard** signifie que chaque ensemble est constitué d'au moins une carte. L'application peut utiliser des ensembles de cartes pour organiser la révision.

4. **Reminder** permet d’envoyer des notifications à l'utilisateur pour réviser des flashcards spécifiques. **Application** peut déclencher plusieurs rappels à des dates et heures définies. Chaque rappel contient une liste de cartes à réviser, et la méthode `send_reminder()` est utilisée pour notifier l'utilisateur.

5. **Badge** représente un système de récompense. Chaque badge possède un nom, une description et une condition de réussite. **Application** peut débloquer des badges en fonction des progrès de l’utilisateur, ce qui motive l’apprentissage. La méthode `assign_badge()` permet d’attribuer un badge une fois les conditions remplies.

6. **Statistics** calcule et affiche les progrès de l’utilisateur dans l'application. Elle possède des méthodes pour calculer le progrès (`calculate_progress()`), générer des graphiques (`generate_graphics()`) et afficher les résultats (`display()`). **Application** utilise les statistiques pour évaluer les performances de révision.

Ce modèle montre comment **Application** centralise la gestion des flashcards, des rappels, des badges et des statistiques pour une expérience d’apprentissage enrichie et engageante.

**La description du diagramme à été réalisé avec l'aide de ChatGPT.**