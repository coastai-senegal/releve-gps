# Relève GPS

Petite application web mobile-first en français pour collecter des positions GPS sur le terrain.

## Fonctionnalités

- Demande la position via l’API Geolocation du navigateur.
- Affiche latitude, longitude, précision et heure du relevé.
- Enregistre plusieurs points localement dans le navigateur (`localStorage`).
- Exporte la collecte en fichier CSV (séparateur `;`, adapté aux tableurs configurés en français).
- Fonctionne sans dépendance ni serveur applicatif.

## Lancer l’application

Ouvrir `index.html` dans un navigateur. Pour utiliser la géolocalisation, servir la page en HTTPS ou depuis `localhost` et autoriser l’accès à la position.

## Données et confidentialité

Les points restent dans le stockage local du navigateur utilisé. Effacer les données du navigateur peut supprimer la collecte. L’export CSV permet d’en garder une copie.
