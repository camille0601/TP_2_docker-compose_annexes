TP Docker Compose : Architecture Microservices (Frontend + Backend)
📝 Présentation du projet
Ce projet consiste à mettre en place une infrastructure web complète utilisant Docker Compose. L'objectif est de faire fonctionner deux services distincts qui communiquent ensemble :

Un Backend (API) qui traite les données.

Un Frontend (Interface Web) qui affiche les données à l'utilisateur final.

🏗️ Architecture du projet
L'application repose sur deux conteneurs orchestrés :

Service Backend (Python/Flask) :

Expose une route API /api/message.

Retourne un message au format JSON.

Inclut la gestion du CORS (flask-cors) pour permettre au navigateur d'interroger l'API en toute sécurité depuis une autre origine.

Service Frontend (Nginx/HTML) :

Serveur web léger Nginx servant une page index.html.

Utilise du JavaScript (fetch) pour récupérer les données du backend en temps réel et les injecter dans le DOM.

🚀 Guide de démarrage rapide
1. Prérequis
Assurez-vous que Docker et Docker Desktop sont installés et lancés sur votre machine.

2. Accès au projet
Ouvrez un terminal (PowerShell ou CMD) et déplacez-vous précisément dans le dossier racine de votre projet :

3. Lancement de l'infrastructure
Pour construire les images personnalisées et démarrer les deux services simultanément, lancez :

Note : Le flag --build est important ici pour forcer la reconstruction des images si vous avez modifié les Dockerfiles ou le code source.

4. Vérification et Tests
Test du Backend via Terminal : Ouvrez un second terminal et vérifiez que l'API répond bien :

Consultation de l'interface : Ouvrez votre navigateur et rendez-vous sur :
👉 http://localhost:8080

💡 Notes techniques importantes
Le rôle du CORS : Sans l'extension flask-cors dans le backend, le navigateur bloquerait la requête du frontend pour des raisons de sécurité (politique de même origine).

Communication via le navigateur : Le script JavaScript s'exécute chez le client (votre navigateur). C'est pourquoi l'URL de l'API utilise localhost:5000 et non le nom du service Docker interne.

Gestion des ports :

5000 : Port exposé pour l'API Flask.

8080 : Port exposé pour le serveur Nginx (mappé sur le port 80 interne).

🛠️ Commandes de maintenance
docker-compose ps : Vérifier l'état et la santé des conteneurs.

docker-compose logs -f : Suivre les journaux d'activité en temps réel.

docker-compose down : Arrêter et supprimer proprement les conteneurs et les réseaux créés.