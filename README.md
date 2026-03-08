
# Kotlin OOP Lab – Player Scores

##  Description

Ce laboratoire introduit les concepts de **programmation orientée objet (OOP) en Kotlin** à travers un petit système de gestion de scores pour des joueurs.

Le programme :

- crée des **joueurs**
- enregistre leurs **scores par niveau**
- calcule le **score total**
- garde le **meilleur score personnel**
- détermine le **gagnant**

Ce lab permet de comprendre :

- les **classes**
- les **objets**
- les **propriétés**
- les **méthodes**
- la **logique de comparaison**

---

# Classe Player

La classe `Player` représente un joueur avec :

- son **nom**
- son **prénom**
- son **score total**
- son **meilleur score personnel**

```kotlin
class Player(val name: String, val surName: String) {

    var totalScore: Int = 0
    var personalBestScore: Int = 0

    fun fullName(): String {
        return name + " " + surName
    }
}
```

### Attributs

| Attribut | Description |
|--------|-------------|
| name | prénom du joueur |
| surName | nom du joueur |
| totalScore | score total du joueur |
| personalBestScore | meilleur score réalisé |

### Méthode

```
fullName()
```

Retourne le **nom complet du joueur**.

---

#  Classe Scores

Cette classe gère la **mise à jour du meilleur score**.

```kotlin
class Scores {

    fun updateBest(best: Int, current: Int): Int {
        if (current > best) {
            return current
        }
        return best
    }
}
```

### Fonctionnement

La méthode compare :

```
best (ancien meilleur score)
current (score actuel)
```

Si `current` est supérieur à `best`, alors le nouveau **meilleur score** devient `current`.

---

#  Programme principal

Le programme principal :

1. crée deux joueurs
2. simule plusieurs niveaux
3. met à jour les scores
4. détermine le gagnant

```kotlin
fun main() {
    val p1 = Player("Nicola", "Tesla")
    val p2 = Player("Thomas", "Edison")

    val scoring = Scores()
    var lvlScore = 0

    lvlScore = 20
    p1.totalScore += lvlScore
    p1.personalBestScore = scoring.updateBest(p1.personalBestScore, lvlScore)

    lvlScore = 35
    p1.totalScore += lvlScore
    p1.personalBestScore = scoring.updateBest(p1.personalBestScore, lvlScore)

    lvlScore = 25
    p1.totalScore += lvlScore
    p1.personalBestScore = scoring.updateBest(p1.personalBestScore, lvlScore)

    lvlScore = 15
    p2.totalScore += lvlScore
    p2.personalBestScore = scoring.updateBest(p2.personalBestScore, lvlScore)

    lvlScore = 30
    p2.totalScore += lvlScore
    p2.personalBestScore = scoring.updateBest(p2.personalBestScore, lvlScore)

    lvlScore = 10
    p2.totalScore += lvlScore
    p2.personalBestScore = scoring.updateBest(p2.personalBestScore, lvlScore)

    val winner: Player
    if (p1.totalScore >= p2.totalScore) {
        winner = p1
    } else {
        winner = p2
    }

    println("Winner " + winner.fullName() + " with a combined score of " + winner.totalScore)
    println("Personal Best Score is = " + winner.personalBestScore)
}
```

---


---

#  Objectifs pédagogiques

Après ce laboratoire, l’étudiant doit être capable de :

- créer une **classe en Kotlin**
- créer et utiliser des **objets**
- manipuler des **propriétés**
- écrire des **méthodes**
- comparer des **scores**
- comprendre les bases de la **programmation orientée objet**

---

# Technologies

- Kotlin
- Programmation orientée objet (OOP)
- Application console

---


# Exemple d'exécution

<img width="1051" height="302" alt="Capture d’écran du 2026-03-08 14-38-03" src="https://github.com/user-attachments/assets/f29ebdf8-285f-489b-86dc-40a90403c53a" />

