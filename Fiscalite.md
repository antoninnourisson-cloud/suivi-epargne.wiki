Pécule estime l'impôt qui vous concerne au quotidien : sur votre salaire, sur vos placements, et pour vos dons. Ce sont des **estimations** : les sources officielles font foi.

## L'impôt sur le revenu

Dans **Pilotage** → **Réglages de la paie** → **Paie habituelle**, Pécule calcule l'impôt prélevé à la source d'après le barème progressif, la décote et l'abattement de 10 %. Vous pouvez aussi **forcer le taux** affiché par impots.gouv. C'est cet impôt qui permet d'estimer votre « super net » (voir [Paie et Pilotage](Paie-et-Pilotage)).

Le barème et les autres paramètres sont dans **Paramètres**, thème fiscalité : charges sociales, plafonds des livrets, barème de l'impôt sur le revenu (les barèmes précédents sont conservés). En janvier, l'Accueil vous signale le nouveau barème.

## Vos placements

L'onglet **Rendement** (**Analyses** › **Rendement**) montre :

- les **intérêts réellement acquis** depuis le 1er janvier (règle des quinzaines pour les livrets), les intérêts **attendus au 31 décembre**, et la part produite par le capital de vos parents (qui vous revient) ;
- le **manque à gagner** de l'argent qui dort sur un compte courant ;
- la **performance de vos placements** (PEA, assurance vie, compte-titres, crypto…) : gain et rendement annuel qui tient compte des dates de vos versements, avec, juste en dessous, ce qu'aurait rapporté le **Livret A sur la même période**, pour savoir si le risque a payé. Le rendement **après inflation** est aussi affiché ;
- les **plus-values latentes** (valeur moins versements cumulés) et le **net si retiré maintenant** : ce qui vous resterait après impôt (prélèvement forfaitaire unique, prélèvements sociaux, exonérations du PEA et de l'assurance vie après quelques années). Tant que vous ne retirez rien, il n'y a rien à déclarer.

L'**Horloge fiscale**, dans **Impôts** › **Calendrier fiscal**, compte, pour chaque assurance vie, PEA ou PEE, le temps restant avant que l'impôt d'un retrait baisse ou disparaisse.

## Le LEP et l'avis d'imposition

Le LEP est réservé aux revenus modestes. Pécule vérifie votre droit à partir de votre **revenu fiscal de référence** (RFR).

1. Dans **Paramètres**, partie avis d'imposition (LEP) : **Importer un avis d'imposition** (PDF ou photo, 15 Mo au plus).
2. Gemini y relève l'année, le revenu fiscal de référence et le nombre de parts. **Vérifiez ces valeurs** sur votre avis, puis **Enregistrer**. Vous pouvez aussi les saisir à la main.

Si vos revenus dépassent le plafond, Pécule vous prévient et annonce la **date de fermeture probable** du LEP (après deux années de suite au-dessus du plafond). Elle apparaît aussi dans l'**Agenda**.

Il faut une clé Gemini (voir [Premiers pas](Premiers-pas)). L'avis contient des données personnelles : lisez la section Gemini de [Confidentialité et sécurité](Confidentialite-et-securite).

## Dons et déclaration

L'écran **Impôts**, onglet **Dons et déclaration** :

- notez vos dons au fil de l'année (date, association, montant). Réduction de **66 %**, ou de **75 %** pour l'aide aux personnes en difficulté (repas, soins, logement), dans la limite d'un plafond ;
- **Joindre le reçu depuis Drive** pour chaque don, et repérer les reçus manquants ;
- **Réduction estimée**, plafonnée à votre impôt ;
- **Déclaration de revenus** (**« Voir l'aide à la déclaration »**) : les cases à vérifier sur impots.gouv, une par une (salaires en 1AJ, impôt déjà prélevé en 8HV, dons en 7UD et 7UF, intérêts en 2TR ou 2CK, versements PER en 6NS, comptes à l'étranger, ventes de crypto…). Les montants pré-remplis par l'administration font foi : cette liste aide à les contrôler.

Un rappel arrive début avril.

## La veille fiscale

Les taux, plafonds et barèmes changent. Chaque semaine, la **veille fiscale** :

1. **chaque lundi**, le serveur de Pécule lit les pages officielles de service-public.gouv.fr et en fait relever les taux, plafonds, prélèvements sociaux, décote et barème par **l'IA de Cloudflare** (Workers AI). Aucune clé n'est nécessaire, et seul le texte de ces pages publiques est envoyé : aucune donnée vous concernant. Une valeur qui ne figure pas dans la page est écartée ;
2. à l'ouverture, Pécule **compare** ce relevé aux paramètres de l'app (si le relevé manque ou a plus de 8 jours, elle le redemande au serveur) ;
3. elle vous **propose** chaque différence, avec sa source.

Vous décidez : **Appliquer** ou **Ignorer**. Rien ne change sans votre accord. Vérifiez la source avant d'accepter.

**Gemini en secours.** Si le serveur n'a pas de relevé récent et que vous avez une clé Gemini, Pécule fait la même vérification avec Gemini. **« Vérifier maintenant »** passe par Gemini si vous avez une clé, sinon par le serveur.

**Où la trouver.** La carte **Veille fiscale** est dans les **Paramètres** (thème fiscalité) : date de la dernière vérification, source utilisée (**IA Cloudflare** ou **Gemini**), bouton **« Vérifier maintenant »**. Quand il y a une proposition, elle apparaît aussi sur l'Accueil.

**Détail du relevé.** Sous la carte, **« Détail du relevé »** liste chaque valeur lue par le serveur, avec **la phrase exacte de la page officielle** et une mention **« = app »** (identique à l'app) ou **« ≠ app »** (différente). Les pages illisibles cette semaine y sont signalées. Tant qu'aucune règle n'a changé, tout doit être « = app » ; un « ≠ app » se vérifie sur la source avant d'appliquer.
