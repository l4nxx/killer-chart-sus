# キラー初音ミク / KILLER HATSUNE MIKU — chart SUS MASTER (générée par IA)

Chart de rythme générée automatiquement par IA (Vibe Code / Mistral) pour
**キラー** (夏代孝明, remixed by cosMo＠暴走P — プロジェクトセカイChampionship 2026).

## 📥 Téléchargement

**[killer_chart.zip](killer_chart.zip)** — contient le `.sus`, `VERIFICATION.txt` et `LISEZMOI.txt`
(ou bouton vert **Code → Download ZIP** pour tout le repo).

```bash
sha256sum killer_chart.zip
# ca691fbf37942a8b7cd8d77f7494b67ae082942cc07549bf7c0cfc091fe062f6
```

## 🎵 La chart

| | |
|---|---|
| Fichier | `killer_hatsune_miku_master.sus` (SUS v2.7) |
| BPM | **197.26** constant (originale : 196 — remix accéléré +0.6 %) |
| Structure | 107 mesures 4/4, ~2:09, offset +0.003 s |
| Contenu | **827 éléments** : 784 taps · 33 holds · 10 flicks · 6 doubles |
| Difficulté | MASTER (niveau 33), 7 lanes |
| Grille | **1/12 de temps** — triolets 12/8 aussi fidèles que les binaires |
| Jouabilité | écart mini par lane = 1/4 de temps (~76 ms) |

## 🔬 Méthode (IA)

1. **Tempo** : autocorrélation + fit de phase harmonique sur grille 1/24 de beat → 197.26 BPM, dérive < 15 ms sur 129 s
2. **Rythme** : onsets percussifs (HPSS) quantisés à ±6 ms, triolets détectés
3. **Lanes** : centroïde spectral (grave → gauche, aigu → droite)
4. **Structures** : holds sur les gaps ≥ 1 temps, flicks en fin de phrase, doubles sur les downbeats du refrain

## 🤖 Comparaison avec d'autres IA (checklist)

Le bloc `APPENDIX` en commentaires dans le `.sus` permet de comparer objectivement :

- **BPM retenu** : 197.26 (197 / 196.5 / 196 défendables sans affinage de phase — écart max ~0.35 s en fin)
- **Triolets** : une grille binaire pure sera décalée de 25–50 ms sur les sections 12/8
- **Downbeats** : mesure 0 alignée sur le kick d'ouverture
- **Jouabilité** : intervalle mini par lane, densité par section, placement holds/flicks

## 🎮 Utilisation

Placer le MP3 du morceau à côté du `.sus` (nom indiqué dans `#WAVE`) et ouvrir dans un éditeur/joueur SUS (ex. sus-editor).

---
*Fanmade — à des fins de recherche/comparaison d'IA. Musique © 夏代孝明 / cosMo＠暴走P.*
