# TP1 - Programmation Dynamique en Java (Réflexion et Injection de Dépendances)

## Description

Ce travail pratique consiste à développer une application Java illustrant l'utilisation de la **programmation dynamique**, en particulier **la réflexion (Reflection)**, pour instancier des classes et injecter des dépendances au moment de l’exécution.

L’application est structurée en plusieurs couches utilisant des **interfaces et des implémentations**, permettant une architecture flexible et facilement modifiable.

Le chargement des implémentations est réalisé **dynamiquement à partir d’un fichier de configuration**, évitant ainsi une dépendance à une configuration statique.

---

## Objectifs du TP

Les objectifs principaux de ce TP sont :

* Comprendre le concept de **programmation dynamique en Java**
* Utiliser la **réflexion (Reflection API)** pour instancier des classes
* Implémenter une architecture basée sur des **interfaces**
* Charger les dépendances depuis un **fichier de configuration**
* Comprendre le principe de **l’injection de dépendances manuelle**

---

## Technologies utilisées

Ce projet utilise les technologies suivantes :

* **Java**
* **Reflection API**
* **Programmation orientée objet (POO)**
* **IntelliJ IDEA**
* **JDK 11 ou supérieur**

---

## Structure du projet

```text
src
│
├── dao
│   ├── IDao.java
│   └── DaoImpl.java
│
├── metier
│   ├── IMetier.java
│   └── MetierImpl.java
│
├── presentation
│   └── Presentation2.java
│
├── Main.java
│
config.txt
```

---

## Description des composants

### Interface IDao

Cette interface définit une méthode permettant de récupérer une valeur depuis une source de données.

```java
double getValue();
```

---

### Classe DaoImpl

Cette classe implémente l’interface `IDao` et simule une source de données en retournant une valeur numérique.

```java
public double getValue() {
    return 100;
}
```

---

### Interface IMetier

Cette interface représente la couche métier de l'application.

Elle définit la méthode :

```java
double calcul();
```

---

### Classe MetierImpl

Cette classe implémente la logique métier.

Elle dépend d’un objet `IDao` pour récupérer les données nécessaires au calcul.

Exemple de calcul :

```
result = dao.getValue() * 2
```

---

### Classe Presentation2

Cette classe constitue la **couche de présentation** de l'application.

Elle est responsable de :

* lire le fichier `config.txt`
* charger dynamiquement les classes
* créer les objets via la réflexion
* injecter les dépendances
* exécuter la méthode métier

---

### Fichier config.txt

Ce fichier contient les noms des classes à instancier dynamiquement.

Exemple :

```
dao.DaoImpl
metier.MetierImpl
```

Cela permet de modifier les implémentations **sans modifier le code source**.

---

## Fonctionnement de l'application

Le programme effectue les étapes suivantes :

1. Lecture du fichier `config.txt`
2. Chargement dynamique des classes avec `Class.forName()`
3. Création des objets via `newInstance()`
4. Injection de la dépendance `IDao` dans `MetierImpl`
5. Appel de la méthode `calcul()`
6. Affichage du résultat

---

## Exécution du projet
[Screen Recording 2026-03-10 124031.mp4](execution/Screen%20Recording%202026-03-10%20124031.mp4)
Pour exécuter l'application :

1. Ouvrir le projet dans IntelliJ IDEA
2. Vérifier que le fichier `config.txt` est correctement configuré
3. Lancer la classe :

```
Presentation2
```

Le programme affichera le résultat du calcul dans la console.

Exemple :

```
Résultat = 200.0
```

---

## Principe de l'injection de dépendances

L'injection de dépendances consiste à fournir les objets nécessaires à une classe **depuis l'extérieur**, plutôt que de les créer directement dans la classe.

Dans ce projet, l'injection est réalisée **manuellement via la réflexion Java**.

Cela permet de :

* réduire le couplage entre les classes
* améliorer la flexibilité de l'application
* faciliter les modifications futures

---

## Conclusion

Ce TP démontre comment utiliser la **réflexion en Java** pour construire une application flexible et modulaire.

L'utilisation des interfaces combinée au chargement dynamique des classes permet de modifier les implémentations sans changer le code principal.

Ce principe constitue la base des frameworks modernes tels que **Spring**, qui automatisent l'injection de dépendances.

---

## Auteur

**Abderrahmane Souaiki**
