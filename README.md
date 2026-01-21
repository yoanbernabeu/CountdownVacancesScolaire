# Countdown Vacances Scolaires

Compte à rebours interactif vers les prochaines vacances scolaires en France, avec détection automatique de la zone académique.

## Contexte

Ce projet a été réalisé dans le cadre du challenge [#2026-WEEK-03](https://devchallenges.yoandev.co/challenge/2026-week-03/) de DevChallenges.

## Fonctionnalités

- **Détection GPS** : Identification automatique de la zone académique via géolocalisation
- **API Calendrier Scolaire** : Intégration avec l'API officielle de data.education.gouv.fr
- **Compte à rebours dynamique** : Affichage en temps réel (jours, heures, minutes, secondes)
- **Toutes les zones** : Métropole (A, B, C, Corse) + Outre-mer (Guadeloupe, Martinique, Guyane, Réunion, Mayotte, Nouvelle-Calédonie, Polynésie, Wallis-et-Futuna, Saint-Pierre-et-Miquelon)
- **Design mobile-first** : Interface responsive et colorée
- **Effet holographique** : Carte interactive style "Pokémon shiny" réagissant à la souris et au gyroscope

## Stack technique

**Volontairement minimaliste** : HTML + CSS + JavaScript vanilla en un seul fichier.

Aucune dépendance, aucun framework, aucun build nécessaire. Ouvrez simplement `index.html` dans un navigateur.

## Utilisation

```bash
# Cloner le repo
git clone https://github.com/yoanbernabeu/CountdownVacancesScolaire.git

# Ouvrir directement dans le navigateur
open index.html

# Ou lancer un serveur local (optionnel)
python3 -m http.server 8080
```

## APIs utilisées

- **Calendrier scolaire** : [data.education.gouv.fr](https://data.education.gouv.fr/explore/dataset/fr-en-calendrier-scolaire/)
- **Géocodage inverse** : [Nominatim OpenStreetMap](https://nominatim.openstreetmap.org/)

## Licence

MIT License - Yoan Bernabeu 2026
