# RunnerPrototype

Prototype d'un jeu mobile simple (endless runner) développé en HTML5 avec Phaser 3.  
AppId : `com.example.runner` — Nom de l'app : `RunnerPrototype`.

## Contenu
- `index.html` — page principale (charge Phaser et le jeu)  
- `src/game.js` — logique du jeu (joueur, obstacles, collisions, score, contrôles tactiles)  
- `www/` — version web utilisée par Capacitor / PWA  
- `capacitor.config.json` — configuration Capacitor (webDir: `www`)  
- `.github/workflows/ios-build.yml` — workflow GitHub Actions pour build iOS (simulateur)

## Lancer localement (test rapide)
Ouvrir un terminal dans le dossier du projet et lancer un serveur HTTP simple :
```bash
cd /Users/mac/Documents/jeux
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
