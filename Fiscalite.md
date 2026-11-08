Pécule estime l'impôt qui vous concerne au quotidien : sur votre salaire, sur vos placements, et pour vos dons. Ce sont des **estimations** : les sources officielles font foi.

## L'impôt sur le revenu

Dans **Pilotage** → **Réglages de la paie** → **Paie habituelle**, Pécule calcule l'impôt prélevé à la source d'après le barème progressif, la décote et l'abattement de 10 %. Vous pouvez aussi **forcer le taux** affiché par impots.gouv. C'est cet impôt qui permet d'estimer votre « super net » (voir [Paie et Pilotage](Paie-et-Pilotage)).

Le barème et les autres paramètres sont dans **Paramètres**, thème fiscalité : charges sociales, plafonds des livrets, barème de l'impôt sur le revenu (les barèmes précédents sont conservés). En janvier, l'Accueil vous signale le nouveau barème.

## Vos placements

L'onglet **Rendement** (**Analyses** › **Rendement**) montre :

- les **intérêts réellement acquis** depuis le 1er janvier (règle des quinzaines pour les livrets), les intérêts **attendus au 31 décembre**, et la part produite par le capital de vos parents (qui vous revient) ;
- le **manque à gagner** de l'argent qui dort sur un compte courant ;
- la **performance de vos placements** (PEA, assurance vie, compte-titres, crypto…) : gain et rendement annuel qui tient compte des dates de vos versements, avec, juste en dessous, ce qu'aurait rapporté le **Livret A sur la même période**, pour savoir si le risque a payé. Cette comparaison utilise les taux officiels du Livret A depuis 2014 (1,7 % depuis le 1er août 2026), sauf là où vous avez noté vous-même les taux sur votre Livret A : ce que vous avez noté reste prioritaire ; Le rendement **après inflation** est aussi affiché ;
- les **plus-values latentes** (valeur moins versements cumulés) et le **net si retiré maintenant** : ce qui vous resterait après impôt (prélèvement forfaitaire unique, prélèvements sociaux, exonérations du PEA et de l'assurance vie après quelques années). Tant que vous ne retirez rien, il n'y a rien à déclarer.

L'**Horloge fiscale**, dans **Impôts** › **Calendrier fiscal**, compte, pour chaque assurance vie, PEA ou PEE, le temps restant avant que l'impôt d'un retrait baisse ou disparaisse.

## Le LEP et l'avis d'imposition

Le LEP est réservé aux revenus modestes. Pécule vérifie votre droit à partir de votre **revenu fiscal de référence** (RFR).

1. Dans **Paramètres**, partie avis d'imposition (LEP) : **Importer un avis d'imposition** (PDF ou photo, 15 Mo au plus).
2. Gemini y relève l'année, le revenu fiscal de référence, le nombre de parts et, s'il y figure, le **solde de l'avis** : un **reste à payer** (avec sa date de prélèvement) ou un **remboursement** (avec sa date de versement). **Vérifiez ces valeurs** sur votre avis, puis **Enregistrer**. Vous pouvez aussi saisir le revenu et les parts à la main.

Le solde enregistré s'affiche sous le panneau, par année de revenus (par exemple : « Revenus 2025 · Reste à payer : 320 €, prélevé le 15 décembre 2026 »). Pécule ne recopie que ce qui est écrit sur l'avis : il ne calcule aucun échelonnement ni aucune date. Un avis qui ne mentionne pas de solde efface celui de la même année. Chaque année, en août et en septembre, une [notification](Notifications#les-rappels-fiscaux-datés) vous invite à importer le nouvel avis.

De janvier à juillet, l'avis de l'année écoulée n'est pas encore arrivé : l'estimation de vos revenus reste alors sur cette année-là, au lieu de passer trop tôt à l'année qui commence.

Si vos revenus dépassent le plafond, Pécule vous prévient et annonce la **date de fermeture probable** du LEP (après deux années de suite au-dessus du plafond). Elle apparaît aussi dans l'**Agenda**.

Il faut une clé Gemini (voir [Premiers pas](Premiers-pas)). L'avis contient des données personnelles : lisez la section Gemini de [Confidentialité et sécurité](Confidentialite-et-securite).

## Dons et déclaration

L'écran **Impôts**, onglet **Dons et déclaration** :

- notez vos dons au fil de l'année (date, association, montant). Réduction de **66 %**, ou de **75 %** pour l'aide aux personnes en difficulté (repas, soins, logement), dans la limite d'un plafond ;
- **Joindre le reçu depuis Drive** pour chaque don, et repérer les reçus manquants ;
- **Réduction estimée**, plafonnée à votre impôt ;
- **Déclaration de revenus** (**« Voir l'aide à la déclaration »**) : les cases à vérifier sur impots.gouv, une par une (salaires en 1AJ, impôt déjà prélevé en 8HV, dons en 7UD et 7UF, intérêts en 2TR ou 2CK, versements PER en 6NS, comptes à l'étranger, ventes de crypto…). Avec un compte-titres, deux lignes rappellent le relevé fiscal de la banque (**IFU**) : dividendes (2DC), intérêts (2TR) et acompte (2CK) sont en principe pré-remplis, à comparer à l'IFU ; les plus-values (3VG) ou moins-values (3VH) ne le sont jamais et se reportent à la main. Les montants pré-remplis par l'administration font foi : cette liste aide à les contrôler.
  - Dans **Rendement**, l'**option pour le barème** (case 2OP) compare l'impôt au barème complet, décote comprise, avec le prélèvement forfaitaire de 12,8 % : avec la décote, un euro de plus dans la tranche à 11 % peut coûter plus que 12,8 %, et l'option n'est alors plus conseillée.

Des rappels arrivent à l'ouverture de la déclaration (mi-avril), début mai et la semaine de la date limite ; « C'est déclaré », dans l'**À faire** de l'Accueil, les arrête pour l'année (voir [Notifications](Notifications#les-rappels-fiscaux-datés)).

### Avant le 31 décembre

Du 15 novembre au 31 décembre, une tâche de l'Accueil rappelle que les versements sur un PER et les dons faits avant le 31 décembre réduisent l'impôt de l'année, avec vos chiffres : par exemple « Verser 1 000 € sur votre PER réduirait votre impôt d'environ 300 € », la réduction que vos dons de l'année vous donnent déjà, et ce qu'un don de 100 € de plus rapporterait. Le calcul reprend votre plafond PER, le barème complet (décote comprise) et les règles des dons de l'écran **Dons et déclaration** ; sans revenu connu, la tâche reste générale, sans chiffre. **« Plus tard »** la masque jusqu'au 15 décembre, où revient un dernier rappel. Sans avis d'imposition saisi, le plafond de déduction du PER est aussi estimé pour les versements de l'année suivante : 10 % de vos revenus d'activité, entre un minimum et un maximum liés au plafond de la Sécurité sociale.

## Le relevé annuel d'un placement, lu dans la clôture

Dans la **Clôture de l'année** (voir [Comptes et Actualiser](Comptes-et-Actualiser#clôture-de-lannée)), chaque assurance vie, PEA ou autre placement à relevé annuel a un bouton **« Lire le relevé »** (avec une clé Gemini). Choisissez le PDF ou la photo du relevé (15 Mo au plus) : Gemini en relève la **valeur au 31 décembre**, les **versements de l'année**, le **taux servi** et les **intérêts**, et Pécule **préremplit** les champs du compte. Rien n'est enregistré tant que vous n'avez pas relu et touché **« Enregistrer »**.

Pécule contrôle ce qui est lu et vous avertit au lieu de corriger : relevé qui semble d'une autre année, valeur non positive, versements ou intérêts plus grands que la valeur, taux hors de 0 à 10 % (un taux invraisemblable n'est jamais prérempli). Quand il n'y a rien d'exploitable, il le dit et vous saisissez à la main. Comme pour l'avis, le document part directement de votre appareil vers Google (voir [Confidentialité et sécurité](Confidentialite-et-securite)).

## La veille fiscale

Les taux, plafonds et barèmes changent. Chaque semaine, la **veille fiscale** :

1. **chaque lundi**, le serveur de Pécule lit les pages officielles de service-public.gouv.fr (et de l'INSEE pour l'inflation) et en fait relever les taux, plafonds, prélèvements sociaux, décote et barème par **l'IA de Cloudflare** (Workers AI). Aucune clé n'est nécessaire, et seul le texte de ces pages publiques est envoyé : aucune donnée vous concernant. Une valeur qui ne figure pas dans la page est écartée ;
2. à l'ouverture, Pécule **compare** ce relevé aux paramètres de l'app (si le relevé manque ou a plus de 8 jours, elle le redemande au serveur) ;
3. elle vous **propose** chaque différence, avec sa source.

Vous décidez : **Appliquer** ou **Ignorer**. Rien ne change sans votre accord. Vérifiez la source avant d'accepter.

**Gemini en secours.** Si le serveur n'a pas de relevé récent et que vous avez une clé Gemini, Pécule fait la même vérification avec Gemini. **« Vérifier maintenant »** passe par Gemini si vous avez une clé, sinon par le serveur.

**Où la trouver.** La carte **Veille fiscale** est dans les **Paramètres** (thème fiscalité) : date de la dernière vérification, source utilisée (**IA Cloudflare** ou **Gemini**), bouton **« Vérifier maintenant »**. Quand il y a une proposition, elle apparaît aussi sur l'Accueil.

**Détail du relevé.** Sous la carte, **« Détail du relevé »** liste chaque valeur lue par le serveur, avec **la phrase exacte de la page officielle** et une mention **« = app »** (identique à l'app) ou **« ≠ app »** (différente). Les pages illisibles cette semaine y sont signalées. Tant qu'aucune règle n'a changé, tout doit être « = app » ; un « ≠ app » se vérifie sur la source avant d'appliquer.
