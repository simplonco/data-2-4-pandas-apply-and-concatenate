---
title: "2.4 Pandas - Apply and Concatenate - Solution"
description: "Applique tes propres fonctions aux colonnes d'un DataFrame avec apply et concatène deux DataFrames pour comparer deux années de météo."
show_toc: true
parent: "2.4 Pandas - Apply and Concatenate"
---

Voici une solution pour chaque mission du challenge. Ce n'est pas la seule possible : si ton DataFrame final contient les mêmes valeurs et tes graphiques permettent la même comparaison, ton travail est tout aussi valable !

## Point de départ

Cette solution repart du [dataset 2018 déjà transformé](https://raw.githubusercontent.com/simplonco/data-2-4-pandas-apply-and-concatenate/main/data/weather2018_quest_merge.csv) et du dataset 2019.

```python
import pandas as pd

df2018 = pd.read_csv("https://raw.githubusercontent.com/simplonco/data-2-4-pandas-apply-and-concatenate/main/data/weather2018_quest_merge.csv")
df2019 = pd.read_csv("https://raw.githubusercontent.com/simplonco/data-2-4-pandas-apply-and-concatenate/main/data/weather2019.csv")

# On convertit la colonne DATE au format datetime dans les deux DataFrames
df2018['DATE'] = pd.to_datetime(df2018['DATE'])
df2019['DATE'] = pd.to_datetime(df2019['DATE'])

print(df2018.shape)
# (365, 21)
print(df2018.isna().sum().sum())
# 0
```

## Mission 1 : la fonction `translate`

> Crée une fonction `translate` qui traduit chacune des 5 valeurs possibles présentes dans `OPINION` en français. Ta fonction doit prendre un `str` en paramètre, et retourner un autre `str` avec la traduction. Si l'argument fourni n'est pas l'une des 5 valeurs, elle retourne le texte inchangé.

```python
def translate(opinion):
    translations = {
        'very bad': 'très mauvais',
        'bad': 'mauvais',
        'not good not bad': 'ni bon ni mauvais',
        'good': 'bon',
        'very good': 'très bon',
    }
    # .get() renvoie la traduction si la clé existe, sinon la valeur par défaut : le texte d'origine
    return translations.get(opinion, opinion)

print(translate("bad"))
# mauvais
print(translate("very good"))
# très bon
print(translate("hello"))
# hello
```

`dict.get(clé, défaut)` évite d'écrire une condition : si `opinion` n'est pas une clé du dictionnaire, la fonction retourne `opinion` tel quel.

## Mission 2 : appliquer `translate` à `OPINION`

> Applique avec `apply` ta fonction à la Série `OPINION`, vérifie que ça fonctionne, puis stocke le résultat dans cette même colonne `OPINION`.

```python
# On vérifie d'abord le résultat, sans modifier le DataFrame
print(df2018['OPINION'].apply(translate).head(3).tolist())
# ['mauvais', 'mauvais', 'mauvais']

# Puis on l'enregistre dans la colonne OPINION
df2018['OPINION'] = df2018['OPINION'].apply(translate)
print(df2018['OPINION'].value_counts())
# OPINION
# bon                  91
# très mauvais         82
# mauvais              79
# ni bon ni mauvais    68
# unknown              24
# très bon             21
# Name: count, dtype: int64
```

Le dataset contient une 6e valeur, `unknown`, pour les jours sans avis : c'est exactement le cas prévu par l'avertissement de l'énoncé. Grâce à la valeur par défaut, `translate` la laisse inchangée.

## Mission 3 : la colonne `MONTH`

> Utilise `apply` pour créer une nouvelle colonne `MONTH` qui contiendra le numéro du mois (de 1 à 12).

```python
df2018['MONTH'] = df2018['DATE'].apply(lambda date: date.month)
print(df2018[['DATE', 'MONTH']].iloc[[0, 40, 364]])
#           DATE  MONTH
# 0   2018-01-01      1
# 40  2018-02-10      2
# 364 2018-12-31     12
```

Chaque valeur de `DATE` est un `Timestamp` (un datetime Pandas) : son attribut `.month` donne le numéro du mois. Si tu as gardé `DATE` au format texte (`'2018-02-10'`), tu peux extraire le mois avec `lambda date: int(date[5:7])`.

## Mission 4 : la colonne `DAY`

> Utilise `apply` pour créer une nouvelle colonne `DAY` qui contiendra le numéro du jour (de 1 à 31).

```python
df2018['DAY'] = df2018['DATE'].apply(lambda date: date.day)
print(df2018[['DATE', 'MONTH', 'DAY']].iloc[[0, 40, 364]])
#           DATE  MONTH  DAY
# 0   2018-01-01      1    1
# 40  2018-02-10      2   10
# 364 2018-12-31     12   31
```

Au format texte, ce serait `lambda date: int(date[8:10])`.

## Mission 5 : concaténer 2018 et 2019

> Concatène les lignes du DataFrame 2018 avec celles de 2019.

```python
df_2018_2019 = pd.concat([df2018, df2019])
print(df_2018_2019.shape)
# (730, 25)
```

On obtient bien 730 lignes et 25 colonnes. `concat` aligne les colonnes par leur nom : les colonnes propres à une seule année (`flag` pour 2018, `WEATHER_CODE_MORNING` et `WEATHER_CODE_NOON` pour 2019) sont remplies avec `NaN` pour l'autre année.

```python
print(df_2018_2019[['flag', 'WEATHER_CODE_MORNING', 'WEATHER_CODE_NOON']].isna().sum())
# flag                    365
# WEATHER_CODE_MORNING    365
# WEATHER_CODE_NOON       365
# dtype: int64
```

L'index conserve les numéros de ligne d'origine (de 0 à 364, deux fois). Pour obtenir un index de 0 à 729, ajoute `ignore_index=True` : `pd.concat([df2018, df2019], ignore_index=True)`.

## Mission 6 : la colonne `YEAR`

> Utilise `apply` pour créer une 26e colonne `YEAR` qui contiendra le numéro de l'année (2018 ou 2019).

```python
df_2018_2019['YEAR'] = df_2018_2019['DATE'].apply(lambda date: date.year)
print(df_2018_2019.shape)
# (730, 26)
print(df_2018_2019['YEAR'].value_counts())
# YEAR
# 2018    365
# 2019    365
# Name: count, dtype: int64
```

## Mission 7 : les 4 graphiques

> Trace les 4 graphiques suivants pour comparer 2018 et 2019 : histogramme de la vitesse du vent, boxplots pour les précipitations, scatterplots pour le `SUNHOUR` et la date, violinplots pour la température maximale.

Avec Seaborn, le paramètre `hue` (ou `x` pour les boxplots et violinplots) sépare les deux années par une couleur.

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Histogramme de la vitesse du vent
sns.histplot(data=df_2018_2019, x='WINDSPEED_MAX_KMH', hue='YEAR', bins=12, palette=['indianred', 'teal'])
plt.title("Vitesse maximale du vent")
plt.xlabel('Vitesse (km/h)')
plt.ylabel('Nombre de jours')
plt.show()

# Boxplots des précipitations
sns.boxplot(data=df_2018_2019, x='YEAR', y='PRECIP_TOTAL_DAY_MM', hue='YEAR', palette=['indianred', 'teal'], legend=False)
plt.title("Précipitations")
plt.xlabel('Année')
plt.ylabel('Précipitations (mm)')
plt.show()

# Scatterplot de l'ensoleillement selon la date
sns.scatterplot(data=df_2018_2019, x='DATE', y='SUNHOUR', hue='YEAR', palette=['indianred', 'teal'])
plt.title("Heures d'ensoleillement")
plt.xlabel('Date')
plt.ylabel("Heures d'ensoleillement")
plt.show()

# Violinplots de la température maximale
sns.violinplot(data=df_2018_2019, x='YEAR', y='MAX_TEMPERATURE_C', hue='YEAR', palette=['indianred', 'teal'], legend=False)
plt.title("Température maximale")
plt.xlabel('Année')
plt.ylabel('Température maximale (°C)')
plt.show()
```

## Interprétation : quelle année a eu la meilleure météo ?

Il n'y a pas de réponse unique : tout dépend des critères que tu retiens. Appuie-toi sur des chiffres, par exemple :

```python
print(df_2018_2019.groupby('YEAR')[['MAX_TEMPERATURE_C', 'SUNHOUR', 'PRECIP_TOTAL_DAY_MM', 'WINDSPEED_MAX_KMH']].mean().round(1))
#       MAX_TEMPERATURE_C  SUNHOUR  PRECIP_TOTAL_DAY_MM  WINDSPEED_MAX_KMH
# YEAR
# 2018               16.9     10.0                  1.1               19.2
# 2019               16.8      9.3                  3.0               19.6
```

Les températures maximales et le vent sont très proches d'une année à l'autre. En revanche, 2018 a été plus ensoleillée et presque trois fois moins pluvieuse que 2019 (1,1 mm de pluie par jour en moyenne, contre 3,0 mm). Si tes critères sont le soleil et la pluie, 2018 a eu la meilleure météo. L'essentiel est de justifier ta réponse avec tes graphiques et tes chiffres.
