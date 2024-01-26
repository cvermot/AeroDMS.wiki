# Ajout d’un pilote
La fonction d’ajout de pilote permet de saisir un nouveau pilote et est accessible via le bouton <img src='https://github.com/cvermot/AeroDMS/blob/main/ressources/account-tie-hat.svg' height='20' title="Ajouter un pilote">.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/cvermot/AeroDMS/images/DialogueAjoutPilote.png" width="250" title="Fenêtre de dialogue d'ajout de pilote">

*Fenêtre de dialogue d'ajout de pilote (AeroDMS v2.0)*
</p>

Les champs obligatoires sont :
* Nom,
* Prénom,
* Aéroclub (permet de savoir à quel ordre seront demandés les chèques de subvention).

Il est conseillé de remplir le champ adresse mail. Il est possible d'ajouter plusieurs mails pour un pilote en les séparant par un point virgule.

Le champ "Type d’aéronef préféré" et la case à cocher "Ayant-droit" est utilisé à des fins statistiques.
 
# Ajout d’une cotisation annuelle
 
# Ajout d’une sortie
 
# Ajout d’une facture
Les factures concernent les vols, les dépenses liées aux sorties, les dépenses liées au fonctionnement. Le traitement d’une facture commence toujours par l’ouverture de celle-ci dans le logiciel, via le bouton<img src='https://github.com/cvermot/AeroDMS/blob/main/ressources/airplane-plus.svg' height='20' title="Ajouter une facture">. Cela provoque le passage dans l’onglet "Ajout dépense" sous-onglet "Heures de vol".
## Factures vol
### Ajout d’une facture vol
Une fois la facture du vol ouverte, il faut saisir les informations du premier vol de la facture. A la validation, la facture est sauvegardée dans le logiciel et supprimée du répertoire des factures à traiter, puis il est possible de saisir les vols suivants si la facture couvre plusieurs vols. Une même facture ne peut être attribuée qu’a un seul pilote, pour cette raison, le champ de sélection du pilote n’est plus modifiable une fois le premier vol de la facture saisi. Une fois tous les vols de la facture saisis, il est possible d’ouvrir une nouvelle facture, ce qui permettra de sélectionner un autre pilote.
 
Lors de la saisie d’un vol, il est vérifié que le pilote est bien à jour de sa cotisation pour l’année du vol. Si ce n’est pas le cas, alors la saisie du vol est refusée. Il est alors possible de saisir la cotisation du pilote via la fonction dédiée sans perdre les données saisies pour le vol. 

Une fois le vol saisi, le montant de la subvention et la subvention restante sont affichées dans la barre d’état (en bas à gauche).
 
NOTA : le champ type d’aéronef est renseigné automatiquement à partir du "Type d’aéronef par défaut" du pilote sélectionné. Cette donnée n’est utilisée qu’à des fins statistiques, une erreur sur ce champ est donc sans conséquences sur les demandes de remboursement.
### Modification d’un vol
Il est possible de modifier un vol saisi, en faisant clic droit sur le vol dans la liste des vols puis "Éditer le vol". Les champs modifiables dépendent de si la facture est déjà soumise au CSE. Pour un vol soumis au CSE, les montants et durée de vol ne sont plus modifiables.
### Suppression d’un vol
Il est possible de supprimer un vol saisi et non encore soumis au CSE, en faisant clic droit sur le vol dans la liste des vols puis "Supprimer le vol".
## Factures de sorties et de fonctionnement
Après ouverture de la facture, passer dans le sous onglet "Facture" et saisir les informations sur la facture.
 
# Ajout d’une recette
Les recettes concernent les balades et les sorties. Il faut se positionner dans l’onglet "Ajout recette", puis saisir les informations sur le chèque, et sélectionner le ou les vols de sortie ou balade concernés par la recette. Pour assurer la traçabilité, il est conseillé de saisir le nom de l’émetteur du chèque, la banque et le numéro de chèque.
