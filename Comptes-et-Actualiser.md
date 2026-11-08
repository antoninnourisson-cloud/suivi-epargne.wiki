Vos comptes, leurs soldes et tout ce qui les fait bouger.

## Les types de compte

Lors de la création d'un compte, choisissez son type : livrets réglementés (Livret A, LDDS, LEP), **livret bancaire**, **CEL** et **PEL** (le régime fiscal dépend de la date d'ouverture), **compte à terme**, compte courant, PEA, compte-titres, assurance vie, PER, PEE, crypto, immobilier, et « Autre » (disponible, ou marqué bloqué). Le type règle le plafond de versement, l'impôt en cas de retrait et la façon de compter les intérêts.

## Part propre et part des parents

Chaque compte a deux parts :

- **Ma part** : votre argent ;
- **Part des parents** : de l'argent que vos parents vous ont confié, s'il y en a.

Le total affiché par la banque est toujours la somme des deux, au centime. Pécule ne compte que votre part dans votre épargne, et ne propose jamais de retirer l'argent de vos parents. Voir [Parents et restitution](Parents-et-restitution).

L'écran **Comptes** (onglet **Soldes**, barre du bas ou menu latéral) liste vos comptes avec les deux parts. Touchez un compte pour voir ses mouvements (sur deux lignes sur téléphone, **« Voir plus »** après les 20 derniers), le modifier ou le supprimer ; sur téléphone, renommer et supprimer se trouvent dans le menu **⋮** de chaque mouvement.

Dans l'ajout rapide, la puce **« Intérêts »** (et tout dépôt dont le libellé dit « intérêts ») crée un mouvement **hors épargne** : il augmente le solde sans compter dans « Placé ». Si vous avez ajouté des intérêts ainsi avant cette règle, ouvrez le **Journal** (**Comptes** › **Mouvements**) et marquez-les **« Pas de l'épargne »**.

## Actualiser les soldes

L'écran **Actualiser les soldes** sert à reporter ce que vous voyez dans votre app bancaire. Une ligne par compte, à déplier. Trois façons de saisir :

- **Nouveau solde** : le nouveau montant de votre part (et de celle de vos parents s'il y en a une) ;
- **Total banque** : le total affiché par la banque. Votre part est recalculée, celle de vos parents ne change pas ;
- **Ajuster** : **« + Ajouter »** ou **« − Retirer »** un montant, sur **Ma part** ou sur **Parents**.

Indiquez la **Date du relevé**. La variation s'affiche dès la saisie. **« Tout enregistrer »** n'est actif qu'après une modification ou une confirmation.

Chaque ligne dit depuis quand le solde du compte est vérifié. Si le solde de votre app bancaire n'a pas bougé, touchez **« Inchangé »** : Pécule date simplement le constat, sans créer de mouvement, et le rappel « Solde à vérifier » s'éteint (annulable ensuite, comme le reste). Ailleurs dans l'app (Mes comptes, Rendement), le même geste s'appelle **« Confirmer le solde »**.

Des intérêts de l'année proposés en janvier ou février sont datés du **31 décembre** de leur année. Un montant écrit « 12.500 » est refusé comme ambigu : écrivez 12 500 ou 12,5.

**« Lire un relevé »** (en haut de l'écran, ou sur la fiche d'un compte) : choisissez le PDF ou la capture d'écran du relevé de votre banque, depuis votre appareil. Gemini le lit avec votre clé (voir [Confidentialité et sécurité](Confidentialite-et-securite)), puis Pécule vous propose le compte concerné, le nouveau solde et les opérations à ajouter. Les doublons sont décochés. **Rien n'est enregistré avant « Importer »**, et un message **« Annuler »** reste ensuite affiché. Pour un compte courant ou un placement, seul le solde est repris par défaut. Si le relevé est plus ancien que le compte, son solde n'est repris que si vous le demandez.

**Fichier OFX ou CSV** : le même bouton accepte aussi un fichier `.ofx`, `.qfx` ou `.csv` de votre banque. Il est **lu sur votre téléphone** par Pécule lui-même : rien n'est envoyé, et aucune clé Gemini n'est nécessaire. La relecture et l'import sont ensuite identiques. Un fichier OFX peut contenir plusieurs comptes (devise autre que l'euro refusée). Pour un CSV, Pécule devine le séparateur, l'encodage, la ligne d'en-tête et les colonnes (date, libellé, montant ou débit et crédit, solde) ; si ce n'est pas sûr, une étape **« Colonnes du fichier »** vous laisse les choisir, avec un aperçu des trois premières lignes. Un CSV sans colonne de solde ne propose que les opérations : le solde reste à actualiser. Vous pouvez aussi partager le fichier vers Pécule depuis l'app Fichiers ou l'app de votre banque : « Lire un relevé » s'ouvre directement.

Pour un PEA, une assurance vie ou de la crypto, renseignez aussi les **Versements cumulés** : Pécule sépare alors ce que vous avez versé (votre épargne) de ce que le placement a gagné ou perdu (variation de valeur).

**Conseil quinzaine** : si vous retirez d'un livret en cours de quinzaine, Pécule vous signale qu'attendre quelques jours éviterait de perdre des intérêts.

## Virements

Il n'y a plus d'écran Virements : le virement se fait dans le bouton **« Mouvement »** (en bas à droite, ou **« Ajouter un mouvement »** dans le menu latéral), en choisissant **Virement** à côté de **Dépôt** et **Retrait**. Choisissez le compte **Depuis** et le compte **Vers** : un virement qui entamerait la part de vos parents est refusé, et un message **« Annuler »** le défait. Dans **Comptes** › **Mouvements**, **« Faire un virement »** ouvre la même feuille, déjà sur Virement.

Au même endroit, le panneau **Récurrents** garde les échéances qui reviennent chaque mois (versement ou retrait, jour du mois). À l'échéance, l'Accueil vous propose de l'enregistrer : rien n'est ajouté sans votre accord.

## J'ai besoin d'argent : où le prendre ?

Sous **Dépôt**, **Retrait** et **Virement**, le bouton **« Mouvement »** a un lien **« J'ai besoin d'argent : où le prendre ? »** (le même lien est dans **Comptes** › **Mouvements**, près de **« Faire un virement »**). Indiquez le montant et le jour où il vous le faut (aujourd'hui par défaut) :

- Pécule propose où le prendre **en coûtant le moins** : vos livrets d'abord, du plus petit taux au plus grand, le **LEP en dernier** ; ensuite seulement l'**assurance vie**, puis le **PEA** de plus de 5 ans. Jamais le PER, le PEE, le PEL, un compte à terme ou l'immobilier, ni un PEA de moins de 5 ans (un retrait le fermerait). **La part de vos parents n'est jamais touchée.** À coût égal, un seul compte plutôt que plusieurs.
- Chaque ligne dit ce qu'elle coûte en euros, par exemple « Prendre 800 € sur le Livret A : environ 2 € d'intérêts perdus d'ici la fin de l'année », avec l'impôt pour une assurance vie ou un PEA. Comptes et montants se corrigent.
- Si le retrait fait passer votre **épargne de précaution** sous son objectif, Pécule le dit (« Votre épargne de précaution passera à 4 200 €, sous son objectif de 6 000 € ») ; si votre épargne ne suffit pas, il dit combien il manque.
- **Pour aujourd'hui** : **« Enregistrer »** vire chaque montant sur votre compte courant (celui de la paie), en une fois, avec un seul **« Annuler »**. Sans compte courant, ce sont de simples retraits.
- **Pour plus tard** : **« Prévoir le retrait »**. Pour un livret, Pécule choisit le meilleur jour, le 1er ou le 16 qui précède votre besoin (retiré ce jour-là, l'argent garde les intérêts de la quinzaine précédente). Ce jour-là, une tâche apparaît dans **« À faire »** sur l'Accueil : **« Enregistrer »** fait les virements, **« Supprimer »** l'efface.

## Taux des livrets

Quand un taux change, saisissez le **Nouveau taux** et sa date d'effet (**À partir du**). Il s'applique d'un coup à tous les livrets du même type. Les intérêts sont calculés avec l'ancien taux avant cette date et le nouveau après. Le Livret A et le LDDS sont à **1,7 % depuis le 1er août 2026** : vérifiez que vos livrets portent bien ce taux depuis cette date.

### « Les taux ont changé »

Quand la [veille fiscale](Fiscalite) relève un nouveau taux officiel du Livret A, du LDDS ou du LEP, une tâche apparaît dans **« À faire »** sur l'Accueil, « Les taux ont changé », avec l'ancien et le nouveau taux et leur date d'effet (1er février ou 1er août). **« Voir et appliquer »** ouvre une feuille :

- une ligne par groupe de livrets : taux actuel, **Nouveau taux** et **À partir du**, déjà remplis d'après la veille et corrigeables, avec les comptes concernés et la source ;
- **« Vos autres comptes »** : vos livrets bancaires et votre assurance vie (fonds euros), avec leur taux actuel. Si votre banque ou votre assureur l'a changé, saisissez le nouveau ; une ligne laissée vide ou inchangée ne change rien. Ils prennent la même date d'effet, sauf si vous la changez ;
- **« Appliquer »** change tous ces taux en une fois (le LDDS avec le Livret A), avec un seul **« Annuler »** ; **« Ignorer ces taux »** écarte la proposition.

Rien ne change sans un clic, et Pécule ne propose jamais de taux officiel qu'il n'a pas relevé. La même feuille s'ouvre à la main depuis **Actualiser**, avec le lien **« Un taux a changé ? »** : elle montre alors vos autres comptes seulement, à la date du jour.

## Journal

Le **Journal** (« Journal des modifications », dans **Comptes** › **Mouvements**) montre tout ce qui a changé : versements et retraits, part des parents, variations de valeur, taux, restitution. Vous pouvez l'afficher compte par compte. Pour retrouver un mouvement précis, utilisez la recherche de **Comptes** (libellé, montant, « 09/2026 »…).

- **« Pas de l'épargne »** : pour un mouvement qui n'en était pas (correction, intérêts, argent en transit). Il reste dans vos soldes mais sort de « Placé » et des bilans. **« Compter comme épargne »** fait l'inverse.
- **« Repartir de zéro pour le suivi de l'épargne »** : seuls les mouvements à partir d'une date comptent dans « Placé depuis la paie », le taux d'épargne et les bilans. Vos soldes et leur historique ne changent pas, rien n'est effacé.
- Des **mouvements qui s'annulent** (même compte, même jour), souvent des tests, sont repérés : **« Les supprimer »** en un clic.

## Annuler une erreur

Quand vous supprimez un mouvement, un compte ou une charge, un message **« Annuler »** reste affiché 10 secondes (plus longtemps si la souris ou le focus est dessus). Il remet tout exactement comme avant, soldes compris.

Un changement de taux peut aussi être annulé depuis le Journal. Les mouvements de restitution s'annulent uniquement depuis **Comptes** › **Parents** (la Part parentale).

## Historique

L'onglet **Évolution** (**Analyses** › **Évolution**, l'ancien Historique) enregistre automatiquement un point chaque mois : votre patrimoine (votre part, le capital de vos parents, le total) et vos charges fixes, mois par mois. C'est aussi là que se trouvent le **bilan annuel** et **« Votre année »** (voir [Motivation](Motivation)).

### Clôture de l'année

En janvier et février, **Analyses** › **Évolution** (et l'Accueil, en tête de « À faire ») vous propose la **Clôture de l'année** : une liste dans l'ordre au lieu de rappels épars. Soldes au 31 décembre, intérêts crédités, relevés des placements, restitution des parents, « Votre année », déclaration de revenus, paramètres fiscaux de la nouvelle année, archive JSON et CSV. **« Clôturer »** arrête ensuite les rappels.

**« Ouvrir la clôture »** (tâche de l'Accueil ou carte d'Évolution) ouvre une seule feuille, plein écran sur téléphone, où tout se saisit sur place :

- **Soldes au 31 décembre** : corrigez le solde, ou cochez « Inchangé » ;
- **Intérêts** : pour chaque livret, « Calculé par Pécule : 168,40 € » et le champ « Crédité par la banque », prérempli. Si la banque a crédité autre chose, l'écart s'affiche (« 2,30 € de moins que prévu ») ; au-delà de 5 €, Pécule rappelle les causes possibles (un retrait en milieu de quinzaine, un taux changé en cours d'année). Le montant crédité est enregistré tel quel, sans écart reproposé ensuite, et le solde de l'étape 1 suit la correction. Pécule ne compte pas ces intérêts comme de l'argent mis de côté, comme dans Actualiser ;
- **Relevés annuels** (assurance vie, PEA…) : valeur au 31 décembre, versements de l'année, et taux servi du fonds euros (« Taux inchangé » s'il n'a pas bougé). Avec une clé Gemini, **« Lire le relevé »** préremplit ces champs depuis le PDF ou la photo du relevé : vous relisez avant d'enregistrer ([Fiscalité](Fiscalite#le-relevé-annuel-dun-placement-lu-dans-la-clôture)) ;
- **Restitution** (s'il reste du capital de vos parents) : le montant à rendre compte par compte (par exemple « LEP : 5 000 € · Livret A : 4 460 € ») et le total, avec les intérêts de l'année qui vous restent. « Préparer la restitution » ouvre Part parentale : la restitution se fait toujours à la main ;
- **Objectif de l'année suivante** (« Objectif 2027 »), prérempli d'après le rythme de votre plan (par exemple 771 € par mois, soit 9 252 €), avec en repère ce que vous avez mis de côté dans l'année écoulée. Il s'affiche ensuite sur l'Accueil, dans la carte de l'objectif du mois (« Objectif 2027 : 1 200 € sur 9 000 € »). Pour le changer, rouvrez la clôture.

**« Enregistrer mes saisies »** enregistre toutes ces saisies d'un coup, avec un seul **« Annuler »**, et la feuille reste ouverte. Le compteur (« 3 étapes sur 9 faites ») avance dès qu'une étape est complète ; une étape faite se replie en une ligne, touchez-la pour la rouvrir. Les autres étapes (déclaration, paramètres fiscaux, « Votre année », archive) gardent leurs boutons dans la même feuille ; **« Clôturer »** est la dernière, et liste ce qui reste à faire avant de confirmer.

En décembre, l'Accueil met en tête **« Préparer la restitution du 1er janvier »** et les intérêts produits par le capital de vos parents (« environ 155 € à ce jour, 169 € au 31 décembre ») ; si la restitution n'est pas enregistrée à la date prévue, la tâche vous le rappelle.
