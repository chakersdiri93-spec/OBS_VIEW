# Chakrounview XAUUSD — Terminal Order Flow

## Déploiement Render

Terminal désormais spécialisé exclusivement sur XAUUSD : graphique, watchlist, flux, footprint, Delta Profile et bot scalper sont verrouillés sur l’or. Les autres actifs sont refusés pour éviter les mélanges de marchés et de volumes.

- Build Command : `pip install -r requirements.txt`
- Start Command : `gunicorn app:app --bind 0.0.0.0:$PORT --workers 1 --threads 8 --timeout 120`
- Health Check Path : `/diagnostic`

Importez **tout le contenu de ce dossier** à la racine de votre dépôt GitHub (pas le dossier parent lui-même), puis lancez un nouveau déploiement.

## Exécution locale

```bash
pip install -r requirements.txt
python app.py
```

## Important

La version hébergée sur Render est accessible publiquement. Elle est destinée aux essais et au compte virtuel/démo uniquement. Ne saisissez pas de clés API privées ni de connexion à un compte de trading réel dans cette instance publique.


## Sources de données XAUUSD

- Flux public OKX : contrat perpétuel `XAU-USDT-SWAP`, utilisé pour les bougies et les exécutions publiques qui alimentent le Footprint/Delta Profile. Il s’agit d’un contrat coté en USDT, pas du CFD XAUUSD propre à un broker.
- MetaTrader 5 : si connecté, le symbole Or du broker (XAU/GOLD) peut être utilisé pour les cours et le trading selon les capacités du broker. Les données de flux OKX et les prix MT5 ne doivent pas être considérés comme un seul carnet consolidé.
- Le Delta Bid/Ask classe les transactions agressives réellement reçues du flux choisi ; il ne représente pas les quantités en attente du carnet.
- Le bot reste un outil de démonstration ; vérifier le flux et les paramètres avant toute utilisation.
