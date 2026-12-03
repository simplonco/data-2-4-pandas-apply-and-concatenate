---
title: "2.4 Pandas - Apply and Concatenate"
description: "Applique tes propres fonctions aux colonnes d'un DataFrame avec apply et concatène deux DataFrames pour comparer deux années de météo."
show_toc: true
---

Nouvelle mission avec Pandas

## Objectifs

* Apprends à concaténer 2 DataFrames
* Apprends à appliquer (apply) une fonction à une Série

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "2.3 Pandas - Pivot tables"](https://simplonco.github.io/data-2-3-pandas-pivot-tables/)

## Concaténer deux DataFrames

Le merge dans Pandas sert à fusionner les colonnes. Pour joindre des lignes, tu dois plutôt utiliser `concat`.

```python
pd.concat([df1, df2, df3])
```

![](images/concat-pandas.png)

**La ressource complète pour fusionner, joindre et concaténer**

[https://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html](https://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html)
{:.alert-info}

Plus précisément : `merge` et `concat` peuvent tous les deux fonctionner à l'horizontale et à la verticale, en modifiant le paramètre `axis = 0` ou `axis = 1`.
{:.alert-info}

- `merge` fonctionne avec un pivot (les valeurs d'une colonne servent de clé de jointure).
- `concat` fonctionne avec les en-têtes de colonnes ou de lignes.
{:.alert-info}

Par défaut, et pour la majorité des usages, nous utilisons donc `concat` pour concaténer des lignes avec les mêmes en-têtes de colonnes, et `merge` pour joindre des colonnes avec une colonne de pivot.
{:.alert-info}

## Appliquer une fonction à une Série

Tu sais créer des fonctions avec Python. Tu vas maintenant pouvoir utiliser ces fonctions sur chacune des valeurs d'une Série ou d'un DataFrame. Par exemple, tu peux créer une fonction pour convertir des degrés Celsius en degrés Fahrenheit. Ma fonction prend un nombre en paramètre, et retourne un autre nombre après l'opération :

```python
def convert_CelsToFahr(degres):
    return (degres*1.8 + 32)

print(convert_CelsToFahr(10))
# 50.0
```

Je peux maintenant appliquer ma fonction à la colonne `MAX_TEMPERATURE_C`. La syntaxe est d'appliquer avec `apply` la fonction sur une Série (une colonne du DataFrame). Nous indiquons la fonction sans parenthèses à la fin et sans argument dans ces parenthèses. Pourquoi ? Car `apply` va automatiquement insérer chacune des valeurs de la colonne (la Série), comme argument de ma fonction.

```python
df_weather['MAX_TEMPERATURE_C'].apply(convert_CelsToFahr)
```

J'obtiens alors une nouvelle Série avec le résultat. Je peux enregistrer le résultat dans une nouvelle colonne :

```python
df_weather['MAX_TEMPERATURE_F'] = df_weather['MAX_TEMPERATURE_C'].apply(convert_CelsToFahr)
```

Attention, il faut bien comprendre qu'on applique la fonction à **chacune** des valeurs de la Série, et pas à la Série au global. Ma fonction doit donc ici prendre un nombre en paramètre.
{:.alert-warning}

**Syntaxe courte**

Tu peux utiliser des **fonctions lambda** si tes fonctions sont relativement courtes. Une fonction lambda est une fonction qui n'a pas été définie préalablement. Ici, nous aurions pu par exemple écrire :

```python
df_weather['MAX_TEMPERATURE_C'].apply(lambda x: x*1.8 + 32)
```

Nous obtenons alors le même résultat que précédemment. Dans cette syntaxe, `x` représente chacune des valeurs de la Série.

**Documentation officielle : Apply avec Pandas**

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.apply.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.apply.html)
{:.alert-info}

## Challenge

Dans cette ressource, tu vas reprendre ton notebook de la ressource ci-dessous, le dupliquer, et le compléter avec les missions qui suivent.

[2.1 Pandas - Merge and fill Missing values](https://simplonco.github.io/data-2-1-pandas-merge-and-fill-missing-values/)

Vérifie que tu as 21 colonnes et 365 lignes, et aucune valeur manquante :

```python
df2018.info()
#  #   Column                  Non-Null Count  Dtype
# ---  ------                  --------------  -----
#  0   DATE                    365 non-null    datetime64[ns]
#  1   MAX_TEMPERATURE_C       365 non-null    int64
#  2   MIN_TEMPERATURE_C       365 non-null    int64
#  3   WINDSPEED_MAX_KMH       365 non-null    int64
#  4   TEMPERATURE_MORNING_C   365 non-null    int64
#  5   TEMPERATURE_NOON_C      365 non-null    int64
#  6   TEMPERATURE_EVENING_C   365 non-null    int64
#  7   PRECIP_TOTAL_DAY_MM     365 non-null    float64
#  8   HUMIDITY_MAX_PERCENT    365 non-null    int64
#  9   VISIBILITY_AVG_KM       365 non-null    float64
#  10  PRESSURE_MAX_MB         365 non-null    int64
#  11  CLOUDCOVER_AVG_PERCENT  365 non-null    float64
#  12  HEATINDEX_MAX_C         365 non-null    int64
#  13  DEWPOINT_MAX_C          365 non-null    int64
#  14  WINDTEMP_MAX_C          365 non-null    int64
#  15  WEATHER_CODE_EVENING    365 non-null    float64
#  16  TOTAL_SNOW_MM           365 non-null    float64
#  17  UV_INDEX                365 non-null    float64
#  18  SUNHOUR                 365 non-null    float64
#  19  OPINION                 365 non-null    object
#  20  flag                    365 non-null    bool
```

Si tu n'es pas sûr de ta solution pour la ressource précédente, tu peux repartir de [ce dataset déjà transformé](https://raw.githubusercontent.com/simplonco/data-2-4-pandas-apply-and-concatenate/main/data/weather2018_quest_merge.csv).
{:.alert-info}

Peut-être avais-tu transformé la colonne "DATE" au format Datetime, pour plus de lisibilité sur les graphiques ? C'est un très bon réflexe. Ça ne change pas la suite de la ressource. Mais tu devras penser à adapter tes fonctions suivant que ton paramètre est au format `datetime` ou au format `str`.

**Missions de cette ressource :**

- Crée une fonction `translate` qui traduit chacune des 5 valeurs possibles présentes dans `OPINION` en français. Ta fonction doit prendre un `str` en paramètre, et retourner un autre `str` avec la traduction. Par exemple : `translate("bad")` doit retourner `"mauvais"`. Idem pour `very bad`, `not good not bad`, `good` et `very good`. Tu peux utiliser un dictionnaire `dict`, ou bien des conditions imbriquées (le dictionnaire est plus élégant).

  Attention, tu dois prévoir le cas où l'argument fourni n'est pas l'une des 5 valeurs, et retourner alors le texte inchangé. Par exemple : `translate("hello")` doit retourner `"hello"`.
  {:.alert-warning}

- Applique avec `apply` ta fonction à la Série `OPINION`, vérifie que ça fonctionne, puis stocke le résultat dans cette même colonne `OPINION`.
- Utilise `apply` pour créer une nouvelle colonne `MONTH` qui contiendra le numéro du mois (de 1 à 12). Tu peux définir une fonction, ou utiliser une fonction `lambda`.
- Utilise `apply` pour créer une nouvelle colonne `DAY` qui contiendra le numéro du jour (de 1 à 31). Tu peux définir une fonction, ou utiliser une fonction `lambda`.
- Concatène les lignes du DataFrame 2018, avec celles de 2019 (tu as dû l'importer tout en haut de ton notebook).

  Tu dois obtenir un DataFrame avec 730 lignes (365 * 2) et 25 colonnes :
  {:.alert-info}

  - 20 colonnes communes
  - 2 colonnes `MONTH` et `DAY` communes également
  - 1 colonne `flag` dédiée à 2018
  - 2 colonnes dédiées à 2019 : `WEATHER_CODE_MORNING` et `WEATHER_CODE_NOON`
  {:.alert-info}

- Utilise `apply` pour créer une 26e colonne `YEAR` qui contiendra le numéro de l'année (2018 ou 2019). Tu peux définir une fonction, ou utiliser une fonction `lambda`.
- Trace les 4 graphiques suivants pour comparer 2018 et 2019 :
   - Histogramme de la vitesse du vent
   - Boxplots pour les précipitations
   - Scatterplots pour le `SUNHOUR` et la date
   - Violinplots pour la température maximale

Sur chaque graphique, on pourra lire si 2018 et 2019 sont différents ou similaires, alors utilise de la couleur pour bien les distinguer !

**Après l'analyse technique, voici le moment de l'interprétation métier. D'après toi, quelle année a eu la meilleure météo ? 2018 ou 2019 ? Sur quels critères te bases-tu ?**

### Critères de réussite

* Toutes les missions ont été effectuées

---

[Voir la solution](solution){:.alert-info}
