# 🩸 BloodConnect

Application mobile qui met en relation les donneurs de sang et les établissements qui en ont besoin. Projet d'équipe.

## Fonctionnalités

- Comptes utilisateurs avec Firebase
- Publication d'annonces : besoin de sang ou offre de don
- Prise en compte de la compatibilité entre groupes sanguins
- Notifications
- Assistant conversationnel basé sur l'API Gemini

## Technologies

| Partie | Technologies |
|---|---|
| Mobile (`mobile/`) | React Native, Expo, TypeScript |
| Backend (`backend/`) | Node.js, Express, TypeScript |
| Services | Firebase, API Gemini |

## Installation

Copier `.env.example` vers `.env` dans `backend/` et `mobile/`, puis renseigner vos propres clés.

```bash
# Backend
cd backend
npm install
npm run dev

# Mobile (dans un autre terminal)
cd mobile
npm install
npm start
```
