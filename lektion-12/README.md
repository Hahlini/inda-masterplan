# inda-masterplan


## Lektionsupplägg

### Info
- Johan gör en rättelse

### Diskussion (10 min)
- Vi vet att linjärsökning tillhör $O(n)$, men tillhör den $O(n^2)$? Varför / varför inte?
- Hur skiljer sig $O(f(n))$, $\Omega(f(n))$ och $Θ(f(n))$?
- Vi har en algoritm som vi vet tillhör $\Omega(n)$, men tillhör den $\Omega(n^2)$. Varför / varför inte?
- **(valfri, svår)** Vi ska analysera binärsökningens tidskomplexitet, både för bästa och sämst fallet. Vi vet att Big-O tidskomplexiteten i värsta fall är $O(log(n))$. Med värsta fallet menar vi fallet där elementet inte finns i vår lista.
    - Bästa fallet: Det första elementet vi kollar på är det vi söker
        - $\Omega(?)$: Det behövs som *minst* en sökning
        - $O(?)$: Det behövs som *mest* en sökning
    - Värsta fallet: Elementet vi söker finns inte i listan
        - $\Omega(?)$: Det behövs *minst* $log(n)$ steg för att säga att elementet vi söker inte finns i listan
        - $O(log(n))$: Det behövs *mest* $log(n)$ steg för att säga att elementet vi söker inte finns i listan

### Presentation av lösningar (15 min)
- `Running times`, `Largest n`, `Rate of growth` & `True or false` - 12.1, 12.2, 12.3
- `Counting a nested loop`, `Loop complexity` & `Big O` - 12.4, 12.5
- `Reverse`, `Tester` & `Insertion vs selection sort` - 12.6, 12.7, Testing

### Lektion (resteeen)

### PAUS

### Advent of Code 2026
