## Introduction
Le script [socket_server.py](https://github.com/Sleeeee/t201-dev-II/blob/main/sockets/socket_server.py) agit comme un simple serveur écoutant sur le port 17070. Il permet à jusqu'à cinq clients de se connecter simultanément, et de s'envoyer des messages.  L'utilisateur dispose de plusieurs commandes pour améliorer son expérience. Le script conserve également une trace des échanges dans le fichier `socket_server.log`. Ce logiciel a principalement été réalisé pour l'exercice.

Une IA générative a été employée dans les premières étapes du développement pour m'indiquer les bonnes pratiques liées à la programmation avec des sockets. L'intégralité du code a été écrite manuellement.

## Utilisation
Pour se connecter au serveur en localhost, il suffit d'exécuter un `netcat` sur le port 17070 de cette façon : `nc 127.0.0.1 17070`. Un client est désormais connecté. Plusieurs options lui sont alors disponibles : 
- `/help` : afficher les commandes disponibles
- `[message]` : envoyer un message à tous les utilisateurs (sauf lui-même)
- `/alias [username]` : définir ou changer son nom d'utilisateur
- `/whisper [username] [message]` : envoyer un message privé à l'utilisateur ciblé

## Présentation vidéo
Vous pouvez regarder [cette vidéo](https://ephec-my.sharepoint.com/:v:/g/personal/he202394_students_ephec_be/EScPJE0Cmt5IvjWlagauXB8Bc9nt9w5hJV7cACcJb0SHnQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=LU1rBh) pour obtenir un aperçu du fonctionnement de l'application.
