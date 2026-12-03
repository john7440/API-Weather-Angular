# Météo Web Angular

Application Angular de consultation des prévisions [OpenWeatherMap](https://openweathermap.org/forecast5). Choisir Saint-Geours-de-Maremne, Mérignac ou Toulouse pour afficher les températures minimales et maximales par date.

## Prérequis

- Node.js compatible avec Angular 21 : 20.19+ sur la série 20, 22.12+ sur la série 22, ou 24+.
- npm (11.7.0 déclaré dans le projet) et une clé OpenWeatherMap.

## Installation et configuration

```bash
npm ci
```

Renseigner `weatherApiKey` dans [src/environments/environment.ts](src/environments/environment.ts). La clé est intégrée à l’application cliente et visible côté navigateur. Ne pas commiter de clé personnelle ni utiliser cette configuration pour un déploiement public.

## Utilisation

```bash
npm start
```

Ouvrir <http://localhost:4200>. Le CLI Angular est fourni par les dépendances du projet : il n’est pas nécessaire de l’installer globalement.

## Fonctionnement

- [app.ts](src/app/app.ts) gère la ville, le chargement et les erreurs avec des signals.
- [weather.service.ts](src/app/weather.service.ts) interroge OpenWeatherMap en unités métriques, puis regroupe les mesures par date. Le min et le max sont calculés sur les valeurs `main.temp` reçues.

## Build et tests

```bash
npm run build
npm test -- --watch=false
```

Le test du composant vérifie la création de l’application et le titre « Prévisions météo ». Le client HTTP de test ne nécessite ni clé OpenWeatherMap ni requête réseau. Le build et les deux tests ont été vérifiés avec Node.js 24 et npm 11.
