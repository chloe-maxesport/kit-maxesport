# Kit influenceur Maxesport

Outil web qui génère, pour chaque code influenceur, le **panel Twitch** (`CODE_PANEL.png`) et l'**overlay animé** (`CODE_OVERLAY.webm` transparent, ou GIF).
À ouvrir dans **Chrome ou Edge** sur ordinateur. La police du code (Acumin Pro Condensed Ultra Black Italic) est intégrée à l'outil : rien à installer.

---

## Mettre le site en ligne (une seule fois)

1. Sur github.com, crée un nouveau dépôt (bouton **New**), par exemple `kit-maxesport`, en **Public**.
2. Dans le dépôt : **Add file › Upload files**, puis glisse **tout le contenu** de ce dossier (`index.html`, `modeles.json`, `README.md` et le dossier `modeles`). Valide avec **Commit changes**.
3. **Settings › Pages** : dans *Branch*, choisis `main` et `/ (root)`, puis **Save**.
4. Après une minute environ, le lien s'affiche en haut de la page Pages, du type `https://ton-compte.github.io/kit-maxesport/`. C'est ce lien que tu envoies au pôle marketing.

## Mettre à jour un site déjà en ligne

Remplace simplement les fichiers dans le dépôt (**Add file › Upload files** écrase les fichiers du même nom), et supprime les dossiers des modèles retirés. Le site est à jour en une minute environ (recharge la page avec Cmd + Maj + R si besoin).

## Ajouter un temps fort

1. Prépare un dossier au nom simple, sans espace ni accent (ex. `saint-valentin`), contenant :
   - `overlay.webm` : le rendu After Effects **sans code**, en WebM transparent ;
   - `panel.png` : le panel vierge ;
   - `banniere.webp` (ou `.png` / `.jpg`) : la bannière du temps fort, affichée pour choisir le modèle (format long 2560 × 640 conseillé).
   *(Un modèle peut n'avoir que le panel ou que l'overlay : l'option manquante est simplement masquée. Sans bannière, c'est le panel qui sert de vignette.)*
2. Sur GitHub, ouvre le dossier `modeles`, puis **Add file › Upload files** et glisse ton dossier.
3. Ouvre `modeles.json`, clique sur le crayon ✏️ et ajoute un bloc (copie un bloc existant, attention aux virgules entre les blocs) :

```json
{
  "nom": "Saint-Valentin",
  "dossier": "saint-valentin",
  "parDefaut": true,
  "overlay": { "couleurCode": "#ffffff", "ombre": true },
  "panel": { "couleurCode": "#d30000" }
}
```

4. Mets `"parDefaut": true` sur le modèle qui doit s'ouvrir en premier (et retire-le des autres).
5. **Commit changes**.

## Retirer un temps fort

Dans `modeles.json`, supprime son bloc (et la virgule qui le précède), puis **Commit changes**. Tu peux aussi supprimer son dossier dans `modeles`.

## Réglages possibles par modèle

| Réglage | Rôle | Par défaut |
|---|---|---|
| `nom` | Nom affiché dans l'outil | — |
| `dossier` | Nom du dossier dans `modeles/` | — |
| `parDefaut` | Modèle ouvert en premier, marqué « en cours » | `false` |
| `overlay.couleurCode` | Couleur du code dans l'overlay | `#ffffff` |
| `overlay.ombre` | Légère ombre sous le code de l'overlay | `true` |
| `overlay.cadrageGif` | Zone recadrée pour l'export GIF (`x`, `y`, `largeur`, `hauteur`) | zone de la pilule |
| `panel.couleurCode` | Couleur du code dans le panel | `#ffffff` |
| `panel.prefixe` | Texte avant le code dans le panel (ex. `"#"`) | rien |
| `panel.zoneCode` | Position du code dans le panel (`centreX`, `centreY`, `hauteurLettres`, `largeurMax`) | barre du bas du panel 750 × 1020 |

## À savoir

- L'outil reprend le **mouvement du code** mesuré sur le template After Effects. Il fonctionne pour tout nouvel overlay **tant que le code est placé et animé de la même façon** (pilule, timing, sortie). Si l'animation du code change, il faut refaire la mesure.
- L'overlay doit être déposé en **WebM transparent** : le navigateur ne lit pas le `.mov` ProRes.
- Le dépôt et la page sont **publics** avec un compte GitHub gratuit.
- Gros lots : clique sur **Choisir** (dossier) avant d'exporter. Les fichiers déjà présents dans le dossier sont ignorés, ce qui permet de reprendre un export interrompu.
