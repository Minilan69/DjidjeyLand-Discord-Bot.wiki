Bienvenue sur la page dédiée à l’**architecture du projet Djidjeyland Discord Bot** ! 🚀  
Découvrez comment ce bot a été conçu pour offrir des fonctionnalités robustes et une structure claire, facilitant son développement et sa maintenance.  

## **🛠️ Structure générale**  
L’architecture du bot est organisée en plusieurs dossiers et fichiers principaux pour garantir une **modularité maximale** et une **facilité d’évolution**.  

- **🎯 Objectif :** Simplifier l’ajout de nouvelles fonctionnalités et la gestion des commandes.  
- **📌 Point central :** Chaque fonctionnalité est isolée dans un fichier ou dossier spécifique pour une meilleure lisibilité.  

## **📂 `assets` - Ressources visuelles**  
Regroupe toutes les images, logos, et autres fichiers visuels utilisés par le bot.  

## **📂 `commands` - Commandes du bot**  
Organise les commandes en deux catégories distinctes pour une meilleure gestion :  
- **`admin/`** : Commandes réservées aux administrateurs (modération, gestion des membres)  
- **`public/`** : Commandes accessibles à tous les utilisateurs (économie, mini-jeux, etc.)  

## **📂 `events` - Gestion des événements**  
Centralise tous les événements déclenchés automatiquement par le bot, comme les nouveaux messages ou l’arrivée de nouveaux membres.  
- **🧩 Modularité :** Chaque événement est séparé dans son propre fichier pour une meilleure lisibilité  

## **📄 `index.js` - Point d’entrée du bot**  
Le fichier principal qui initialise le bot, connecte les commandes et active les événements. C'est le cœur du bot, où tout commence.  

## **🔑 Points forts de l’architecture**  
- **Modularité :** Chaque fonction est isolée dans un fichier, facilitant les modifications  
- **Extensibilité :** La structure est prête à accueillir de nouvelles fonctionnalités et améliorations au fil du temps.  

Cela permet d’assurer une maintenance efficace tout en permettant l’ajout facile de nouvelles fonctionnalités en fonction des retours des utilisateurs.