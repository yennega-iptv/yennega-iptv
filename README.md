# YENNEGA IPTV — GitHub Pages + Firebase (MVP avancé)

Plateforme de gestion commerciale et de revente d'abonnements autorisés. Activation auprès du fournisseur réalisée manuellement.

## Fonctionnalités livrées
- Site public responsive avec catalogue Firebase.
- Inscription/connexion email + mot de passe et réinitialisation email.
- Espace client : commandes, statut paiement/activation, informations d'accès quand activées, renouvellement.
- Console admin : commandes, confirmation paiement, rejet, saisie activation et expiration.
- Gestion création/activation des offres.
- Paiement Mobile Money manuel : Orange Money + Moov Money, numéros configurables, référence de transaction et vérification administrateur.\n- Paramètres d'instructions de paiement et WhatsApp.
- Cloud Functions sécurisant les mutations; règles Firestore refusent les écritures client directes.
- Journal d'audit minimal des opérations sensibles.

## Prérequis
Projet Firebase, Node.js 20, npm, Firebase CLI, GitHub.

## Firebase
1. Firebase Console > créer projet.
2. Authentication > Sign-in method > Email/Password : activer.
3. Firestore Database : créer en mode production.
4. Firebase Console > Project settings > Your apps > ajouter application Web et copier la config.
5. Remplacer `firebaseConfig` en haut de `assets/app.js`.
6. Installer Firebase CLI : `npm i -g firebase-tools`; `firebase login`.
7. Dans le dossier projet, exécuter `firebase use --add` puis `firebase deploy --only functions,firestore:rules`.
8. À la première publication des fonctions, accepter la configuration du plan Firebase si nécessaire (Cloud Functions peut nécessiter Blaze et facturation activée).
9. GitHub : créer dépôt `yennega-iptv`, envoyer tous les fichiers sauf credentials secrets. Settings > Pages > Deploy from branch > `main` / root.
10. L'URL GitHub Pages sera `https://TON-USERNAME.github.io/yennega-iptv/`.

## Premier administrateur (obligatoire)
Créer un compte via le site, puis attribuer le rôle depuis un environnement de confiance. Ne jamais donner ce droit depuis le frontend.
Avec Firebase Admin SDK local, authentifié par `gcloud auth application-default login` ou service account non publié :
```js
const admin=require('firebase-admin');
admin.initializeApp({projectId:'VOTRE_PROJECT_ID'});
admin.firestore().doc('users/UID_DU_COMPTE').set({uid:'UID_DU_COMPTE',email:'admin@votre-domaine.com',displayName:'Administrateur',role:'admin'},{merge:true});
```
Lancer une seule fois sur machine contrôlée. Ne jamais commit de fichier de clé service account.

## Flux
Commande `pending_payment` → admin vérifie reçu hors plateforme → `adminConfirmPayment` → activation manuelle chez fournisseur → `activateOrder` → client voit statut `active` et données d'accès. Renouvellement crée une nouvelle commande et suit le même circuit.

## Tests avant production
- Créer compte client, vérifier profil Firebase.
- Essayer une commande en client et vérifier qu'un autre client ne peut pas la lire.
- Tenter d'écrire directement un document order/plan depuis navigateur : doit être refusé.
- Compte non-admin appelle fonctions admin : doit recevoir permission-denied.
- Admin valide paiement puis activation.
- Vérifier affichage des accès seulement au propriétaire et admin.
- Tester renouvellement, offre désactivée, références de paiement, date d'expiration.
- Configurer alertes budget Firebase, sauvegardes Firestore, MFA admin et politique de confidentialité.

## Limites à traiter avant un vrai lancement
- Les identifiants d'activation sont dans la commande Firestore et visibles par le client propriétaire et admins. Pour des secrets IPTV à haute sensibilité, utiliser une collection dédiée et contrôle d'accès renforcé, et chiffrer côté serveur.
- Pas de paiement mobile automatique : Orange Money et Moov Money sont proposés en mode manuel. La confirmation administrateur ne constitue pas une preuve automatique fournie par l’opérateur.
- WhatsApp n'envoie pas encore de messages automatiques; numéro de support et instructions sont configurables. Ajouter une intégration officielle WhatsApp Business/API si besoin.
- Les rappels d'expiration ne sont pas encore planifiés; ajouter une tâche Cloud Scheduler.
- Tester avec Firebase Emulator et vérifier les règles, indexes, facture et conformité locale.
- Respecter droits de distribution, lois de protection des données et conditions fournisseurs.
