# Mettre l'appli Famille en ligne (≈15 min, gratuit)

## 1. Base de données partagée (Firebase)
1. console.firebase.google.com → « Ajouter un projet » (nom : famille, sans Analytics).
2. « Créer une base de données » → **Firestore Database** → mode production, région europe-west.
3. Onglet **Règles**, remplace tout par :
```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /families/{fam}/{document=**} { allow read, write: if true; }
  }
}
```
   Publier. (Le « code famille » aléatoire sert de mot de passe : ne le partage qu'à la famille.)
4. Paramètres du projet (⚙️) → « Vos applications » → icône Web `</>` → enregistrer → copie l'objet `firebaseConfig`.
5. Colle ses valeurs (apiKey, authDomain, projectId, appId) dans `config.js`.

## 2. Hébergement (GitHub Pages)
1. Crée un dépôt GitHub public « famille », envoie-y tous les fichiers de ce dossier.
2. Settings → Pages → Branch `main` / racine → Save.
3. Ton lien : `https://TON-PSEUDO.github.io/famille/`

## 3. Utilisation
- Ouvre le lien, « Créer ma famille », choisis ton prénom.
- Réglages → « Copier le lien d'invitation » → envoie-le à la famille.
- Téléphone : Partager → « Sur l'écran d'accueil » (iPhone) / « Installer l'appli » (Android).
- Hors connexion : l'appli s'ouvre et les changements partent au retour du réseau.

## 4. Message d'invitation (à envoyer à la famille)
> Salut ! On a maintenant un agenda familial : qui est là, repas, voiture, corvées.
> 1. Ouvrez ce lien : **<COLLE ICI LE LIEN D'INVITATION>**
> 2. Touchez votre prénom (ou ajoutez-le).
> 3. Sur téléphone : « Partager → Sur l'écran d'accueil » (iPhone) ou « Installer l'appli » (Android).
> Chacun met à jour ses absences, ses repas et la voiture. Ça marche aussi sans réseau.

## Limites connues
- Import .ics : fichier uniquement (pas d'abonnement à un lien), événements récurrents non développés.
- Sécurité : le code famille aléatoire fait office de mot de passe (règles Firestore ouvertes sur `families/**`). Suffisant pour un usage familial ; ne partage pas le lien publiquement.
