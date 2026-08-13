# HH Goa '26 Premium Builder ID Web App

This version follows the supplied professional ID-card reference style: a polished dark-purple generator UI, premium lanyard/card preview, photo upload, details form, real PNG export, X sharing, and a real QR verification flow.

## Run
Open `index.html` in Chrome, or use VS Code Live Server.

## Deploy
Upload BOTH `index.html` and `verify.html` to a GitHub repo and deploy the repo with Vercel as a static site.

## Important
The QR points to `verify.html` on the deployed domain. When testing locally from `file://`, a fallback deployment URL is used; after deployment the current site URL is used automatically.

## Real-world problem
Participants can create a professional event identity in seconds, download it as an image, share it on X, and let anyone verify the identity by scanning the QR.
