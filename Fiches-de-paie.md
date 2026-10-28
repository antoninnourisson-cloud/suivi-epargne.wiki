L'écran **Fiches de paie** (dans **Budget**) garde vos fiches et en tire les chiffres exacts de votre salaire.

## Avant de commencer

Il faut deux clés, dans **Paramètres** (thème IA et fiches de paie) :

- une **clé API Gemini** pour lire la fiche (elle reste sur cet appareil) ;
- une **clé API Google Picker** pour choisir la fiche sur votre Drive (si le sélecteur affiche « The API developer key is invalid », voir la [FAQ](FAQ)).

Voir [Premiers pas](Premiers-pas). Chaque analyse utilise votre propre quota Gemini.

## Importer une fiche

1. Déposez votre fiche de paie (PDF) sur votre Google Drive.
2. Dans Pécule, **Importer depuis Drive** et choisissez la fiche. Pécule n'a accès qu'au fichier que vous choisissez.
3. **Analyser avec l'IA** : Gemini en extrait les montants clés.

Si Gemini est très sollicité, Pécule réessaie et change de modèle automatiquement. En cas d'échec, **Réessayer l'extraction**, ou saisissez les montants à la main.

## Relire avant d'enregistrer

La relecture est obligatoire : l'extraction automatique peut se tromper. Vérifiez et corrigez :

- **Période** (AAAA-MM) et **Employeur** ;
- **Brut**, **Charges salariales**, **Net imposable** ;
- **Net à payer avant impôt**, **Impôt prélevé à la source**, **Net payé** (viré en banque) ;
- **Mutuelle** (part salarié), **Tickets restaurant**, **Remb. Navigo**.

Puis **Enregistrer**.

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

La fiche reste sur votre Drive. Pécule garde les montants relevés et un lien vers le fichier (**Ouvrir sur Drive**). Une fiche de paie contient des informations personnelles (nom, adresse, numéro de sécurité sociale, salaire) : avec l'offre gratuite de Gemini, Google peut utiliser ce qui lui est envoyé. Voir [Confidentialité et sécurité](Confidentialite-et-securite).
