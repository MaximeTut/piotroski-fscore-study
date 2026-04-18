# Piotroski F-score — étude empirique 10 ans (2015-2024)

Test empirique du Piotroski F-score sur un univers **point-in-time** : S&P 500 + Nasdaq 100 + CAC 40 + DAX + SMI + BEL 20, avec ex-membres inclus.

- **6 026 observations** sur **821 entreprises**
- Anchor = date de publication du bilan + 120 jours
- Horizons testés : 1 an, 3 ans, 5 ans
- Rendements winsorisés à 1 %

## Contenu

- `notebook_piotroski_resultats.ipynb` — notebook avec l'analyse et les graphiques
- `data/` — CSV utilisés par le notebook
  - `piotroski_pit_observations.csv` — score + rendements par observation
  - `piotroski_pit_buckets.csv` — rendement moyen par score (0 à 9)
  - `piotroski_pit_groups.csv` — rendement moyen par groupe (low / mid / high)
  - `piotroski_pit_stats.csv` — corrélations Spearman par horizon

## Utilisation

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook notebook_piotroski_resultats.ipynb
```

## Résultat principal

| Horizon | Low 0-3 | Mid 4-6 | High 7-9 | Spread | IC Spearman |
|---------|---------|---------|----------|--------|-------------|
| 1 an    | +7.9%   | +8.0%   | +7.7%    | −0.2 pts | +0.010 (n.s.) |
| 3 ans   | +21.3%  | +24.6%  | +26.8%   | +5.5 pts | +0.050 (p=0.001) |
| 5 ans   | +47.7%  | +49.9%  | +56.6%   | +8.9 pts | +0.070 (p<0.0001) |

Signal faible à 1 an, modeste mais monotone à 3-5 ans. Piotroski se comporte comme un **filtre de qualité**, pas comme un signal alpha autonome.
