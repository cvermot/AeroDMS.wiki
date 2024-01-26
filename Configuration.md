L’outil est configuré via 2 fichiers de configuration
* Un fichier de configuration utilisateur
* Un fichier de configuration globale

# Fichier de configuration utilisateur

Ce fichier de configuration permet de spécifier où se trouvent les éléments communs de l’application :
* Chemin et nom de la base de données SQLite,
* Chemin vers le répertoire de stockage des factures,
* Nom de l’utilisateur (qui sera utilisé en tant que nom de trésorier sur les demandes de subventions),
* Répertoire de sortie des PDF généré,
* Répertoire par défaut où sont stockées les factures à traiter.

Ce fichier est créé automatiquement au premier lancement du logiciel et se trouve dans le répertoire d’installation de l’application (./AeroDMS/AeroDMS.ini). L’édition se fait manuellement (pas d’interface prévue dans le logiciel pour éditer ce fichier).

:warning: Pour les chemins, sous Windows, le séparateur est slash ("/") et non backslash ("\").

# Fichier de configuration globale

Ce fichier AeroDMS.ini est créé automatiquement au premier lancement du logiciel et est situé au même endroit que la base de données SQLite. Il contient des paramètres "métiers" et "systèmes" concernant l’application :
* [Métier] Montant de la subvention annuelle d’entrainement,
* [Métier] Montant de la cotisation annuelle,
* [Métier] Proportion et plafond du coût horaire de la subvention d’entrainement,
* [Métier] Proportion de subventionnement des balades,
* [Système] Délais entre 2 insertions en BDD, en millisecondes : ce délais permet de régler des soucis de double génération PDF liés au fait que le fichier SQLite est stocké sur un lecteur réseau. L’expérience montre qu’un délais de 50 ms est suffisant. En cas de nouvelle occurrence de double génération, on peut augmenter un peu cette valeur.

L’édition se fait manuellement (pas d’interface prévue dans le logiciel pour éditer ce fichier).