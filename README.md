# Pointage de famille

Feuille de pointage pour les jeux de société en famille : Skyjo, dominos ou n'importe quel jeu à manches.

**Utiliser l'appli : https://pts.cbesse.net/**

## Fonctionnalités

- Deux écrans : la **préparation** (jeu, règles, joueurs) et la **partie** (classement et saisie au même endroit)
- Préréglages **Skyjo**, **Dominos** (en équipes de deux : une ligne par équipe, seule l'équipe qui a fini ses dominos marque les points restés dans la main de l'équipe adverse, première à 100), **Uno** (le plus de points, 500 ; seul le gagnant de la manche marque, les cases vides comptent 0 sans avertissement), **Flip 7** (le plus de points, 200) et **Autre jeu**
- Règles configurables : le plus petit ou le plus grand score gagne ; fin à un score limite, après N manches, ou libre. Pendant la partie, les règles tiennent en une ligne qu'on touche pour les modifier
- Joueurs listés dans l'ordre de la table : chaque ligne montre le rang, le total, la dernière manche et le champ de saisie
- Skyjo : bouton « a fermé » sur la ligne du joueur ; points doublés automatiquement s'il n'a pas strictement le plus petit score
- Bouton ± pour les scores négatifs (pratique sur mobile)
- Score oublié signalé avant d'enregistrer la manche (un second appui compte 0)
- Annonce du gagnant, puis **Revanche** (mêmes joueurs, mêmes règles) ou retour à la préparation
- Historique des manches modifiable (toucher une manche pour la corriger)
- Confirmation en deux touches pour annuler une manche, retirer un joueur ou effacer une partie en cours
- Liste des parties terminées (30 dernières)
- En français, anglais et espagnol : sélecteur dans l'en-tête ; au premier lancement, la langue du navigateur est choisie si elle est offerte, sinon le français
- Sauvegarde automatique dans le navigateur (`localStorage`, clé `pointage-famille-v1`)

## Utilisation

Aucune dépendance ni étape de compilation : ouvrez `index.html` dans un navigateur.

### Publication

GitHub Pages publie la branche `main` (dossier racine). Le fichier `CNAME` fixe le domaine `pts.cbesse.net`, qui pointe vers `k-miy.github.io` dans le DNS (Cloudflare).

## Structure

Tout est dans `index.html` : le CSS dans des balises `<style>` par section, la logique dans le `<script>` en fin de page.
Les textes de l'interface sont dans le dictionnaire `T` (une entrée par langue) ; les éléments fixes de la page les reçoivent par les attributs `data-t` (texte), `data-tp` (placeholder) et `data-ta` (aria-label).
L'état de la partie tient dans un seul objet `S` (`lang`, `view`, `mode`, `rule`, `end`, `limit`, `players`, `rounds`, `past`).

## Limites connues

- Les données restent sur l'appareil et le navigateur utilisés (pas de synchronisation entre appareils).
- Les polices viennent de Google Fonts ; hors ligne, l'appli utilise les polices du système.

## Licence

MIT
