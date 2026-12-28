# Lot A : émissions CO et NOx d’une turbine à gaz

Débruitage et complétion de séries de capteurs avec un modèle de diffusion (DDPM conditionnel 1D).

**Groupe :** 
Soukaina khalil, 
Wissal El mamouni, 
Mariam El Ibrahimi, 
Nouhayla Et-tamimi
## Données

[Gas Turbine CO and NOx Emission Data Set](https://archive.ics.uci.edu/dataset/551) (UCI, id 551), chargé avec `ucimlrepo` : 36 733 mesures, 11 variables, années 2011 à 2015.

| Ensemble | Années |
|---|---|
| Apprentissage | 2011–2012 |
| Validation | 2013 |
| Test | 2014–2015 |

La normalisation est ajustée sur l’apprentissage seul.

## Méthode

- Fenêtres de 48 mesures (supposées horaires).
- Réseau convolutif 1D dilaté, conditionné par les valeurs connues et un masque (162 571 paramètres).
- 100 étapes de diffusion, 80 époques, graine 42.
- Débruitage par diffusion partielle, complétion par diffusion complète.
- Comparaison avec la moyenne glissante et l’interpolation linéaire.

## Résultats

MAE sur données normalisées (plus petit = meilleur).

### Débruitage

| Bruit σ | Signal bruité | Meilleure moyenne glissante | Diffusion DDIM |
|---|---|---|---|
| 0,1 | 0,080 | 0,121 | **0,063** |
| 0,3 | 0,240 | 0,194 | **0,137** |
| 0,5 | 0,399 | 0,263 | **0,188** |

### Complétion

| Scénario | Interpolation linéaire | DDIM (50 pas) | DDPM (100 pas) |
|---|---|---|---|
| Lacunes 3–6 h | 0,269 | 0,315 | **0,233** |
| Lacunes 6–12 h | 0,354 | 0,393 | **0,283** |
| Panne simultanée 6–12 h | **0,349** | 0,842 | 0,658 |

## Conclusions

- La diffusion DDIM obtient la meilleure MAE en débruitage aux trois niveaux de bruit testés.
- En complétion, le DDPM est le meilleur sur la MAE globale quand les lacunes sont indépendantes entre capteurs.
- L’interpolation linéaire reste meilleure en cas de panne simultanée, et sur le NOx dans les trois scénarios.

## Limites

- Pas d’horodatage dans les données : l’hypothèse « une ligne = une heure » reste à vérifier.
- Des trous temporels sont probables dans la série.
- Une seule graine d’entraînement a été testée.
- Le CO a une distribution à queue lourde, ce que la normalisation standard gère mal.

## Exécution

En local :

```bash
pip install ucimlrepo numpy pandas matplotlib scikit-learn torch jupyter
jupyter notebook projet_diffusion_turbine.ipynb
```

L’entraînement a pris environ 11 minutes sur CPU.
