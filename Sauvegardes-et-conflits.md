Où sont vos données, comment elles sont protégées contre les pertes, et que faire quand deux appareils ne sont pas d'accord.

## Drive, la source de vérité

Toutes vos données vivent dans **un seul fichier**, `suivi_epargne.json`, sur votre Google Drive. Chaque modification y est enregistrée automatiquement, quelques instants après. L'indicateur en haut de l'écran dit où vous en êtes : **« Sur Drive à 14:32 »**, **Sauvegarde…**, **Hors ligne**, **Conflit** ou **Erreur**.

Avant chaque écriture, Pécule vérifie que le fichier n'a pas changé entre-temps. Après l'écriture, il relit l'historique du fichier pour s'assurer qu'aucun autre appareil n'a écrit au même moment. Il n'écrase jamais rien en silence.

## Les copies mensuelles sur Drive

Au premier enregistrement de chaque mois, Pécule crée une copie complète de vos données sur Drive (`suivi_epargne_backup_AAAA-MM.json`). Les **12 dernières** sont gardées.

Pour revenir en arrière : dans **Paramètres**, thème sauvegarde, **Copies mensuelles sur Drive**, puis choisissez un mois. Toutes vos données actuelles sont remplacées par cette copie (confirmation demandée). Exportez avant si vous avez un doute.

En dernier recours, Google Drive garde aussi l'historique des versions du fichier pendant 30 jours.

## La copie locale chiffrée

Chaque appareil garde une copie de vos données, **chiffrée**, pour que l'app s'ouvre vite et fonctionne hors ligne. La clé de chiffrement est propre à l'appareil et ne peut pas en sortir. La déconnexion efface cette copie.

**Hors ligne**, vous pouvez continuer à utiliser Pécule : un bandeau l'indique, et vos modifications partent sur Drive au retour du réseau.

Si des modifications n'ont jamais atteint Drive (app fermée hors ligne, session expirée…), Pécule vous propose à la prochaine ouverture : **« Restaurer cette sauvegarde »** ou **Ignorer**.

## Export et import

Dans **Paramètres**, thème sauvegarde :

- **Exporter (JSON)** télécharge une copie complète de vos données (sans votre clé Gemini). L'Accueil vous le rappelle tous les trois mois.
- **Importer un fichier** remplace les données actuelles par celles du fichier, puis les enregistre sur Drive.

L'Accueil propose aussi un **Export CSV** de vos comptes, lisible dans un tableur.

## La sauvegarde de secours chiffrée

Une seconde copie, **hors de Google**, pour le jour où le fichier Drive serait abîmé ou supprimé. Elle est facultative et demande le serveur de Pécule (connexion durable).

**Comment ça marche.** Vos données sont **chiffrées sur votre appareil** avant de partir sur le serveur, avec une clé tirée d'un **code de secours** (28 caractères, du type `XXXX-XXXX-XXXX-XXXX-XXXX-XXXX-XXXX`). Ce code n'est envoyé nulle part et n'est enregistré nulle part : ni le serveur, ni son hébergeur, ni personne d'autre ne peut lire ces copies. Votre clé Gemini n'en fait pas partie.

### Activer

1. Dans **Paramètres**, thème sauvegarde, carte **Sauvegarde de secours chiffrée** : **Activer**.
2. Votre **code de secours** s'affiche, **une seule fois**. Copiez-le et rangez-le **hors de cet appareil** (gestionnaire de mots de passe, papier dans un endroit sûr).
3. Touchez **« Je l'ai mis en lieu sûr »** : une première copie part aussitôt.

Ensuite, une copie part **au plus une fois par semaine**, quand l'app est ouverte et que vos données ont changé. **Envoyer maintenant** force un envoi. Le serveur garde les **8 dernières copies** (une par jour au plus), chacune effacée d'elle-même au bout d'un an. La carte indique la date de la dernière copie.

### Sur un autre appareil

Sur votre deuxième appareil, même carte : **« J'ai déjà un code de secours »**, puis saisissez le même code. Les deux appareils envoient alors des copies lisibles avec ce code.

### Restaurer

1. Sur n'importe quel appareil connecté : **Restaurer**.
2. Choisissez la **copie à restaurer** (par date), saisissez le **code de secours**, puis **Déchiffrer et restaurer**.
3. Le déchiffrement a lieu sur l'appareil. La copie passe les mêmes contrôles qu'un import de fichier, **remplace toutes vos données actuelles**, puis est enregistrée sur Drive. Exportez avant si vous avez un doute.

Majuscules, minuscules, tirets et espaces n'ont pas d'importance, et les confusions courantes (O et 0, I, L et 1) sont corrigées. Une faute de frappe est repérée avant tout essai.

### Code perdu

Sans le code, les copies sont **définitivement illisibles** : personne ne peut le retrouver, pas même l'auteur de Pécule. Vos données restent sur Drive. Pour repartir : **Désactiver** (les anciennes copies sont effacées), puis **Activer** pour obtenir un nouveau code.

### Désactiver

**Désactiver** efface tout de suite toutes les copies gardées par le serveur, comme **Supprimer mes données serveur**. Retirer l'accès de Pécule depuis votre compte Google, en revanche, les garde (pour pouvoir encore restaurer après vous être reconnecté) ; elles s'effacent alors d'elles-mêmes au bout d'un an.

## Les conflits entre appareils

Si vous modifiez vos données sur deux appareils en même temps (téléphone et ordinateur, par exemple), Pécule s'en aperçoit et affiche : *« Vos données ont été modifiées sur un autre appareil. Choisissez la version à garder. »*

- **Garder mes modifications** : la version de cet appareil remplace celle de l'autre.
- **Recharger l'autre version** : vous abandonnez les modifications de cet appareil et reprenez celle de l'autre.

**Que choisir ?** Gardez la version où vous avez fait les changements les plus importants. Le plus simple : notez ce que vous avez modifié sur l'appareil qui a le moins de changements, choisissez **Recharger l'autre version**, puis refaites ces quelques modifications. En cas de doute, faites d'abord un **Exporter (JSON)**.

Pour éviter les conflits, laissez une modification « partir » (indicateur **Sur Drive**) avant de passer à l'autre appareil.

## Reconnexion

- **Session expirée** : un bandeau propose **Se reconnecter**. Vos modifications faites entre-temps vous sont proposées après la reconnexion, au lieu d'être perdues.
- **La dernière sauvegarde a échoué** : touchez **Réessayer**.
- **Version plus récente** : si un autre appareil utilise une version plus récente de Pécule, l'app vous demande de **Mettre à jour** et n'enregistre rien d'ici là, pour ne rien abîmer.
