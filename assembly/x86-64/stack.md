# Stack & Stack Frames (x86-64)

Fiche de synthèse — Modules 04 et 05.

## 1. La pile

- La pile (stack) est une zone mémoire gérée selon le principe **LIFO** (Last In, First Out).
- Sur x86-64, elle grandit vers les **adresses inférieures**.
- **RSP** pointe toujours au sommet (dernier élément poussé).
- **PUSH valeur** : `RSP = RSP - 8`, puis écrit la valeur à `[RSP]`. Sauvegarde une **copie** de la valeur.
- **POP dest** : `dest = [RSP]`, puis `RSP = RSP + 8`.

## 2. RSP vs RBP

- **RSP** : pointeur mobile du sommet de pile.
- **RBP** : base pointer — le point fixe de la frame d'une fonction. Il ne change pas pendant le corps de la fonction.

## 3. Anatomie d'une stack frame

```asm
; ---- Prologue : construire la frame
push rbp            ; sauvegarde l'ancien RBP (RSP -= 8, [RSP] = rbp)
mov  rbp, rsp       ; RBP = plancher de la frame

sub  rsp, N         ; réserve N octets pour les variables locales

; ---- Corps : accès aux variables locales via RBP
mov  qword [rbp-8],  42    ; écrit 42 à l'adresse RBP-8
mov  rax, [rbp-8]          ; lit la valeur → RAX = 42

; ---- Épilogue : démanteler la frame
mov  rsp, rbp       ; libère les variables locales
pop  rbp            ; restaure l'ancien RBP (RBP = [RSP], RSP += 8)
```

**Contrat** : à la fin de la fonction, RSP et RBP sont exactement les mêmes qu'à l'entrée. Le seul effet qui survit est le résultat, typiquement dans RAX.

## 4. Variables locales et adressage

- Une variable locale vit à une adresse **négative** relative à RBP, toujours calculée depuis RBP — jamais depuis RSP.
- `[rbp-8]` = l'adresse `valeur de RBP - 8`. C'est un calcul d'adresse, pas une soustraction de valeur.
- Taille des accès :
  - `byte` = 1 octet
  - `dword` = 4 octets
  - `qword` = 8 octets (taille d'un registre 64 bits)
- Une variable `qword` occupe 8 octets contigus : `[rbp-8]` couvre `rbp-8` à `rbp-1`, la suivante se place à `[rbp-16]`, etc.
- Écrire deux variables à la même adresse = la deuxième écrase la première.

## 5. Trace de référence

```asm
; Départ : RSP = 0x1000 (4096), RBP = 0x0A00 (2560)
push rbp              ; RSP=4088, mém[4088]=2560
mov  rbp, rsp         ; RBP=4088
sub  rsp, 16          ; RSP=4072
mov  qword [rbp-8], 42 ; mém[4080]=42   (adresse = 4088-8)
mov  rax, [rbp-8]     ; RAX=42
mov  rsp, rbp         ; RSP=4088
pop  rbp              ; RBP=2560, RSP=4096
```

État final : RSP = 4096, RBP = 2560, RAX = 42. La pile est rendue intacte.

## 6. Erreurs classiques

| Erreur | En réalité |
|---|---|
| `[rbp-8]` calculé depuis RSP | L'adresse se calcule **toujours** depuis RBP |
| PUSH soustrait 4 | Sur x86-64 : **8** octets (64 bits) |
| RBP bouge pendant la fonction | RBP reste figé jusqu'à l'épilogue |
| `mov rsp, rbp` soustrait quelque chose | L'opération est une copie pure |
| Écrire en mémoire déplace RSP | Seules `push`/`pop`/`sub rsp`/`add rsp`/`mov rsp` modifient RSP |
| Confondre valeur et adresse | 42 est un contenu ; RBP-8 est un endroit |
