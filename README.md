# mediatekdocuments_rest

Ce dépôt regroupe les extensions apportées à l’API REST du projet MediatekDocuments.
Le dépôt d’origine, qui présente l’application initiale ainsi que son fonctionnement, est disponible à l’adresse suivante :
https://github.com/CNED-SLAM/rest_mediatekdocuments

## Fonctionnalités ajoutées

Plusieurs méthodes ont été ajoutées dans le fichier MyAccessBDD.php afin de répondre aux besoins de l’application C# MediatekDocuments.

### Gestion des livres
-'insertLivre' : ajoute un livre dans les tables 'document', 'livres_dvd' et 'livre' via une transaction.
-'updateLivre' : met à jour un livre dans les tables 'document' et 'livre' avec gestion transactionnelle.
-'deleteLivre' : supprime un livre après vérification de l’absence d’exemplaires et de commandes associées.

### Gestion des DVD
-'insertDvd' : ajoute un DVD dans les tables 'document', 'livres_dvd' et 'dvd' via une transaction.
-'updateDvd' : met à jour un DVD dans les tables 'document' et 'dvd' avec gestion transactionnelle.
-'deleteDvd' : supprime un DVD après vérification de l’absence d’exemplaires et de commandes associées.

### Gestion des revues
-'insertRevue' : ajoute une revue dans les tables 'document' et 'revue' via une transaction.
-'updateRevue' : met à jour une revue dans les tables 'document' et 'revue' avec gestion transactionnelle.
-'deleteRevue' : supprime une revue après vérification de l’absence d’exemplaires et d’abonnements.

### Gestion des commandes de livres et DVD
-'selectCommandesDocument' : récupère les commandes d’un document avec leur suivi.
-'insertCommandeDocument' : enregistre une commande dans les tables 'commande' et 'commandedocument'.
-'updateSuiviCommande' : met à jour le statut de suivi d’une commande.
-'deleteCommandeDocument' : supprime une commande si elle n’a pas encore été livrée.

### Gestion des abonnements aux revues
-'selectAbonnementsRevue' : récupère les abonnements liés à une revue.
-'selectAbonnementsExpirantBientot' : identifie les abonnements arrivant à expiration dans moins de 30 jours.
-'insertAbonnement' : enregistre un abonnement dans les tables 'commande' et 'abonnement'.
-'deleteAbonnement' : supprime un abonnement.les `commande` et `abonnement`.

### Gestion des exemplaires
-'selectExemplairesRevue' : modifiée pour inclure le libellé de l’état.
-'updateEtatExemplaire' : met à jour l’état d’un exemplaire.
-'deleteExemplaire' : supprime un exemplaire.

### Gestion des utilisateurs
- 'selectUtilisateur' : récupère un utilisateur via son login et mot de passe pour l’authentification.

## Modifications de sécurité
-Le fichier '.htaccess' a été ajusté pour renvoyer une erreur 400 si l’API est appelée sans paramètres.
-Ajout des règles suivantes pour permettre le fonctionnement de l’authentification Basic Auth en environnement de production :
```
RewriteCond %{HTTP:Authorization} ^(.+)$
RewriteRule ^(.*)$ - [E=HTTP_AUTHORIZATION:%1]
```

## Triggers ajoutés

- `after_livraison' : lorsqu’une commande passe au statut « livrée », des exemplaires sont automatiquement créés avec un identifiant séquentiel et un état initial « neuf ».

## Installation en local

Installer les outils nécessaires : WampServer, NetBeans et Postman.
Télécharger puis extraire le projet dans le dossier 'www' de WampServer, et renommer le dossier en 'rest_mediatekdocuments'.
Ouvrir un terminal en mode administrateur, se placer dans le dossier du projet et exécuter la commande 'composer install'.
Importer la base de données : récupérer le fichier 'mediatek86.sql', créer la base 'mediatek86' via phpMyAdmin, puis exécuter le script.
Ouvrir le projet avec NetBeans.
Pour tester l’API avec Postman, configurer une authentification Basic Auth (identifiants fournis par l’administrateur).

## API en ligne

L'API est accessible en ligne à l'adresse suivante :
http://rest-mediatekdocuments.4ntho.fr/
L'authentification est identique à celle en local.
