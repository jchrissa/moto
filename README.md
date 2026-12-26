# moto — Tableau de bord Energica (Bluefy)

Page web **autonome** (un seul fichier) pour piloter une Energica Eva Ribelle via le
dongle **OBDLink CX** en Bluetooth Low Energy, depuis **Bluefy** sur iPhone.

## Utilisation

1. Activer **GitHub Pages** : Settings → Pages → *Deploy from a branch* → `main` → `/ (root)`.
2. Ouvrir dans Bluefy : `https://jchrissa.github.io/moto/`
3. **Ne PAS appairer** l'OBDLink CX dans Réglages → Bluetooth d'iOS : Bluefy s'en charge.
4. Brancher le dongle, puis dans la page : **Connexion → Connecter l'OBDLink CX**,
   puis **Télémétrie → Échantillonner** pour vérifier que le bus CAN répond.

> ⚠️ **Bluefy exige une connexion HTTPS** pour activer Web Bluetooth — c'est pour ça
> que la page est hébergée sur GitHub Pages et pas ouverte comme fichier local.

## Source

`index.html` est généré depuis le dépôt `energica-re` :

```bash
python3 tools/gen_web.py     # produit web/energica.html
cp web/energica.html index.html
```

## ⚠️ Avertissements

- Des écritures ont déjà été exécutées sur cette moto (journal `audit_ecritures.jsonl`).
- La moto n'autorise qu'**~3 déverrouillages SecurityAccess par cycle d'allumage**.
- Une visite chez le concessionnaire **annule** les modifications.
- Moto **à l'arrêt, sur béquille, hors charge**.
- Vérifier le câblage de la prise : CAN-H broche 6, CAN-L broche 14.
