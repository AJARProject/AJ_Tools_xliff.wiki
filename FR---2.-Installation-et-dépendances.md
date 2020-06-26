# Installation du composant

Le composant peut être installé comme n'importe quel composant 4D. Il vous suffit de déplacer le fichier _AJ_Tools_xliff.4dbase_ dans le dossier "Components" de votre application.

# Dépendances

Le composant a besoin que 4 tables soient créées dans votre application pour fonctionner.

Ce choix permet de pouvoir travailler en mode client/serveur avec plusieurs personnes en accès simultané.

L'éditeur XLIFF peut aussi bien être utilisé par des développeurs, qui souhaitent créer de nouvelles chaines à insérer dans l'application, que par des traducteurs qui s'occupent de la traduction de ces chaines. Plusieurs traducteurs peuvent ainsi être impliqués et le risque de collision est réduit lorsque l'on travaille directement sur des enregistrements et des tables.

⚠️ **Voici la configuration des tables qui doit être respecter minutieusement** :

_Les tables peuvent être nommées selon votre choix, cependant nous vous recommandons d'utiliser les noms suivants pour chaque table afin de les différencier de vos propres tables._

_Le nom des champs, des relations et les attributs doivent être respectés pour que le composant puisse fonctionner._

## Table Language

Nom : **AJ_Tools_xliff_Language**

Champs :

| Nom | Type | Index | Attributs |
| --- | --- | --- | --- |
| **UUID** | UUID | B-tree | Clé Primaire |
| name | Alpha | B-tree | Unique |
| infos | Object | - | - |

## Table File

Nom : **AJ_Tools_xliff_File**

Champs :

| Nom | Type | Index | Attributs |
| --- | --- | --- | --- |
| **UUID** | UUID | B-tree | Clé Primaire |
| name | Alpha | B-tree | Unique |

## Table Group

Nom : **AJ_Tools_xliff_Group**

Champs :

| Nom | Type | Index | Attributs |
| --- | --- | --- | --- |
| **UUID** | UUID | B-tree | Clé Primaire |
| UUID_File | UUID | Cluster |  |
| resname | Alpha | B-tree | Unique |
| id | Alpha | B-tree | Unique |

## Table String 

Nom : **AJ_Tools_xliff_String**

Champs :

| Nom | Type | Index | Attributs |
| --- | --- | --- | --- |
| **UUID** | UUID | B-tree | Clé Primaire |
| UUID_Group | UUID | Cluster |  |
| resname | Alpha | B-tree | Unique |
| id | Alpha | B-tree | Unique |
| infos | Object | - | - |

## Relations

| Many to One | One to Many | Many to One<br>Nom | One to Many<br>Nom | Attributs |
| --- | --- | --- | --- | --- |
| [Group]UUID_File | [File]UUID | file | groups | Manual, Delete Related Many |
| [String]UUID_Group | [Group]UUID | group | strings | Manual, Delete Related Many |

<p align="center">
  <img src="https://github.com/AJARProject/AJ_Tools_xliff/blob/master/wikiMedia/BDD_relation.png">
</p>

## Utiliser les tables (AJ_Tools_xliff_setTables)

Pour donner au composant l'autorisation d'utiliser ces tables, vous devez passer les dataClasses au composant. Vous devez utiliser la méthode "AJ_Tools_xliff_setTables" avant d'ouvrir l'éditeur. Cette méthode accepte 4 paramètres qui sont les dataClasses dans cet ordre (Language;File;Group;String).

````4d
  AJ_Tools_xliff_setTables (ds.language;ds.file;ds.group;ds.string)
````

Le mieux est d'exécuter cette méthode dans la méthode de base "Sur Ouverture".

Si le composant est utilisé en client/serveur, il est nécessaire d'exécuter cette méthode sur la méthode base "Sur démarrage serveur".

## Lancer l'Éditeur

Pour lancer l'éditeur, lancez simplement la méthode "AJ_Tools_xliff_launchEditor".