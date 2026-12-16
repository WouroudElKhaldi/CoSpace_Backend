# CoSpace: the API

The back end of CoSpace, a website to find, rate and book coworking spaces. It was my final project at the Codi bootcamp (2024), presented at the Codi Talent Expo. The website is in [co-space-front](https://github.com/WouroudElKhaldi/co-space-front).

**Built with:** Node.js, Express, MongoDB (Mongoose), JWT sign-in, Multer for photos, Nodemailer for email.

## What it covers
- Spaces with photos, amenities, services, rules, cities and categories
- Reservations, offers, events and ratings
- Accounts, notifications and a contact form

## Run it
Create a `.env` with `PORT`, `MONGO_URI`, `JWT_SECRET`, `FRONT_END_PATH`, `DEPLOY_PATH`, and `email` / `app_password` for sending email. Then:

```bash
npm install
node server.js
```
