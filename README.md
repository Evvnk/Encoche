# Encoche

L'encoche de ton Mac devient utile : musique, rendez-vous, outils, et suivi de Claude Code.

![L'accueil d'Encoche](captures/accueil.png)

**[Télécharger Encoche](https://github.com/Evvnk/Encoche/releases/latest/download/Encoche.dmg)** · gratuit · macOS 14.2 ou plus récent · Mac Apple Silicon et Intel

## Ce que fait Encoche

- **Musique** : Musique et Spotify, avec la pochette, les commandes, la suite et les morceaux récents.
- **Agenda et rappels** : tes prochains rendez-vous, avec un bouton pour rejoindre la visio.
- **Captures d'écran** : elles arrivent dans l'encoche au lieu du Bureau. Sélectionnes-en une ou plusieurs, puis glisse-les où tu veux, copie-les ou envoie-les par AirDrop. À activer dans l'onglet Captures.
- **Étagère et presse-papiers** : pose des fichiers sur l'encoche, retrouve tes dernières copies.
- **Outils** : moniteur du Mac, volume par app, nettoyeur, désinstalleur, enregistrement de l'écran (macOS 15 ou plus récent).
- **Miroir** : un coup d'œil à ta caméra avant une visio.
- **Batterie** de tes AirPods quand ils se connectent.
- **Claude Code** : suis tes sessions, réponds aux questions et aux demandes d'autorisation sans quitter ton app.
- **Voix** : dicte un message WhatsApp ou un mail. Rien ne part sans ton clic.
- **Liquid Glass** : l'encoche ouverte est en verre (macOS 26 ou plus récent). L'effet se coupe dans la page Apparence.
- **Fenêtre de réglages** : choisis tes onglets et leur ordre, l'apparence et le comportement, depuis l'icône de la barre des menus › **Ouvrir Encoche…**.

![Captures d'écran et Liquid Glass](captures/captures-ecran.png)

![Musique](captures/musique.png)

![Moniteur](captures/moniteur.png)

### Avec Claude Code

![Demande d'autorisation](captures/permission.png)

![Question](captures/question.png)

## Installer

1. Ouvre `Encoche.dmg` et glisse Encoche dans **Applications**.
2. Ouvre Encoche. macOS affiche un avertissement, car l'app n'est pas validée par Apple.
3. Va dans **Réglages Système › Confidentialité et sécurité**, descends jusqu'au message sur Encoche et clique sur **Ouvrir quand même**. C'est à faire une seule fois.

### Relier Claude Code (facultatif)

La voix et l'onglet « Demander à Claude » utilisent [Claude Code](https://claude.com/claude-code), installé et connecté à ton compte.

Pour voir tes sessions dans l'encoche, ajoute ceci à `~/.claude/settings.json`. Si le fichier contient déjà une partie `hooks`, complète-la au lieu de la remplacer.

```json
{
  "hooks": {
    "UserPromptSubmit": [{"hooks": [{"type": "command", "command": "/Applications/Encoche.app/Contents/Resources/encoche-claude-hook UserPromptSubmit", "timeout": 10}]}],
    "PreToolUse": [{"matcher": "*", "hooks": [{"type": "command", "command": "/Applications/Encoche.app/Contents/Resources/encoche-claude-hook PreToolUse", "timeout": 10}]}],
    "PostToolUse": [{"matcher": "*", "hooks": [{"type": "command", "command": "/Applications/Encoche.app/Contents/Resources/encoche-claude-hook PostToolUse", "timeout": 10}]}],
    "PostToolUseFailure": [{"matcher": "*", "hooks": [{"type": "command", "command": "/Applications/Encoche.app/Contents/Resources/encoche-claude-hook PostToolUseFailure", "timeout": 10}]}],
    "PermissionDenied": [{"matcher": "*", "hooks": [{"type": "command", "command": "/Applications/Encoche.app/Contents/Resources/encoche-claude-hook PermissionDenied", "timeout": 10}]}],
    "PermissionRequest": [{"matcher": "*", "hooks": [{"type": "command", "command": "/Applications/Encoche.app/Contents/Resources/encoche-claude-hook PermissionRequest", "timeout": 600}]}],
    "Notification": [{"matcher": "idle_prompt|permission_prompt", "hooks": [{"type": "command", "command": "/Applications/Encoche.app/Contents/Resources/encoche-claude-hook Notification", "timeout": 10}]}],
    "Stop": [{"hooks": [{"type": "command", "command": "/Applications/Encoche.app/Contents/Resources/encoche-claude-hook Stop", "timeout": 10}]}],
    "SessionEnd": [{"hooks": [{"type": "command", "command": "/Applications/Encoche.app/Contents/Resources/encoche-claude-hook SessionEnd", "timeout": 10}]}]
  }
}
```

Si Encoche est fermée, Claude Code pose ses questions dans le terminal, comme d'habitude.

## Autorisations et vie privée

Encoche n'a ni compte, ni publicité, ni suivi. Chaque autorisation est facultative : sans elle, seule la fonction concernée est inactive.

- Ton agenda, tes rappels, l'image de la caméra et tes copies restent sur ton Mac.
- Tes captures d'écran restent sur ton Mac, dans Images › Encoche › Captures. Pour les recevoir, Encoche change le dossier des captures de macOS ; l'ancien revient quand tu désactives la fonction.
- Ta voix est transcrite sur ton Mac quand il sait le faire en français. Sinon, c'est Apple qui la transcrit. Le texte est ensuite envoyé à Claude, par ton Claude Code, pour comprendre ta demande.
- Les jauges d'utilisation de Claude demandent l'accès au jeton de Claude Code dans le Trousseau. Il n'est envoyé qu'à Anthropic, et Encoche ne le garde pas.
- Les pochettes d'album peuvent être cherchées dans le catalogue d'Apple.

## Va bien avec

[Quai](https://github.com/Evvnk/Quai), un dock pour Mac avec widgets, profils et fonds au choix.

## Licence

Encoche est gratuite, mais son code n'est pas ouvert : il est interdit de la modifier ou de la redistribuer. Voir [LICENSE](LICENSE).

Encoche n'est pas liée à Anthropic, Apple, Spotify ou WhatsApp.

Un problème ou une idée ? [Écris ici](https://github.com/Evvnk/Encoche/issues).
