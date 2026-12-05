# Révisions DS (50 min) — Seconde

**Au programme :**
1. Automatismes : équations (séries 13 à 16)
2. Chapitre 3 — Nombres réels : ensembles de nombres, puissances, racine carrée, théorème de Pythagore
3. Identités remarquables

---

## Partie 1 — Résumé de cours

### 1. Les équations

#### 1.1 Équations du premier degré

**Principe :** on peut ajouter ou soustraire le même nombre aux deux membres, et multiplier ou diviser les deux membres par le même nombre **non nul**.

**Méthode :**
1. Développer si besoin (attention au signe « − » devant une parenthèse).
2. Regrouper les termes en $`x`$ d'un côté et les nombres de l'autre.
3. Diviser par le coefficient de $`x`$.
4. Conclure avec $`S = \{\dots\}`$.

> **Exemple :** $`13x - 4 = 7x + 11`$<br>
> $`13x - 7x = 11 + 4`$<br>
> $`6x = 15`$<br>
> $`x = \dfrac{15}{6} = \dfrac{5}{2}`$  donc $`S = \left\{\dfrac{5}{2}\right\}`$

⚠️ **Piège classique :** $`9 - (2x + 1) = 9 - 2x - 1`$ (le « − » change **tous** les signes dans la parenthèse).

⚠️ **Avec des fractions :** $`\dfrac{2}{3}x = \dfrac{5}{7}`$ → on multiplie par l'inverse : $`x = \dfrac{5}{7} \times \dfrac{3}{2} = \dfrac{15}{14}`$.

#### 1.2 Équations du type $`x^2 = a`$

| Cas | Solutions |
|---|---|
| $`a > 0`$ | deux solutions : $`x = \sqrt{a}`$ ou $`x = -\sqrt{a}`$ |
| $`a = 0`$ | une solution : $`x = 0`$ |
| $`a < 0`$ | **aucune solution** : $`S = \varnothing`$ (un carré est toujours positif) |

> **Exemples :** $`x^2 = 64 \Rightarrow S = \{-8 ; 8\}`$  ·  $`x^2 = 3 \Rightarrow S = \{-\sqrt{3} ; \sqrt{3}\}`$  ·  $`x^2 = -9 \Rightarrow S = \varnothing`$

⚠️ Ne pas oublier la solution négative !

#### 1.3 Équation produit nul

**Propriété :** un produit est nul **si et seulement si** l'un au moins de ses facteurs est nul.

```math
A \times B = 0 \iff A = 0 \ \text{ou} \ B = 0
```

> **Exemple :** $`(5x + 10)(2x - 6) = 0`$<br>
> $`5x + 10 = 0`$ ou $`2x - 6 = 0`$<br>
> $`x = -2`$ ou $`x = 3`$  donc $`S = \{-2 ; 3\}`$

Ça marche aussi avec 3 facteurs : $`x(5x+2)(7x-2) = 0 \Rightarrow S = \left\{-\dfrac{2}{5} ; 0 ; \dfrac{2}{7}\right\}`$

⚠️ Cette propriété ne marche **que** si le membre de droite vaut **0**.

#### 1.4 Mettre un problème en équation

1. Choisir l'inconnue (« Soit $`x`$ le nombre de… »).
2. Traduire l'énoncé en équation.
3. Résoudre.
4. Vérifier et **répondre par une phrase**.

---

### 2. Les ensembles de nombres

| Symbole | Nom | Définition | Exemples |
|---|---|---|---|
| $`\mathbb{N}`$ | Entiers naturels | entiers positifs | $`0 ; 1 ; 2 ; 37`$ |
| $`\mathbb{Z}`$ | Entiers relatifs | entiers positifs ou négatifs | $`-5 ; 0 ; 12`$ |
| $`\mathbb{D}`$ | Décimaux | s'écrivent $`\dfrac{a}{10^n}`$ ($`a \in \mathbb{Z}`$, $`n \in \mathbb{N}`$) | $`2{,}5 ; -0{,}03 ; \dfrac{1}{4}`$ |
| $`\mathbb{Q}`$ | Rationnels | s'écrivent $`\dfrac{a}{b}`$ ($`a \in \mathbb{Z}`$, $`b \in \mathbb{Z}^*`$) | $`\dfrac{1}{3} ; -\dfrac{2}{7}`$ |
| $`\mathbb{R}`$ | Réels | tous les nombres de la droite graduée | $`\sqrt{2} ; \pi`$ |

**Inclusions :** $`\mathbb{N} \subset \mathbb{Z} \subset \mathbb{D} \subset \mathbb{Q} \subset \mathbb{R}`$

**Notations :** $`\in`$ = « appartient à » (pour un nombre) ; $`\subset`$ = « est inclus dans » (pour un ensemble).

**À retenir :**
- $`\dfrac{1}{3} = 0{,}333\dots`$ n'est **pas** décimal (écriture infinie) mais il est rationnel.
- $`\sqrt{2}`$ et $`\pi`$ ne sont **pas** rationnels (ils sont « irrationnels »).
- $`\sqrt{16} = 4 \in \mathbb{N}`$ : toujours simplifier avant de conclure !
- $`\dfrac{12}{4} = 3 \in \mathbb{N}`$.

---

### 3. Les puissances

**Définition :** pour $`n`$ entier $`\geq 1`$ : $`a^n = \underbrace{a \times a \times \dots \times a}_{n \text{ facteurs}}`$ ; $`a^0 = 1`$ ; $`a^{-n} = \dfrac{1}{a^n}`$ (pour $`a \neq 0`$)

**Règles de calcul** ($`a, b \neq 0`$, $`m, n`$ entiers) :

| Règle | Exemple |
|---|---|
| $`a^m \times a^n = a^{m+n}`$ | $`2^3 \times 2^4 = 2^7`$ |
| $`\dfrac{a^m}{a^n} = a^{m-n}`$ | $`\dfrac{5^6}{5^2} = 5^4`$ |
| $`(a^m)^n = a^{m \times n}`$ | $`(3^2)^4 = 3^8`$ |
| $`(a \times b)^n = a^n \times b^n`$ | $`(2x)^3 = 8x^3`$ |
| $`\left(\dfrac{a}{b}\right)^n = \dfrac{a^n}{b^n}`$ | $`\left(\dfrac{2}{3}\right)^2 = \dfrac{4}{9}`$ |

⚠️ **Pièges :**
- $`(-2)^2 = 4`$ mais $`-2^2 = -4`$
- $`2^3 \times 3^2`$ : bases différentes, **on ne peut pas** additionner les exposants
- $`a^m + a^n \neq a^{m+n}`$

**Écriture scientifique :** $`a \times 10^n`$ avec $`1 \leq a < 10`$ et $`n \in \mathbb{Z}`$.
> $`45\,000 = 4{,}5 \times 10^4`$  ·  $`0{,}00072 = 7{,}2 \times 10^{-4}`$

---

### 4. La racine carrée

**Définition :** pour $`a \geq 0`$, $`\sqrt{a}`$ est le nombre **positif** dont le carré vaut $`a`$.

```math
\left(\sqrt{a}\right)^2 = a \qquad \sqrt{a^2} = a \ \text{(si } a \geq 0\text{)}
```

**Carrés parfaits à connaître :** $`1, 4, 9, 16, 25, 36, 49, 64, 81, 100, 121, 144`$

**Règles** ($`a \geq 0`$, $`b > 0`$) :

| ✅ Vrai | ❌ Faux en général |
|---|---|
| $`\sqrt{a \times b} = \sqrt{a} \times \sqrt{b}`$ | $`\sqrt{a + b} = \sqrt{a} + \sqrt{b}`$ |
| $`\sqrt{\dfrac{a}{b}} = \dfrac{\sqrt{a}}{\sqrt{b}}`$ | $`\sqrt{a - b} = \sqrt{a} - \sqrt{b}`$ |

> Contre-exemple : $`\sqrt{9 + 16} = \sqrt{25} = 5`$ alors que $`\sqrt{9} + \sqrt{16} = 3 + 4 = 7`$.

**Simplifier une racine** (on cherche le plus grand carré parfait qui divise le nombre) :
> $`\sqrt{50} = \sqrt{25 \times 2} = 5\sqrt{2}`$  ·  $`\sqrt{12} = \sqrt{4 \times 3} = 2\sqrt{3}`$

**Additionner :** comme des « $`x`$ » : $`3\sqrt{2} + 5\sqrt{2} = 8\sqrt{2}`$.

---

### 5. Le théorème de Pythagore

**Théorème :** si le triangle $`ABC`$ est rectangle en $`A`$, alors $`BC^2 = AB^2 + AC^2`$ ($`BC`$ = hypoténuse, le plus grand côté, en face de l'angle droit).<br>
→ Sert à **calculer une longueur**.

**Réciproque :** si $`BC^2 = AB^2 + AC^2`$, alors le triangle $`ABC`$ est rectangle en $`A`$.<br>
→ Sert à **prouver qu'un triangle est rectangle**.

**Méthode pour la réciproque :** calculer **séparément** le carré du plus grand côté et la somme des carrés des deux autres, puis comparer.
- Égalité → rectangle.
- Pas d'égalité → **pas** rectangle (contraposée).

> **Exemple :** $`AB = 5`$, $`AC = 12`$, $`BC = 13`$. $`BC^2 = 169`$ et $`AB^2 + AC^2 = 25 + 144 = 169`$. Égalité donc $`ABC`$ est rectangle en $`A`$.

**Triplets à connaître :** $`(3 ; 4 ; 5)`$, $`(6 ; 8 ; 10)`$, $`(5 ; 12 ; 13)`$

---

### 6. Les identités remarquables

```math
\boxed{(a + b)^2 = a^2 + 2ab + b^2}
```
```math
\boxed{(a - b)^2 = a^2 - 2ab + b^2}
```
```math
\boxed{(a + b)(a - b) = a^2 - b^2}
```

**Développer** = de gauche à droite. **Factoriser** = de droite à gauche.

> $`(x + 3)^2 = x^2 + 6x + 9`$<br>
> $`(2x - 5)^2 = 4x^2 - 20x + 25`$<br>
> $`(3x + 1)(3x - 1) = 9x^2 - 1`$<br>
> $`x^2 - 49 = (x - 7)(x + 7)`$

⚠️ **Erreur n°1 :** $`(a + b)^2 \neq a^2 + b^2`$ → il manque le double produit $`2ab`$ !<br>
⚠️ $`(2x)^2 = 4x^2`$ et non $`2x^2`$.

**Astuce pour reconnaître $`a^2 + 2ab + b^2`$ :** repérer deux carrés ($`a^2`$ et $`b^2`$), puis vérifier que le terme du milieu est bien $`2 \times a \times b`$.
> $`9x^2 + 12x + 4`$ : $`9x^2 = (3x)^2`$, $`4 = 2^2`$, et $`2 \times 3x \times 2 = 12x`$ ✅ donc $`= (3x + 2)^2`$

---

## Partie 2 — Exercices (avec corrections)

> Clique sur **« Voir la correction »** sous chaque exercice pour afficher la solution.

### 🟢 Niveau facile

**Exercice 1.** Résoudre dans $`\mathbb{R}`$ :<br>
a) $`3x - 7 = 8`$  b) $`-5x = 20`$  c) $`x^2 = 49`$  d) $`(x - 2)(x + 6) = 0`$

<details>
<summary>✅ Voir la correction</summary>

a) $`3x = 15`$ donc $`x = 5`$ → $`S = \{5\}`$<br>
b) $`x = \dfrac{20}{-5} = -4`$ → $`S = \{-4\}`$<br>
c) $`S = \{-7 ; 7\}`$<br>
d) $`x - 2 = 0`$ ou $`x + 6 = 0`$ → $`S = \{-6 ; 2\}`$

</details>

**Exercice 2.** Compléter par $`\in`$ ou $`\notin`$ :<br>
a) $`-4 \ \dots\ \mathbb{N}`$  b) $`2{,}5 \ \dots\ \mathbb{D}`$  c) $`\dfrac{1}{3} \ \dots\ \mathbb{D}`$  d) $`\sqrt{2} \ \dots\ \mathbb{Q}`$  e) $`\sqrt{25} \ \dots\ \mathbb{N}`$

<details>
<summary>✅ Voir la correction</summary>

a) $`\notin`$ (négatif) b) $`\in`$ c) $`\notin`$ ($`0{,}333\dots`$ infini) d) $`\notin`$ e) $`\in`$ car $`\sqrt{25} = 5`$

</details>

**Exercice 3.** Écrire sous la forme d'une seule puissance :<br>
a) $`10^3 \times 10^{-5}`$  b) $`(2^3)^2`$  c) $`\dfrac{7^8}{7^3}`$  d) $`5^0`$

<details>
<summary>✅ Voir la correction</summary>

a) $`10^{-2}`$ b) $`2^6`$ c) $`7^5`$ d) $`1`$

</details>

**Exercice 4.** Calculer : a) $`\sqrt{36}`$  b) $`\left(\sqrt{7}\right)^2`$  c) $`\sqrt{4 \times 9}`$

<details>
<summary>✅ Voir la correction</summary>

a) $`6`$ b) $`7`$ c) $`\sqrt{36} = 6`$ (ou $`2 \times 3`$)

</details>

**Exercice 5.** Développer : a) $`(x + 3)^2`$  b) $`(x - 4)^2`$  c) $`(x + 5)(x - 5)`$

<details>
<summary>✅ Voir la correction</summary>

a) $`x^2 + 6x + 9`$ b) $`x^2 - 8x + 16`$ c) $`x^2 - 25`$

</details>

**Exercice 6.** Le triangle $`ABC`$ est rectangle en $`A`$ avec $`AB = 6`$ cm et $`AC = 8`$ cm. Calculer $`BC`$.

<details>
<summary>✅ Voir la correction</summary>

Rectangle en $`A`$, donc d'après Pythagore : $`BC^2 = 6^2 + 8^2 = 36 + 64 = 100`$, donc $`BC = \sqrt{100} = 10`$ cm.

</details>

---

### 🟡 Niveau moyen

**Exercice 7.** Résoudre dans $`\mathbb{R}`$ :<br>
a) $`5(x - 2) = 3x + 4`$  b) $`7 - (3x - 2) = 2x - 1`$  c) $`(2x - 3)(x + 4) = 0`$  d) $`x^2 = 5`$

<details>
<summary>✅ Voir la correction</summary>

a) $`5x - 10 = 3x + 4 \Rightarrow 2x = 14 \Rightarrow x = 7`$ → $`S = \{7\}`$<br>
b) $`7 - 3x + 2 = 2x - 1 \Rightarrow 9 - 3x = 2x - 1 \Rightarrow 10 = 5x \Rightarrow x = 2`$ → $`S = \{2\}`$<br>
c) $`2x - 3 = 0`$ ou $`x + 4 = 0`$ → $`S = \left\{-4 ; \dfrac{3}{2}\right\}`$<br>
d) $`S = \{-\sqrt{5} ; \sqrt{5}\}`$

</details>

**Exercice 8.** Donner l'écriture scientifique :<br>
a) $`0{,}00045`$  b) $`3 \times 10^5 \times 2 \times 10^{-2}`$  c) $`\dfrac{8 \times 10^{6}}{4 \times 10^{-2}}`$

<details>
<summary>✅ Voir la correction</summary>

a) $`4{,}5 \times 10^{-4}`$<br>
b) $`6 \times 10^{3}`$<br>
c) $`2 \times 10^{6-(-2)} = 2 \times 10^{8}`$

</details>

**Exercice 9.** Simplifier :<br>
a) $`\sqrt{50}`$  b) $`\sqrt{12} + \sqrt{27}`$  c) $`\sqrt{72} - \sqrt{8}`$

<details>
<summary>✅ Voir la correction</summary>

a) $`\sqrt{25 \times 2} = 5\sqrt{2}`$<br>
b) $`2\sqrt{3} + 3\sqrt{3} = 5\sqrt{3}`$<br>
c) $`6\sqrt{2} - 2\sqrt{2} = 4\sqrt{2}`$

</details>

**Exercice 10.** Développer et réduire :<br>
a) $`(3x - 2)^2`$  b) $`(2x + 5)(2x - 5)`$  c) $`(x + 1)^2 - (x - 1)^2`$

<details>
<summary>✅ Voir la correction</summary>

a) $`9x^2 - 12x + 4`$<br>
b) $`4x^2 - 25`$<br>
c) $`(x^2 + 2x + 1) - (x^2 - 2x + 1) = 4x`$ ⚠️ parenthèses obligatoires !

</details>

**Exercice 11.** Factoriser : a) $`x^2 - 25`$  b) $`4x^2 + 12x + 9`$  c) $`x^2 - 10x + 25`$

<details>
<summary>✅ Voir la correction</summary>

a) $`(x - 5)(x + 5)`$ b) $`(2x + 3)^2`$ c) $`(x - 5)^2`$

</details>

**Exercice 12.** Un triangle a pour côtés $`DE = 7`$, $`EF = 24`$, $`DF = 25`$. Est-il rectangle ? Et un triangle de côtés $`4`$, $`6`$ et $`7`$ ?

<details>
<summary>✅ Voir la correction</summary>

- Plus grand côté $`DF`$ : $`DF^2 = 625`$ et $`DE^2 + EF^2 = 49 + 576 = 625`$. Égalité → rectangle en $`E`$ (réciproque de Pythagore).
- $`7^2 = 49`$ et $`4^2 + 6^2 = 16 + 36 = 52`$. $`49 \neq 52`$ → **pas** rectangle.

</details>

---

### 🔴 Niveau difficile

**Exercice 13.** Résoudre dans $`\mathbb{R}`$ : $`\dfrac{x}{3} - \dfrac{1}{2} = \dfrac{2x + 1}{4}`$

<details>
<summary>✅ Voir la correction</summary>

On multiplie tout par 12 (dénominateur commun) :<br>
$`4x - 6 = 3(2x + 1) \Rightarrow 4x - 6 = 6x + 3 \Rightarrow -2x = 9 \Rightarrow x = -\dfrac{9}{2}`$ → $`S = \left\{-\dfrac{9}{2}\right\}`$

</details>

**Exercice 14.** En factorisant, résoudre dans $`\mathbb{R}`$ :<br>
a) $`x^2 - 16 = 0`$  b) $`(x + 1)^2 - 9 = 0`$  c) $`(2x + 1)^2 = (x + 3)^2`$

<details>
<summary>✅ Voir la correction</summary>

a) $`(x - 4)(x + 4) = 0`$ → $`S = \{-4 ; 4\}`$<br>
b) $`(x + 1)^2 - 3^2 = (x + 1 - 3)(x + 1 + 3) = (x - 2)(x + 4) = 0`$ → $`S = \{-4 ; 2\}`$<br>
c) $`(2x + 1)^2 - (x + 3)^2 = 0`$<br>
$`\big[(2x + 1) - (x + 3)\big]\big[(2x + 1) + (x + 3)\big] = 0`$<br>
$`(x - 2)(3x + 4) = 0`$ → $`S = \left\{-\dfrac{4}{3} ; 2\right\}`$

</details>

**Exercice 15.** Calculer et donner le résultat sous forme d'une fraction ou en écriture scientifique :
```math
A = \frac{2^5 \times 2^{-3}}{2^4} \qquad B = \frac{3 \times 10^4 \times 8 \times 10^{-2}}{6 \times 10^{-3}}
```

<details>
<summary>✅ Voir la correction</summary>

$`A = \dfrac{2^{2}}{2^4} = 2^{-2} = \dfrac{1}{4}`$<br>
$`B = \dfrac{24 \times 10^{2}}{6 \times 10^{-3}} = 4 \times 10^{2-(-3)} = 4 \times 10^{5}`$

</details>

**Exercice 16.** Développer et réduire : a) $`\left(\sqrt{3} + 1\right)^2`$  b) $`\left(\sqrt{5} - 2\right)\left(\sqrt{5} + 2\right)`$

<details>
<summary>✅ Voir la correction</summary>

a) $`\left(\sqrt{3}\right)^2 + 2 \times \sqrt{3} \times 1 + 1^2 = 3 + 2\sqrt{3} + 1 = 4 + 2\sqrt{3}`$<br>
b) $`\left(\sqrt{5}\right)^2 - 2^2 = 5 - 4 = 1`$

</details>

**Exercice 17.** Le triangle $`ABC`$ est rectangle en $`A`$. On sait que $`AB = x`$, $`AC = 4`$ et $`BC = x + 2`$. Déterminer $`x`$.

<details>
<summary>✅ Voir la correction</summary>

Pythagore : $`BC^2 = AB^2 + AC^2`$<br>
$`(x + 2)^2 = x^2 + 16`$<br>
$`x^2 + 4x + 4 = x^2 + 16`$<br>
$`4x = 12 \Rightarrow x = 3`$<br>
Vérification : côtés $`3`$, $`4`$, $`5`$ ✅

</details>

**Exercice 18.** Si on augmente de 3 cm le côté d'un carré, son aire augmente de 45 cm². Quel est le côté du carré de départ ?

<details>
<summary>✅ Voir la correction</summary>

Soit $`x`$ le côté de départ. $`(x + 3)^2 - x^2 = 45`$<br>
$`x^2 + 6x + 9 - x^2 = 45 \Rightarrow 6x = 36 \Rightarrow x = 6`$<br>
Le carré de départ a un côté de **6 cm** (vérif : $`81 - 36 = 45`$ ✅).

</details>

**Exercice 19.** Vrai ou faux ? Justifier.<br>
a) Tout nombre décimal est rationnel.<br>
b) $`\dfrac{22}{7} = \pi`$<br>
c) $`\sqrt{9 + 16} = 7`$<br>
d) $`-\dfrac{12}{3} \in \mathbb{Z}`$

<details>
<summary>✅ Voir la correction</summary>

a) **Vrai** : $`\dfrac{a}{10^n}`$ est une fraction ($`\mathbb{D} \subset \mathbb{Q}`$).<br>
b) **Faux** : $`\dfrac{22}{7}`$ est rationnel, $`\pi`$ ne l'est pas ($`\dfrac{22}{7}`$ n'est qu'une valeur approchée).<br>
c) **Faux** : $`\sqrt{25} = 5`$.<br>
d) **Vrai** : $`-\dfrac{12}{3} = -4 \in \mathbb{Z}`$.

</details>

---

## Annexe — Corrigé de la fiche (séries 13 à 16)

### Série 13
1. $`x + 5 = -4 \Rightarrow x = -9`$  ·  $`-4x = 14 \Rightarrow x = -\dfrac{7}{2}`$  ·  $`6x + 3 = -15 \Rightarrow 6x = -18 \Rightarrow x = -3`$
2. $`x^2 = 4 \Rightarrow S = \{-2 ; 2\}`$
3. $`(x - 5)(x + 1) = 0 \Rightarrow S = \{-1 ; 5\}`$

### Série 14
1. $`-11x + 3 = 0 \Rightarrow x = \dfrac{3}{11}`$  ·  $`\dfrac{-x}{5} = 7 \Rightarrow x = -35`$  ·  $`13x - 4 = 7x + 11 \Rightarrow 6x = 15 \Rightarrow x = \dfrac{5}{2}`$
2. $`x^2 = 64 \Rightarrow S = \{-8 ; 8\}`$
3. $`(5x + 10)(2x - 6) = 0 \Rightarrow S = \{-2 ; 3\}`$

### Série 15
1. $`-6x + 3 = -2x - 5 \Rightarrow -4x = -8 \Rightarrow x = 2`$  ·  $`\dfrac{x}{4} = -\dfrac{3}{7} \Rightarrow x = -\dfrac{12}{7}`$  ·  $`9 - (2x + 1) = 4x + 3 \Rightarrow 8 - 2x = 4x + 3 \Rightarrow x = \dfrac{5}{6}`$
2. $`x^2 = -9`$ : un carré est positif → $`S = \varnothing`$
3. $`2x(3x + 1) = 0 \Rightarrow S = \left\{-\dfrac{1}{3} ; 0\right\}`$

### Série 16
1. $`8x = 12x + 4 \Rightarrow -4x = 4 \Rightarrow x = -1`$  ·  $`\dfrac{2}{3}x = \dfrac{5}{7} \Rightarrow x = \dfrac{15}{14}`$  ·  $`3(2x - 1) = 5 - 2x \Rightarrow 6x - 3 = 5 - 2x \Rightarrow 8x = 8 \Rightarrow x = 1`$
2. $`x^2 = 3 \Rightarrow S = \{-\sqrt{3} ; \sqrt{3}\}`$
3. $`x(5x + 2)(7x - 2) = 0 \Rightarrow S = \left\{-\dfrac{2}{5} ; 0 ; \dfrac{2}{7}\right\}`$

### Pour les plus rapides
1. **Ski :** soit $`n`$ le nombre de séances. $`6{,}80n = 35 + 4{,}30n \Rightarrow 2{,}50n = 35 \Rightarrow n = 14`$. Les tarifs sont équivalents pour **14 séances**.
2. **Elsa et Nawel :** $`4(x + 5) = 5(x + 8) \Rightarrow 4x + 20 = 5x + 40 \Rightarrow x = -20`$. Le nombre choisi est **−20**.
3. **Théâtre :** élève = $`x`$, adulte = $`x + 5`$. $`44x + 6(x + 5) = 1030 \Rightarrow 50x + 30 = 1030 \Rightarrow x = 20`$. Le tarif réduit est de **20 €** (adulte : 25 €). Vérif : $`44 \times 20 + 6 \times 25 = 880 + 150 = 1030`$ ✅

---

## ✅ Check-list avant le DS

- [ ] Je sais résoudre une équation du 1er degré (sans me tromper avec le « − » devant une parenthèse)
- [ ] Je n'oublie pas la solution négative de $`x^2 = a`$, et je sais que $`x^2 = -9`$ n'a pas de solution
- [ ] Je connais la règle du produit nul
- [ ] Je connais $`\mathbb{N} \subset \mathbb{Z} \subset \mathbb{D} \subset \mathbb{Q} \subset \mathbb{R}`$ avec des exemples
- [ ] Je maîtrise les 5 règles des puissances et l'écriture scientifique
- [ ] Je sais simplifier $`\sqrt{50}`$ et que $`\sqrt{a + b} \neq \sqrt{a} + \sqrt{b}`$
- [ ] Je sais utiliser Pythagore **et** sa réciproque (rédaction !)
- [ ] Je connais les 3 identités remarquables par cœur, dans les deux sens
- [ ] 
