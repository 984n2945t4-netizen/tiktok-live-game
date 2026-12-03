# Survival LIVE

Prototype de jeu web vertical conçu pour être affiché pendant un TikTok LIVE.

## État actuel

- Jeu jouable dans un navigateur moderne.
- Progression de 0 à 100 déclenchée par les boutons de simulation.
- Cadeaux de démonstration : Rose (+1), GG (+5), Donut (+10), Lion (+50).
- Classement des spectateurs par points.
- Journal des derniers événements.
- Démo automatique pour tester le rythme du jeu.
- Interface responsive pour écran mobile et capture verticale.

## Lancer le jeu

Ouvrir [index.html](./index.html) dans un navigateur, ou activer GitHub Pages dans les paramètres du dépôt pour obtenir une page web publique.

## Connexion TikTok LIVE : prochaine étape

La page du jeu est volontairement indépendante du transport TikTok. Un futur service de connexion devra recevoir les événements de cadeaux et les transmettre à la page avec cet événement navigateur :

```js
window.dispatchEvent(new CustomEvent("tiktok-gift", {
  detail: {
    giftName: "Rose",
    steps: 1,
    emoji: "🌹",
    viewerName: "PseudoDuSpectateur"
  }
}));
```

Le connecteur TikTok n'est pas encore installé. Les boutons actuels sont uniquement des simulations : aucun cadeau réel n'est lu ou facturé. La future intégration devra utiliser une méthode d'accès autorisée et ne jamais demander le mot de passe ou les cookies du compte TikTok.

## Stack

HTML, CSS et JavaScript natifs. Aucun framework ni dépendance à installer pour le prototype.
