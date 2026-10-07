Où sont vos données, comment elles sont protégées contre les pertes, et que faire quand deux appareils ne sont pas d'accord.

## Drive, la source de vérité

Toutes vos données vivent dans **un seul fichier**, `suivi_epargne.json`, sur votre Google Drive. Chaque modification y est enregistrée automatiquement, quelques instants après. L'indicateur en haut de l'écran dit où vous en êtes : **« Sur Drive à 14:32 »**, **Sauvegarde…**, **Hors ligne**, **Conflit** ou **Erreur**.

Avant chaque écriture, Pécule vérifie que le fichier n'a pas changé entre-temps. Après l'écriture, il relit l'historique du fichier pour s'assurer qu'aucun autre appareil n'a écrit au même moment. Il n'écrase jamais rien en silence.

## Les copies mensuelles sur Drive

Au premier enregistrement de chaque mois, Pécule crée une copie complète de vos données sur Drive (`suivi_epargne_backup_AAAA-MM.json`). Les **12 dernières** sont gardées.

Pour revenir en arrière : **Paramètres** → **Copies mensuelles sur Drive** → choisissez un mois. Toutes vos données actuelles sont remplacées par cette copie (confirmation demandée). Exportez avant si vous avez un doute.

En dernier recours, Google Drive garde aussi l'historique des versions du fichier pendant 30 jours.

## La copie locale chiffrée

Chaque appareil garde une copie de vos données, **chiffrée**, pour que l'app s'ouvre vite et fonctionne hors ligne. La clé de chiffrement est propre à l'appareil et ne peut pas en sortir. La déconnexion efface cette copie.

**Hors ligne**, vous pouvez continuer à utiliser Pécule : un bandeau l'indique, et vos modifications partent sur Drive au retour du réseau.

Si des modifications n'ont jamais atteint Drive (app fermée hors ligne, session expirée…), Pécule vous propose à la prochaine ouverture : **« Restaurer cette sauvegarde »** ou **Ignorer**.

## Export et import

**Paramètres** → **Sauvegarde des données** :

- **Exporter (JSON)** télécharge une copie complète de vos données (sans votre clé Gemini). L'Accueil vous le rappelle tous les trois mois.
- **Importer un fichier** remplace les données actuelles par celles du fichier, puis les enregistre sur Drive.

L'Accueil propose aussi un **Export CSV** de vos comptes, lisible dans un tableur.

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
