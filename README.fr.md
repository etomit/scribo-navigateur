# Scribo dans le navigateur

**Transcrivez vos réunions et entretiens dans le navigateur, sans rien installer.**
Ouvrez **https://etomit.github.io/scribo-navigateur/**, enregistrez, récupérez le texte. Whisper tourne sur votre
propre carte graphique (WebGPU) : le son ne quitte jamais votre PC.

[English](README.md) · **Français** · Fait partie de [Scribo](https://github.com/etomit/Scribo), l'application de comptes rendus de réunion par IA locale pour Windows.

## Utilisation

1. Source « Son du PC » → **Démarrer**. Chrome demande quoi partager : choisissez « Écran entier » et cochez
   « Partager l'audio du système » (Teams, Zoom ou Meet dans le navigateur…).
2. **Arrêter et transcrire** : Whisper (large-v3-turbo) transcrit sur votre carte graphique.
3. **Copier pour Google Docs** (ou collez où vous voulez).

## Bon à savoir

- **100 % local** : le son est transcrit sur votre machine ; seul le modèle est téléchargé la première fois
  (environ 1 Go, gardé ensuite par le navigateur). Aucun compte, aucun serveur.
- Il faut **Chrome ou Edge** récent avec l'accélération graphique activée, et une carte graphique correcte.
- Vocabulaire professionnel intégré (CODIR, KPI, RGPD, roadmap…) pour bien écrire les sigles.
- Prévenez toujours les participants qu'ils sont enregistrés.

Besoin des noms des intervenants, d'un compte rendu rédigé par une IA locale, de votre lexique et de vos modèles ?
Utilisez l'application : **[Scribo pour Windows](https://github.com/etomit/Scribo)**.

## Licence

[MIT](LICENSE) © etomit
