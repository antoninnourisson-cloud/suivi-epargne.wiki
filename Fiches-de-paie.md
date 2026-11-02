L'écran **Fiches de paie** (dans **Pilotage** › **Fiches de paie**) garde vos fiches et en tire les chiffres exacts de votre salaire.

## Avant de commencer

Il faut deux clés, dans **Paramètres** (thème IA et fiches de paie) :

- une **clé API Gemini** pour lire la fiche (elle reste sur cet appareil) ;
- une **clé API Google Picker** pour choisir la fiche sur votre Drive (si le sélecteur affiche « The API developer key is invalid », voir la [FAQ](FAQ)).

Voir [Premiers pas](Premiers-pas). Chaque analyse utilise votre propre quota Gemini.

## Importer une fiche

1. Déposez votre fiche de paie (PDF) sur votre Google Drive.
2. Dans Pécule, **Importer depuis Drive** et choisissez la fiche. Pécule n'a accès qu'au fichier que vous choisissez.
3. **Analyser avec l'IA** : Gemini en extrait les montants clés.

## Importer la fiche depuis le rituel « Ma paie »

Vous n'avez pas besoin de passer par cet écran : à l'étape **« Votre paie »** du rituel **« J'ai reçu ma paie »** (voir [Paie et Pilotage](Paie-et-Pilotage#le-rituel-jai-reçu-ma-paie)), la section **Fiche de paie** propose les mêmes boutons (**Importer depuis Drive**, **Choisir sur l'appareil**) et **Saisir à la main**. La lecture par Gemini, la relecture obligatoire, le contrôle croisé des montants et le choix **Remplacer / Ajouter** sont les mêmes : c'est le même module. La fiche enregistrée apparaît dans la liste de cet écran, son **net payé** préremplit le **Montant reçu**, et elle reste liée à la paie. Sans clé Gemini, saisissez ses montants à la main, ou passez l'étape.

La fiche d'un mois est celle de la paie versée le mois **précédant** le mois d'épargne (la fiche d'octobre pour « Épargne de novembre »).

## Rattachement à la paie

Une fiche importée **depuis cet écran** se rattache à la paie déjà déclarée pour le même mois, si elle existe. Si son net payé diffère du montant reçu, Pécule propose **« Ajuster à … »** le montant reçu (avec **Annuler**). Rien n'est modifié sans votre accord.

## Choisir sur l'appareil

Sans passer par Drive : **« Choisir sur l'appareil »**, puis un PDF ou une image (15 Mo au plus). La fiche est lue sur place, comme pour un partage, et n'est copiée nulle part sur Drive. Il faut seulement la clé Gemini.

## Partager une fiche vers Pécule

Avec l'app **installée** sur Android (Chrome), une fiche reçue par e-mail ou rangée dans Drive s'importe sans passer par le sélecteur : dans **Fichiers**, appui long sur la fiche, **Partager**, puis **Pécule** ; dans **Drive**, **⋮**, **Envoyer une copie**, puis **Pécule** ; depuis **Gmail**, téléchargez d'abord la pièce jointe, puis partagez-la depuis Fichiers (détails dans la [FAQ](FAQ#partager-une-fiche-depuis-gmail-ou-drive)). L'app s'ouvre (après le verrou, s'il est activé) et demande **« Que voulez-vous importer ? »**, en affichant le nom, la taille et l'heure de réception du fichier ; si vous n'avez rien partagé, **Annulez** : le fichier est effacé sans être lu. Ensuite : choisissez **Fiche de paie**. La fiche devient l'import en cours de cet écran : **Analyser avec l'IA**, ou **Saisir à la main**, puis relecture comme d'habitude.

Ce chemin demande seulement la clé Gemini (pas la clé Picker). Sans clé Gemini, Pécule le dit, propose d'ouvrir **Paramètres**, rubrique **« Clés et services »**, et le fichier reçu est effacé : partagez-le à nouveau une fois la clé ajoutée. PDF et images (PNG, JPEG, WebP) seulement, 15 Mo au plus.

Une fiche partagée **n'est pas copiée sur votre Drive** : Pécule garde son nom et les montants validés, sans lien **Ouvrir sur Drive**.

Si Gemini est très sollicité, Pécule réessaie et change de modèle automatiquement. En cas d'échec, **Réessayer l'extraction**, ou saisissez les montants à la main.

## Relire avant d'enregistrer

La relecture est obligatoire : l'extraction automatique peut se tromper. Si les montants ne se recoupent pas (net avant impôt moins impôt prélevé différent du net payé à 1 € près, net imposable ou net au-dessus du brut, brut moins charges très loin du net), un encadré **« Ces montants ne se recoupent pas »** vous le dit et marque les champs **« À relire »** ; il ne bloque jamais l'enregistrement. Vérifiez et corrigez :

- **Période** (AAAA-MM) et **Employeur** ;
- **Brut**, **Charges salariales**, **Net imposable** ;
- **Net à payer avant impôt**, **Impôt prélevé à la source**, **Net payé** (viré en banque) ;
- **Mutuelle** (part salarié), **Tickets restaurant**, **Remb. Navigo**.

Puis **Enregistrer**. Si une fiche existe déjà pour ce mois, Pécule demande : **« Remplacer la fiche de … »** (l'ancienne est retirée) ou **« Ajouter (deux fiches ce mois-ci) »**, par exemple pour une prime versée à part. La déclaration et le calcul du LEP comptent une fiche par mois, sauf celles que vous avez ajoutées ; sans ajout, seule la plus récente d'un même mois compte.

## Ce que Pécule en fait

- **Évolution du net** : un graphique de votre salaire fiche par fiche.
- **Utiliser pour le Pilotage** : le Pilotage reprend les chiffres exacts de cette fiche, sans calcul (voir [Paie et Pilotage](Paie-et-Pilotage)).
- **Hausse de salaire repérée** : l'Accueil vous propose d'augmenter votre épargne mensuelle d'autant. Si c'est une prime ponctuelle, ignorez.
- **Avantages salariaux** : dans **Paramètres** (thème entreprise : avantages et prélèvements), **« Utiliser mes fiches de paie »** reprend Navigo, titres-restaurant et mutuelle.
- **Déclaration de revenus** : les fiches de l'année servent à vérifier les salaires et l'impôt prélevé (voir [Fiscalité](Fiscalite)).
- La date d'une fiche sert à caler le début du « mois » des [bons mois](Motivation).

## Le contrôle des écarts

Une fiche qui s'écarte nettement des précédentes est marquée **« À vérifier »**, et l'Accueil vous le signale. Pécule compare le net payé, le net avant impôt et le brut à la **médiane des six fiches précédentes** : un écart de plus de 15 % (et d'au moins 50 €) déclenche l'alerte. Il faut au moins trois fiches précédentes pour juger.

Ce n'est pas forcément une erreur : une prime, des heures supplémentaires ou une absence expliquent souvent l'écart. C'est une invitation à vérifier la fiche.

## Vos données

La fiche reste sur votre Drive. Pécule garde les montants relevés et un lien vers le fichier (**Ouvrir sur Drive**). Une fiche partagée vers Pécule reste sur l'appareil le temps de l'import seulement, puis est effacée ; seuls son nom et les montants sont enregistrés. Une fiche de paie contient des informations personnelles (nom, adresse, numéro de sécurité sociale, salaire) : avec l'offre gratuite de Gemini, Google peut utiliser ce qui lui est envoyé. Voir [Confidentialité et sécurité](Confidentialite-et-securite).
