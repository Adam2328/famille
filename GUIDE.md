# Appli Famille : guide

Lien de l'appli : **https://adam2328.github.io/famille/**

## 1. Utilisation au quotidien
- Ouvre le lien, touche ton prénom, crée ton mot de passe (la première fois). Ensuite l'appli te le redemande à chaque ouverture.
- Mot de passe oublié : Réglages → Famille → ton prénom → « Réinitialiser son mot de passe » (à faire par quelqu'un d'autre de la famille).
- Vues : Jour, Semaine, Mois, Année. Le bouton **+** ajoute une présence, une voiture ou un événement.
- Vue Jour : qui est là, repas (déjeuner et dîner), voiture, tâches du jour.
- Événements : tout le monde peut « participer » (+1). Le créateur participe d'office, sauf pour les tâches.
- Répétitions (ex. voiture chaque dimanche) : « Répéter chaque semaine » à la création.
- Conflit voiture : un bandeau rouge prévient quand deux personnes prennent la voiture en même temps (« à voir avec maman / papa » pour les enfants).
- Téléphone : Partager → « Sur l'écran d'accueil » (iPhone) ou « Installer l'appli » (Android).
- **Mise à jour** : sur l'appli installée, touche le bouton ⟳ en haut pour récupérer la dernière version.
- Hors connexion : l'appli s'ouvre et les changements partent au retour du réseau.

## 2. Apparence
Réglages → Apparence :
- **Clair / Sombre / Auto** (suit le téléphone).
- **Thèmes** (14) : Classique, Foot, Padel & Tennis, Pokémon, One Piece, Naruto, Attaque des Titans, Sakura, K-drama, Webtoon, Hanok, Manga, Rétro gaming, Océan. Chacun choisit le sien, il est retenu sur ton prénom.
- **Mes couleurs** : couleur principale, accent et fond, au choix (bouton Réinitialiser pour revenir au thème).
- **Mon fond d'écran** : importe l'image que tu veux, visible chez toi uniquement.
- **Galerie de la famille** : images partagées. Ajoutes-en une, tout le monde peut la choisir en fond (24 max).
- Les photos des thèmes sont libres de droit (Wikimedia Commons), crédits affichés dans Réglages.

## 3. Importer ton agenda
Réglages → Importer un agenda.
- **Par lien (recommandé)** : colle le lien de ton agenda, il se met à jour tout seul.
  - Google Agenda, sur ordinateur : ⚙️ Paramètres → ton agenda → « Intégrer l'agenda » → copie l'**adresse secrète au format iCal**.
  - Apple et Outlook ont un lien .ics équivalent. Seules les adresses Google, Outlook, Office 365 et iCloud sont acceptées.
  - Les récurrents sont développés (13 mois), sans doublons. Un événement supprimé dans Google reste dans l'appli.
  - Ne partage pas ce lien secret en dehors de la famille.
- **Par fichier** : exporte en .ics puis choisis le fichier.

## 4. Message d'invitation (à envoyer à la famille)
> Salut ! On a un agenda familial : qui est là, repas, voiture, corvées.
> 1. Ouvrez ce lien : **https://adam2328.github.io/famille/**
> 2. Touchez votre prénom, puis créez votre mot de passe.
> 3. Sur téléphone : « Partager → Sur l'écran d'accueil » (iPhone) ou « Installer l'appli » (Android).
> Dans Réglages, choisissez votre thème (foot, Pokémon, One Piece…) et votre fond d'écran. Ça marche aussi sans réseau.

## 5. Mise en place technique (déjà faite, pour mémoire)
1. **Base de données** : projet Firebase « famille-3af5e », Firestore (europe, mode production). Règles :
```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /families/{fam}/{document=**} { allow read, write: if true; }
  }
}
```
2. **Clé web Firebase** (`config.js`) : publique par conception. Elle est restreinte au site `https://adam2328.github.io/*` dans Google Cloud Console (Identifiants).
3. **Hébergement** : GitHub Pages (dépôt public `Adam2328/famille`, branche `main`). Chaque envoi sur `main` met le site à jour en 1 à 2 minutes.
4. **Relais agenda** : Cloudflare Worker `tiny-lake-be27` (compte gratuit), qui va chercher les liens iCal. Adresse dans `index.html` (`RELAY`).
5. Après une modification du code, change le numéro de version dans `sw.js` (`famille-vN`) pour forcer la mise à jour du cache.

## Limites connues
- **Pas de code famille** : il n'y a qu'une famille, identifiée par un nom fixe dans le code. Les règles Firestore sont ouvertes sur ce chemin : quelqu'un qui connaît l'adresse du site et lit le code public pourrait accéder aux données. Les mots de passe par prénom sont vérifiés uniquement dans l'appli. Suffisant pour un agenda familial : n'y mets rien de sensible.
- Pas de notifications push (il faudrait un abonnement Firebase payant) : les conflits voiture s'affichent en bandeau dans l'appli.
- L'abonnement à un agenda ajoute et met à jour, mais ne supprime pas les événements retirés côté Google.
- Les anciennes familles de test restent dans Firestore (console Firebase → Firestore → `families`) ; elles peuvent être supprimées.
