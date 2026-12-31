# Journal d'apprentissage

## 2026-12-31 — Module 05 : stack frame complète (4e séance)

- Découverte de la stack frame complète : prologue (`push rbp` / `mov rbp, rsp` / `sub rsp, N`), corps, épilogue (`mov rsp, rbp` / `pop rbp`).
- Trace de référence : RSP=0x1000, RBP=0x0A00 → frame à RBP=4088, variable `[rbp-8]` à l'adresse 4080, écartement du cadres au retour = pile rendue intacte.
- Exercice de vérification à deux variables locales (100 à `[rbp-8]`, 200 à `[rbp-16]`, somme dans RAX) : correction reçue et relue.
- Points à consolider :
  - `[rbp-8]` se calcule toujours depuis RBP, jamais depuis RSP.
  - RBP ne change pas pendant le corps de la fonction.
  - PUSH/SOUS-ENTREE : 8 octets (64 bits), pas 4.
  - `mov rsp, rbp` est une copie pure.
  - Écrire en mémoire ne modifie pas RSP.
- Statut : fiche de synthèse rédigée (`assembly/x86-64/stack.md`). La maîtrise « suivre seul une fonction » n'est pas encore validée — l'exercice de vérification a été fait avec la correction fournie, pas en autonomie complète.

### Prochaine session

- Plusieurs variables locales de tailles différentes, suivi de leurs adresses.
- Prologue et épilogue.
- CALL et RET.

## 2026-12-29 — Initialisation du dépôt

- Intégration du ROADMAP.md et de l'arborescence du dépôt.
