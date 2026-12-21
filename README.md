# Titre de votre projet : Analyse des résultats du test bechdel

**Équipe :** Abdourahmane Ndiaye · Statistiques exploratoires · décembre 2026

**Jeu de données :** *bechdel* ([fiche](catalogue/bechdel/FICHE.md))

## Question

Questions de départ :

1. Les films sortis après 2000 réussissent ils mieux le test que ceux sortis avant ?
2. Est-ce que dans la plupart des films les personnages féminins se parlent ?
3. Les films où les femmes se parlent ont elles de meilleur recettes ?

## Jeu de données

Collecté par FiveThirtyEight à partir de BechdelTest.com et The-Numbers.com. Licence CC BY 4.0. Une ligne = un film et les informations relatives et le résultat au test bechdel. La population est composée de films sortis entre 1970 et 2013 ; l'échantillon sélectionné ne couvre pas toute la population de films produits entre 1970 et 2013, et nous n'avons pas l'information sur le critère de sélection de l'échantillon. Après la préparation, il reste 1 780 films sur 1 794.

## Reproduire l'analyse

```bash
git clone https://github.com/Abdouragit/stats-exploratoires-Ndiaye.git
cd stats-exploratoires-Ndiaye
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. Les films sortis à partir de 2000 réussissent un peu plus souvent le test : la part de films réussis passe de 38.6 % avant 2000 à 47.3 % ensuite (+8.7 points), χ² = 10.78, p = 0.0010, V de Cramér = 0.078 (lien négligeable). 
2. Dans la plupart des films, les femmes ne se parlent pas (ou pas d'autre chose que d'un homme) : 44.8 % des films réussissent le test contre 55.2 % qui le ratent, dont 28.6 % parce que les femmes ne se parlent pas.
3. Les films qui réussissent le test rapportent en moyenne moins : recettes ×0.70 (t = -4.21, p = 2.7·10⁻⁵, d de Cohen = -0.20), mais à budget comparable l'écart des médianes tombe de -26.4 % à -5.5 % à -8.4 % : l'essentiel de l'écart s'explique par le budget.

![Recettes mondiales selon la réussite au test](figures/recettes_selon_test.png)

*Lecture de la figure : voir la partie 4.1 du notebook.*

## Limites

- Le budget explique l'essentiel de l'écart de recettes (-26.4 % en global, -5 à -8 % à budget comparable), et d'autres variables absentes du jeu peuvent jouer.
- Un test significatif n'est pas un effet important : avec 1 780 films, d de Cohen = -0.20 et V de Cramér = 0,078 sont des effets faibles à négligeables, malgré des p-valeurs de 2.7·10⁻⁵ et 0.0010.
- Le test de Bechdel est un critère minimal et binaire : « réussi » ne veut pas dire « bonne représentation des femmes ».
- Les films couvrent 1970-2013, la sélection n'est pas décrite par la source, et les montants sont ramenés en dollars de 2013.

## Répartition du travail

Travail réalisé seul : Abdourahmane Ndiaye (notebook, interprétations, README).

## Usage de l'IA

Assistant IA Claude (Claude Code) pour écrire et corriger une partie du code (nettoyage en partie 1, graphiques et tableaux, parties 4 et 5) et pour relire mes textes. Les interprétations et conclusions sont rédigées par moi.

## Sources

- Données : FiveThirtyEight, *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : assistant IA Claude (Claude Code), parties 1, 4 et 5 du notebook.
