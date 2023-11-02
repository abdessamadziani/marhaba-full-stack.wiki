# Dockerfile for React client :
FROM node:18.16-alpine

Working directory be app

Install Dependencies
COPY package.json .

Installing dependencies 
RUN npm install

copy local files to app folder
COPY . .

Exports
EXPOSE 3000

CMD ["npm","start"]

FROM node:18.16-alpine : Cette ligne spécifie l'image de base à utiliser pour le conteneur, dans ce cas, l'image node:18.16-alpine. Il s'agit d'une image légère basée sur Alpine Linux contenant Node.js.

WORKDIR /app : Cette ligne définit le répertoire de travail à l'intérieur du conteneur où les fichiers de l'application seront copiés et où les commandes seront exécutées.

COPY package.json . : Cette ligne copie le fichier package.json (qui contient la liste des dépendances de l'application) depuis l'hôte vers le répertoire de travail du conteneur.

RUN npm install : Cette ligne exécute la commande npm install à l'intérieur du conteneur pour installer les dépendances de l'application.

COPY . . : Cette ligne copie tous les fichiers et répertoires du répertoire de construction actuel (où se trouve le Dockerfile) vers le répertoire de travail du conteneur.

EXPOSE 3000 : Cette ligne spécifie le port sur lequel l'application écoute à l'intérieur du conteneur. Dans ce cas, le port 3000 est exposé.

commandes importantes de Docker que vous pouvez utiliser pour gérer vos conteneurs :
docker build -t <nom_image> <chemin_dossier> : Cette commande permet de construire une image Docker à partir d'un Dockerfile. Vous devez spécifier un nom d'image et le chemin vers le dossier contenant le Dockerfile.

docker run <nom_image> : Cette commande permet de créer et d'exécuter un nouveau conteneur à partir d'une image spécifiée. Le conteneur sera démarré en utilisant la commande par défaut définie dans le Dockerfile.

docker ps : Cette commande affiche les conteneurs en cours d'exécution. Vous verrez la liste des conteneurs actifs, y compris leur ID, leur nom, leur image, leur statut, etc.

docker stop <ID_conteneur> : Cette commande arrête un conteneur en cours d'exécution. Vous devez spécifier l'ID du conteneur que vous souhaitez arrêter.

docker rm <ID_conteneur> : Cette commande supprime un conteneur. Vous devez spécifier l'ID du conteneur que vous souhaitez supprimer. Assurez-vous que le conteneur est arrêté avant de le supprimer.

docker images : Cette commande affiche la liste des images Docker présentes sur votre système. Vous verrez les noms des images, leurs tags, leurs ID, leur taille, etc.

docker rmi <nom_image> : Cette commande supprime une image Docker de votre système. Vous devez spécifier le nom de l'image que vous souhaitez supprimer. Assurez-vous que l'image n'est pas utilisée par des conteneurs avant de la supprimer.

docker exec -it <ID_conteneur> : Cette commande permet d'exécuter une commande à l'intérieur d'un conteneur en cours d'exécution. Vous devez spécifier l'ID du conteneur et la commande que vous souhaitez exécuter. L'option -it permet d'interagir avec la commande.

docker logs <ID_conteneur> : Cette commande affiche les journaux (logs) d'un conteneur en cours d'exécution. Vous pouvez voir les messages de sortie générés par l'application à l'intérieur du conteneur.

docker-compose up : Cette commande permet de démarrer tous les conteneurs définis dans un fichier docker-compose.yml. Elle construit les images si nécessaire et les lance en utilisant les configurations spécifiées.