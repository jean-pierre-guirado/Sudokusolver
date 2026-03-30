# Sudoku Solver — Documentation complete

Solveur Sudoku intelligent avec propagation de contraintes, deductions avancees,
selection par bloc prioritaire, elagage par sommes partielles, et interface Streamlit.

---

## Installation

```bash
pip install -r requirements.txt
```

## Lancement

```bash
# Interface web
streamlit run app.py

# Test en ligne de commande (resout 3 grilles de test)
python solver.py
```

---

## 1. Le probleme

Le Sudoku est un probleme **NP-complet**. Pour une grille 9x9 avec k cases vides,
le nombre maximum de combinaisons possibles est :

```
9^k   (k = nombre de cases vides)

Exemple : grille facile avec 51 cases vides
9^51 = 4 638 397 686 588 101 979 280 258 069 312 ... (48 chiffres)
```

Un algorithme naif qui testerait toutes ces combinaisons mettrait des milliards d'annees.
Notre solveur resout la meme grille en 3 millisecondes grace a 5 optimisations.

---

## 2. Architecture du solveur

### Vue d'ensemble du pipeline

```
+-------------------------------------------------------------+
|                    GRILLE INITIALE                           |
+---------------------------+---------------------------------+
                            |
                            v
+-------------------------------------------------------------+
|              BOUCLE DE DEDUCTION  O(n^2)                     |
|                                                              |
|  +-----------+    +--------------+    +----------------+     |
|  |  Naked    |    |   Hidden     |    |    Naked       |     |
|  | singles   |--->|  singles     |--->|   pairs        |     |
|  |           |    |              |    |                |     |
|  | 1 candidat|    | Unique dans  |    | Paire partagee |     |
|  | = placer  |    | le groupe    |    | = eliminer     |     |
|  +-----------+    +--------------+    +----------------+     |
|                                                              |
|  <---- Repeter tant que ca progresse ---->                   |
+---------------------------+---------------------------------+
                            |
                            v
                      +-----------+   oui   +-----------+
                      |  Grille   |-------->| SOLUTION! |
                      | complete? |         +-----------+
                      +-----+-----+
                            | non
                            v
+-------------------------------------------------------------+
|               EXPLORATION  O(b^d)                            |
|                                                              |
|  1. Bloc prioritaire : le bloc 3x3 le plus rempli           |
|  2. MRV : la case avec le moins de candidats                |
|  3. Elagage sommes : candidat mathematiquement possible ?    |
|  4. Copier la grille, placer le candidat                    |
|  5. --> RELANCER toute la boucle de deduction               |
|  6. Si contradiction : backtrack, candidat suivant          |
+-------------------------------------------------------------+
```

### Les 5 optimisations

| # | Optimisation | Role | Complexite |
|---|---|---|---|
| 1 | Propagation en cascade | Quand on place un chiffre, eliminer ce chiffre des 20 cases liees. Si une case tombe a 1 candidat, la placer aussi, en cascade | O(n) par placement |
| 2 | Deductions (naked/hidden singles, naked pairs) | Resoudre des cases par logique pure, sans deviner | O(n^2) par passe |
| 3 | Selection bloc prioritaire + MRV | Deviner dans la zone la plus contrainte, sur la case avec le moins de choix | O(n) |
| 4 | Elagage par sommes partielles | Rejeter un candidat si la somme de la ligne/colonne ne peut pas atteindre 45 | O(1) par test |
| 5 | Backtracking avec copie de grille | Sauvegarder l'etat avant chaque devinette pour pouvoir revenir en arriere | O(n) par copie |

---

## 3. Le processus de deduction

La deduction est le coeur du solveur. Elle resout 80-90% des cases sans aucune
devinette. Voici les 3 techniques utilisees :

### Naked single : il ne reste qu'un choix

```
Case r4c7 : candidats = {4}
  -> Forcement 4, on le place.
  -> Declenche une propagation en cascade
```

Quand la propagation elimine des candidats et qu'une case tombe a un seul
candidat, c'est un naked single. La fonction eliminate() le detecte
automatiquement et appelle assign(), ce qui cree la cascade.

### Hidden single : ce chiffre ne peut aller qu'ici

```
Bloc 5 : le 7 est candidat dans les cases suivantes :
  r5c5 = {3, 7, 9}    <-- le 7 est ici
  r4c4 = {1, 3}       <-- pas de 7
  r4c6 = {1, 4}       <-- pas de 7
  r6c5 = {4, 6}       <-- pas de 7
  ... aucune autre case n'a le 7

  -> Le 7 DOIT aller en r5c5, meme si elle a d'autres candidats.
  -> On place r5c5 = 7
  -> Cascade de propagation
```

Le hidden single est plus puissant que le naked single car il exploite
l'information du groupe entier (les 27 groupes sont verifies : 9 lignes +
9 colonnes + 9 blocs).

### Naked pairs : ces deux chiffres sont reserves

```
Ligne 3 :
  r3c4 = {2, 8}    <-- naked pair
  r3c7 = {2, 8}    <-- naked pair (memes candidats)

  -> Le 2 et le 8 sont forcement dans ces 2 cases
  -> Eliminer 2 et 8 de TOUTES les autres cases de la ligne 3 :
     r3c1 : {1, 2, 5} -> {1, 5}      (2 retire)
     r3c3 : {2, 3, 8} -> {3}         (2 et 8 retires -> naked single !)
     r3c9 : {4, 8, 9} -> {4, 9}      (8 retire)

  -> r3c3 n'a plus qu'un candidat -> assign(r3c3, 3) -> cascade...
```

### La cascade de propagation

Un seul placement declenche un arbre entier de consequences :

```
assign(r1c3, 4)                         <-- placement initial
  |
  +-- eliminate(4) sur 20 peers
  |     |
  |     +-- r1c7 : {4,9} -> {9}        <-- naked single !
  |     |     |
  |     |     +-- assign(r1c7, 9)       <-- cascade niveau 2
  |     |           |
  |     |           +-- eliminate(9) sur 20 peers
  |     |           |     +-- ...       <-- cascade niveau 3
  |     |           |
  |     |           +-- hidden single detecte dans bloc 3
  |     |                 +-- assign(r2c9, 7)   <-- cascade continue
  |     |
  |     +-- r5c3 : {4,6} -> {6}        <-- naked single !
  |           |
  |           +-- assign(r5c3, 6)       <-- cascade niveau 2
  |                 +-- eliminate(6) sur 20 peers
  |                       +-- ...       <-- d'autres cascades
  |
  +-- La boucle _deduce() verifie les hidden singles et naked pairs
        +-- Si progression -> refaire un tour de boucle
```

C'est cette cascade qui fait 90% du travail. Sur la grille facile, UN SEUL
appel initial a _solve_recursive() (1 noeud) resout les 51 cases par cascade
pure, zero devinette.

### La boucle de deduction

```python
def _deduce(grid):
    changed = True
    while changed:                      # <-- repeter tant que ca progresse
        changed = False
        avant = grid.count_solved()

        # Passe 1 : naked singles
        for chaque case non resolue:
            if len(candidats) == 1:
                assign(case, candidat)  # -> cascade

        # Passe 2 : hidden singles
        hidden_singles(grid)

        # Passe 3 : naked pairs
        naked_pairs(grid)

        apres = grid.count_solved()
        if apres > avant:
            changed = True              # <-- refaire un tour

    return True  # (ou False si contradiction)
```

---

## 4. La profondeur et l'arbre de recherche

Quand la deduction ne suffit plus, le solveur doit **deviner**. Chaque devinette
augmente la profondeur de 1. La profondeur, c'est le nombre de devinettes
empilees en meme temps.

### Arbre de recherche (grille Expert)

```
Profondeur 0 :  Deduction initiale
                      |
                      | bloque, il faut deviner
                      v
Profondeur 1 :     [case r2c1]
                  candidats = {3, 7, 9}
                 /       |       \
               3         7        9
              /          |         \
Profondeur 2 :  [r4c3]  [r4c3]   [r4c3]
               {1, 5}   {2, 6}   {1, 4}
              /    \      |  \      |  \
             1      5    2    6    1    4
            /        \   |    |    |    |
Profondeur 3 :       [r6c5]  X    X   X    X
                    {2, 8}
                   /      \
                  2        8
                  |        |
                  X    Profondeur 4 : [r7c2]
                          {4, 6}
                         /      \
                        4        6
                        |        |
                        X    Profondeur 5 : deduction resout tout
                                  |
                                  v
                              SOLUTION !

Legende :
  [case]  = case choisie pour deviner (MRV dans le bloc prioritaire)
  {n, m}  = candidats possibles
  X       = contradiction detectee (case a 0 candidats apres propagation)
```

### Lecture de l'arbre

Chaque **noeud** est un appel a _solve_recursive(). A chaque noeud, le solveur :

1. Lance la boucle de deduction complete (naked singles, hidden singles, naked pairs)
2. Si la grille est resolue -> retourne la solution
3. Sinon, choisit la case la plus contrainte (bloc prioritaire + MRV)
4. Pour chaque candidat de cette case : copie la grille, place le candidat, et recurse

Chaque **arete** est une tentative (un candidat essaye).
Les **croix** (X) sont les branches mortes, la propagation a detecte une contradiction.

Le solveur parcourt cet arbre en **profondeur d'abord** (DFS) : il descend
une branche jusqu'au bout avant de remonter. Quand il rencontre une contradiction,
il **backtrack** (remonte au noeud parent) et essaie le candidat suivant.

### Parcours concret etape par etape

```
Etape 1 : Profondeur 0 -> deduction -> bloquee
Etape 2 : Profondeur 1 -> deviner r2c1 = 3 -> deduction -> bloquee
Etape 3 : Profondeur 2 -> deviner r4c3 = 1 -> deduction -> bloquee
Etape 4 : Profondeur 3 -> deviner r6c5 = 2 -> deduction -> CONTRADICTION
           -> backtrack a profondeur 3, essayer r6c5 = 8
Etape 5 : Profondeur 3 -> deviner r6c5 = 8 -> deduction -> bloquee
Etape 6 : Profondeur 4 -> deviner r7c2 = 4 -> deduction -> CONTRADICTION
           -> backtrack a profondeur 4, essayer r7c2 = 6
Etape 7 : Profondeur 4 -> deviner r7c2 = 6 -> deduction -> bloquee
Etape 8 : Profondeur 5 -> deduction complete -> SOLUTION !
```

A l'etape 8, la deduction en cascade resout TOUTES les cases restantes apres
la derniere devinette. Le chemin gagnant est : 3 -> 1 -> 8 -> 6 -> (deduction fait le reste).

### Ce que mesure chaque metrique

```
Profondeur max (max_depth) :
  Le nombre maximum de devinettes empilees simultanement.
  C'est le nombre de copies de grille en memoire au moment le plus profond.

  d = 0  -> aucune devinette necessaire (grille facile)
  d = 1  -> une seule devinette a suffi
  d = 12 -> 12 niveaux de recursion (grille tres dure)

Noeuds explores (nodes_explored) :
  Le nombre total de fois ou le solveur a lance une deduction complete.
  Chaque noeud = copie de grille + deduction + verification.

  1 noeud     -> resolu par deduction pure
  160 noeuds  -> exploration moderee (grille expert)
  500,000+    -> le solveur naif qui galere

Backtracks :
  Le nombre de candidats qui ont mene a une contradiction.
  Chaque backtrack = un candidat rejete + retour au noeud parent.

  0 backtracks   -> chaque devinette etait la bonne
  149 backtracks -> beaucoup de fausses pistes (mais resolu quand meme)

EBF effectif (Effective Branch Factor) :
  EBF = N^(1/d) ou N = noeuds explores, d = profondeur max.
  C'est le nombre moyen de tentatives par niveau.

  EBF = 1.0  -> parfait, aucune erreur
  EBF = 1.5  -> bon elagage, peu de branches mortes
  EBF = 2.0  -> 1 choix sur 2 etait mauvais
  EBF = 3.0+ -> mauvais, beaucoup d'exploration inutile
```

### Relation profondeur / complexite

```
Nombre maximum de noeuds dans l'arbre = b^d

  b = branchement moyen (nombre de candidats par devinette)
  d = profondeur max

Exemples :
  b=2, d=5   -> 2^5  = 32 noeuds maximum
  b=2, d=12  -> 2^12 = 4096 noeuds maximum
  b=9, d=51  -> 9^51 = 10^48 noeuds (sans optimisations)

En pratique, le solveur explore beaucoup moins que b^d car :
  - La propagation detecte les contradictions tot (coupe les branches)
  - Le MRV reduit b de 9 a ~2
  - Les deductions resolvent des cases sans augmenter d
```

---

## 5. Les classes de complexite

### Notation Big O

La notation O() mesure comment le temps d'execution grandit quand le probleme
grandit. Ce n'est pas "combien de secondes", c'est "si le probleme double,
combien de fois plus long ?"

```
O(1)      Constant    -> Toujours pareil, quelle que soit la taille
O(n)      Lineaire    -> Double si n double
O(n^2)    Quadratique -> x4 si n double
O(2^n)    Exponentiel -> Explose tres vite
```

### Complexite de chaque composant du solveur

```
Cell (structure de donnees)
  Acces a une case                               O(1)
  Verifier si resolue                            O(1)
  Ajouter/retirer un candidat (set)              O(1)

Grid (grille)
  get_peers() : 20 cases liees                   O(1)  (toujours 20)
  copy() : copie profonde                        O(81)
  is_complete() : toutes resolues ?              O(81)

CandidateManager (propagation)
  initialize() : candidats initiaux              O(81 x 20) = O(1620)
  eliminate() : retirer un candidat              O(1) + cascade
  assign() : placer + propager                   O(20) + cascade
  assign + cascade complete                      O(81) au pire

Deduction (1 passe complete)
  naked_singles : scan des 81 cases              O(81)
  hidden_singles : 27 groupes x 9 chiffres       O(27 x 9 x 9) = O(2187)
  naked_pairs : 27 groupes x paires             O(27 x 9^2) = O(2187)

_deduce (boucle complete)
  Repeter les 3 passes jusqu'a stabilisation     O(81 x 2187) pire cas
  En pratique                                    2-5 tours de boucle

_solve_recursive (le solveur complet)
  Pire cas theorique                             O(9^k) EXPONENTIEL
  Pratique (grille facile)                       1 noeud
  Pratique (grille expert Inkala)                160 noeuds
```

### Pourquoi c'est rapide malgre O(9^k)

```
                      Sans optimisations    Avec optimisations    Ratio
                      ------------------    ------------------    -----
Grille facile
  Cases vides         51                    51
  Arbre theorique     9^51                  1 noeud               / 10^48
  Temps               annees               3ms

Grille difficile
  Cases vides         64                    64
  Arbre theorique     9^64                  1 noeud               / 10^60
  Temps               eternite              4ms

Grille expert (Inkala 2006)
  Cases vides         60                    60
  Arbre theorique     9^60                  160 noeuds            / 10^55
  Profondeur          60                    12
  Branchement         9                     2.0
  EBF                 9.0                   1.53
  Temps               eternite              191ms
```

---

## 6. Comparaison avec les solveurs naifs

L'interface Streamlit inclut un comparatif avec deux solveurs naifs
pour montrer l'impact de chaque optimisation.

### Backtracking simple : O(9^k) avec elagage local

Verifie les contraintes (ligne + colonne + bloc) AVANT de placer un chiffre.
Prend la premiere case vide trouvee, sans MRV.
Pas de propagation, pas de deductions, pas d'elagage par sommes.
~27 verifications par tentative.

### Brute force : O(9^k x n^2) sans elagage

Place le chiffre D'ABORD, puis verifie TOUTE la grille APRES.
Scanne les 9 lignes + 9 colonnes + 9 blocs apres chaque placement.
~243 verifications par tentative au lieu de ~27.
Meme arbre de recherche que le backtracking, mais ~9x plus de travail par noeud.

### Resultats concrets

```
Grille facile (30 cases donnees, 51 vides) :

                       Optimise       Backtracking     Brute force
                       --------       ------------     -----------
Noeuds explores               1            4 209           4 209
Backtracks                     0            4 157          37 601
Verifications                111          334 653       2 877 452
Operations totales           111          338 861       2 915 104
Temps                        3ms             40ms           469ms

Ratios :
  Backtracking = 3 052x plus d'operations que le solveur optimise
  Brute force  = 26 262x plus d'operations que le solveur optimise


Grille difficile (17 cases donnees, 64 vides) :

                       Optimise       Backtracking     Brute force
                       --------       ------------     -----------
Noeuds explores               1         >500 000        >500 000
Backtracks                     0         >500 035        >500 035
Operations totales           117      >40 721 545     >40 721 545
Resultat                  Resolu         TIMEOUT          TIMEOUT

Le solveur optimise resout en 1 noeud ce que le backtracking naif
ne peut pas resoudre en 500 000 noeuds.
```

### Tableau des optimisations

```
Optimisation                   | Optimise | Backtracking | Brute force
-------------------------------|----------|--------------|------------
Propagation en cascade         |    oui   |     non      |    non
Naked/hidden singles + pairs   |    oui   |     non      |    non
MRV (case la plus contrainte)  |    oui   |     non      |    non
Selection bloc prioritaire     |    oui   |     non      |    non
Elagage par sommes partielles  |    oui   |     non      |    non
Verif locale avant placement   |    oui   |     oui      |    non
Pre-calcul des candidats       |    oui   |     non      |    non
```

---

## 7. Structure du code

### Fichiers

```
sudoku_solver/
|-- solver.py            # Solveur optimise (Cell, Grid, CandidateManager,
|                        #   BlockAnalyzer, Deduction, Solver, import CSV/SQL)
|-- solvers_compare.py   # Solveurs naifs (BacktrackingSolver, BruteForceSolver)
|-- app.py               # Interface Streamlit (grille, stats, comparatif)
|-- sample_grids.csv     # 6 grilles d'exemple
|-- requirements.txt     # Dependances (streamlit)
+-- README.md            # Ce fichier
```

### Classes de solver.py

```
Cell                     Brique de base : valeur + candidats + is_given
  |
Grid                     Grille 9x9 de Cell, avec get_peers(), copy()
  |
CandidateManager         Moteur de propagation : initialize, assign, eliminate
  |                      assign <-> eliminate (recursion mutuelle = cascade)
  |
BlockAnalyzer            Selection bloc prioritaire + elagage par sommes
  |
Deduction                Hidden singles + naked pairs
  |
Solver                   Orchestre tout : solve -> _deduce -> _select_cell -> backtrack
  |
SolveStats               Metriques : noeuds, profondeur, EBF, score de difficulte
```

### Le mecanisme cle : assign <-> eliminate

```python
assign(grid, r, c, val):
    cell.value = val
    cell.candidates = {}
    for chaque peer (20 cases) :
        eliminate(grid, peer, val)
            # retire val des candidats du peer
            # SI le peer n'a plus qu'1 candidat :
            #     -> appelle assign(peer, dernier_candidat)
            #     -> qui propage a son tour !
            #     -> CASCADE RECURSIVE
```

C'est cette recursion mutuelle assign <-> eliminate qui fait la puissance
du solveur. Un seul placement peut resoudre des dizaines de cases par effet
domino.

---

## 8. Import de grilles

### Format de saisie

81 caracteres, avec _ ou . ou 0 pour les cases vides :

```
53__7____6__195____98____6_8___6___34__8_3__17___2___6_6____28____419__5____8__79
```

### CSV

Fichier avec une colonne grid contenant 81 chiffres :

```csv
id,grid,difficulty,name
1,530070000600195000098000060...,easy,Ma grille
2,000000000000003085001020000...,hard,Grille difficile
```

Un fichier d'exemple est fourni : sample_grids.csv

### SQLite

Table puzzles avec les colonnes :

```sql
CREATE TABLE puzzles (
    id INTEGER PRIMARY KEY,
    grid TEXT NOT NULL,       -- 81 chiffres
    difficulty TEXT,          -- easy/medium/hard/expert
    name TEXT
);
```

L'app utilise SQLite (un fichier .db local, pas de serveur). Une base d'exemple
se cree automatiquement au premier lancement.

---

## 9. Utilisation en Python

```python
from solver import Solver

solver = Solver()
puzzle = "53__7____6__195____98____6_8___6___34__8_3__17___2___6_6____28____419__5____8__79"

result = solver.solve(puzzle)
if result:
    print(result)

    # Metriques de complexite
    c = solver.stats.complexity_summary()
    print(f"Difficulte    : {c['difficulty_label']} ({c['difficulty_score']}/100)")
    print(f"Noeuds        : {c['nodes_explored']}")
    print(f"Profondeur    : {c['max_depth']}")
    print(f"EBF           : {c['effective_branch_factor']}")
    print(f"Backtracks    : {c['backtracks']}")
    print(f"Temps         : {c['time_ms']}ms")
```

### Comparaison avec un solveur naif

```python
from solver import Solver
from solvers_compare import BacktrackingSolver

puzzle = "53__7____6__195____98____6_8___6___34__8_3__17___2___6_6____28____419__5____8__79"

# Solveur optimise
opt = Solver()
opt.solve(puzzle)
print(f"Optimise : {opt.stats.complexity_summary()['nodes_explored']} noeuds")

# Backtracking naif
bt = BacktrackingSolver()
bt.solve(puzzle)
print(f"Naif     : {bt.stats.summary()['nodes_explored']} noeuds")
print(f"Ratio    : {bt.stats.nodes_explored}x")
```

---

## 10. Score de difficulte

Le score (0-100) est calcule a partir de 5 facteurs :

```
Backtracks / 5                  (max 20 points)
Profondeur x 3                  (max 25 points)
Branchement moyen x 5           (max 20 points)
Ratio devinettes/deductions     (max 20 points)
Cases vides initiales           (max 15 points)

Trivial     < 5     Resolu par propagation pure
Facile      5-15    Quelques deductions avancees
Moyen       15-30   Deductions + backtracking leger
Difficile   30-50   Backtracking modere
Expert      50-75   Exploration lourde
Diabolique  75+     Quasi brute-force
```
