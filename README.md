# Étude des caractéristiques des pistes des aéroports du monde

**Auteur :** Donna TOUNKARA  
**Cours :** Statistiques exploratoires  
**Jeu de données :** [OurAirports](catalogue/aeroports/FICHE.md)

## Questions de départ

- Les aéroports qui proposent des vols réguliers ont-ils des pistes plus longues que les autres ?
- Les pistes les plus longues sont-elles aussi les plus larges ?
- Les pistes des aéroports qui proposent des vols réguliers sont-elles plus souvent éclairées ?

## Jeu de données

Les données proviennent de la base collaborative OurAirports, disponible dans le domaine public.

Le fichier initial contient 72 750 observations et 14 variables. Après la préparation des données, j'ai retenu 48 060 aéroports.

## Reproduire l'analyse

```bash
git clone https://github.com/donn-tkr/stats-exploratoires-tounkara.git
cd stats-exploratoires-tounkara
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Redémarrer ensuite le noyau et exécuter toutes les cellules.

## Résultats clés

- Les aéroports proposant des vols réguliers ont une longueur moyenne de piste de 2 291,67 m, contre 1 021,61 m pour les autres.
- La longueur et la largeur des pistes présentent une corrélation positive, mais relativement faible (Pearson = 0,315).
- Parmi les observations renseignées, 73,4 % des aéroports proposant des vols réguliers ont leur plus longue piste éclairée, contre 20,8 % pour les autres.

![Éclairage des pistes selon les vols réguliers](figures/eclairage_vols_reguliers.png)

Le graphique montre que les pistes éclairées sont nettement plus fréquentes dans les aéroports proposant des vols réguliers.

## Limites

- Les nombreuses valeurs manquantes réduisent le nombre d'observations exploitables.
- Le mode de collecte collaboratif ne garantit pas la représentativité des données.
- Le type d'aéroport peut expliquer une partie des différences observées.

## Répartition du travail

Projet réalisé individuellement.

## Usage de l'IA

J'ai utilisé ChatGPT pour approfondir certaines notions statistiques, adapter le code et m'aider à formuler mes interprétations.

## Sources

- [OurAirports – Données extraites le 15/12/2026](https://github.com/davidmegginson/ourairports-data)
- Support de cours de statistiques exploratoires, Thiago Lefebure.
- Notebook et exemples de code fournis par l'enseignant.