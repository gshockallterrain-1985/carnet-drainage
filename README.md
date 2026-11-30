# Carnet de drainage

Appli web installable (PC et téléphone) : fiches clients, questionnaire de santé, suivi des séances et factures.

- Questionnaire de santé : modèle Coralys de la formatrice (page 1 sur 6) pour les nouveaux questionnaires. Les questionnaires remplis avec l'ancien modèle restent consultables, corrigeables et imprimables.
- Couleurs de l'identité visuelle : pétrole #0F3A3C, lagon #2A7570, eau claire #BFDCD8, brume #EEF5F4.

- Les fiches sont enregistrées uniquement dans le stockage de chaque appareil. Ce dépôt ne contient que le code de l'appli, aucune donnée.
- Copie automatique (Chrome et Edge sur ordinateur) : un fichier choisi une fois sur l'ordinateur est mis à jour à chaque modification. Si le navigateur vide ses données, « Reprendre depuis un fichier » remet les fiches en place. Le fichier contient des données de santé : le garder dans un dossier privé.
- Mot de passe (facultatif, bouton « Mot de passe ») : écran de verrouillage au lancement, puis après 10 minutes sans utilisation ou 3 minutes hors de l'appli. Il est propre à chaque appareil, absent des sauvegardes et de la synchronisation. Seule une empreinte du mot de passe est gardée. Il protège l'ouverture de l'appli mais ne chiffre pas les fiches : pour cela, chiffrer le disque de l'appareil. Mot de passe oublié : « Mot de passe oublié ? » efface les fiches et le verrou de l'appareil, puis on remet les fiches depuis une sauvegarde.
- Chèques cadeaux (bouton « Chèques cadeaux ») : chaque bon reçoit un code unique tiré au hasard (8 caractères, sans 0, O, 1, I ni L). Le registre fait foi : à chaque rendez-vous, on vérifie le code puis on le marque « utilisé », et il est refusé ensuite, même si le PDF a été copié. Le bon en PDF (format A5, logo cuivré) s'envoie par e-mail, SMS ou partage. Les réglages fixent la validité (6 mois par défaut), le nombre maximum de bons en circulation (18) et le nombre de séances cadeaux par mois (3), qui servent aux alertes de planning. À la synchronisation, une utilisation ou une annulation l'emporte toujours sur une autre modification du bon faite ailleurs.
- La synchronisation entre deux appareils se fait par QR code : connexion directe (WebRTC), chiffrée avec une clé à usage unique contenue dans le QR code. Des services publics gratuits servent seulement à relayer les messages de mise en relation, chiffrés eux aussi : le serveur PeerJS et, en secours, deux relais MQTT publics (EMQX, HiveMQ). L'appli essaie automatiquement ceux qui répondent.
- L'appli fonctionne hors connexion une fois ouverte une première fois (service worker). La synchronisation demande internet sur les deux appareils pour la mise en relation.

Fichiers : `index.html` (l'appli), `fusion.js` (fusion des carnets), `qr.js` (QR codes), `sw.js` (hors connexion), `manifest.webmanifest` et `icons/` (installation).

Mise à jour : remplacer les fichiers par la nouvelle version, et changer la valeur `VERSION` en haut de `sw.js` pour que les appareils la récupèrent. Si `fusion.js` change, augmenter aussi son numéro `?v=` dans `index.html` et dans `sw.js`. Si le format des données échangées change, augmenter `SYNC.protocole` dans `index.html` : deux appareils de versions différentes refusent alors de se synchroniser au lieu de mal fusionner.
