# KHARGUE

La vitrine publique est publiée avec GitHub Pages à partir de [`KHARGUE/public-site/`](./KHARGUE/public-site/), vers laquelle la page d’accueil racine redirige. Le workflow produit un artefact limité à cette vitrine.

La vitrine présente KHARGUE et ses services. Elle ne collecte pas de contributions et n'inclut ni espace d'administration ni backend. Les paiements et fonctions de compte nécessitent un hébergement serveur distinct.

Avec la source GitHub Pages réglée sur `main` / racine, les autres fichiers suivis du dépôt peuvent aussi être servis publiquement. Pour isoler la publication à la vitrine, choisir `GitHub Actions` comme source dans Settings → Pages.

## Démarrer le site avec le backend

Node.js 18 ou supérieur est requis.

```powershell
Copy-Item .env.example .env
npm start
```

Ouvrir ensuite http://localhost:3000.

## Paiement

Par défaut, `PAYMENT_PROVIDER=mock` crée une commande locale pour tester le flux sans mouvement d'argent.

Pour relier un prestataire réel, renseigner dans `.env` :

- `PAYMENT_PROVIDER` : nom du prestataire
- `PAYMENT_API_URL` : endpoint de création de paiement
- `PAYMENT_API_KEY` : clé secrète, jamais dans le navigateur
- `PAYMENT_WEBHOOK_SECRET` : secret de signature des webhooks

Le backend expose :

- `POST /api/payments/create`
- `GET /api/payments/:id`
- `POST /api/payments/webhook`
- `GET /api/health`

L'adaptateur envoie au prestataire le montant, la devise, la référence KHARGUE et l'URL de retour. Chaque prestataire peut nécessiter une adaptation de la réponse dans `createProviderPayment`, car les noms de champs et les signatures diffèrent entre Orange Money, MTN MoMo, Stripe ou un agrégateur local.
