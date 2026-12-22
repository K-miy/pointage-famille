# Pointage de famille

Feuille de pointage pour les jeux de société en famille : Skyjo, dominos ou n'importe quel jeu à manches.

## Fonctionnalités

- Préréglages **Skyjo**, **Dominos** et **Autre jeu**
- Règles configurables : le plus petit ou le plus grand score gagne ; fin à un score limite, après N manches, ou libre
- Skyjo : points doublés automatiquement pour celui qui ferme sans avoir strictement le plus petit score
- Bouton ± pour les scores négatifs (pratique sur mobile)
- Classement en direct, barres de progression, annonce du gagnant
- Historique des manches modifiable (toucher une manche pour la corriger), annulation de la dernière manche
- Joueurs : ajout, renommage, couleur, retrait en cours de partie
- Liste des parties terminées (30 dernières)
- Sauvegarde automatique dans le navigateur (`localStorage`, clé `pointage-famille-v1`)

## Utilisation

Aucune dépendance ni étape de compilation : ouvrez `index.html` dans un navigateur.

### Publier avec GitHub Pages

1. Créez un dépôt et poussez-y ces fichiers.
2. Dans **Settings → Pages**, choisissez la branche `main` et le dossier `/ (root)`.
3. L'appli sera disponible à `https://<utilisateur>.github.io/<depot>/`.

## Structure

Tout est dans `index.html` : le CSS dans des balises `<style>` par section, la logique dans le `<script>` en fin de page.
L'état de la partie tient dans un seul objet `S` (`mode`, `rule`, `end`, `limit`, `players`, `rounds`, `past`).

## Limites connues

- Les données restent sur l'appareil et le navigateur utilisés (pas de synchronisation entre appareils).
- Les polices viennent de Google Fonts ; hors ligne, l'appli utilise les polices du système.

## Licence

MIT
