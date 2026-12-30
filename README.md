# Nu Dem (AirVoyage) — Back-end API

API REST Node.js / Express de l'application de recherche et de réservation de billets d'avion **Nu Dem**, développée lors de mon stage chez **Volkeno (Dakar)**.

> **Interface Front-end associée** : [Nu-dem-front](https://github.com/mbackeabdoul/Nu-dem-front)

## Fonctionnalités

- **Recherche de vols en temps réel** : intégration de l'API **Amadeus** (`amadeus`).
- **Gestion des réservations & utilisateurs** : modèles MongoDB (`Booking`, `Flight`, `modelUtilisateur`), hachage `bcrypt` et authentification **JWT**.
- **Paiement en ligne** : intégration de la passerelle **PayDunya**.
- **Génération de billets & notifications e-mail** : création de billets PDF avec QR code (`pdfkit`, `qrcode`) et envoi par e-mail (`@sendgrid/mail`, `nodemailer`).

## Structure

```text
Nu-dem-Back/
├── index.js        # Point d'entrée Express
├── routes/         # Définition des routes API (api.js)
├── controllers/    # Logique des contrôleurs
├── services/       # Intégrations externes (Amadeus, paiement, e-mail)
└── models/         # Schémas Mongoose (Booking, Flight, modelUtilisateur)
```

## Stack technique

- **Back-end** : Node.js, Express, MongoDB / Mongoose
- **Sécurité** : JWT (`jsonwebtoken`), `bcrypt`, CORS, `dotenv`
- **Services tiers** : Amadeus API, PayDunya, SendGrid / Nodemailer, PDFKit, QRCode

## Installation locale

```bash
git clone https://github.com/mbackeabdoul/Nu-dem-Back.git
cd Nu-dem-Back
npm install
# Configurer le fichier .env (MONGODB_URI, JWT_SECRET, clés Amadeus, PayDunya, SendGrid)
npm run dev
```

## Auteur

**Abdoul Khoudoss Mbacké** — [Portfolio](https://abdoulkhoudoss.netlify.app) · [LinkedIn](https://www.linkedin.com/in/abdou-khoudoss-mbacke-bb7746185/)
