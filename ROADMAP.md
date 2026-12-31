# UnderTheHood — Roadmap & Learning Progress

## 1. Objectif du projet

UnderTheHood est un laboratoire personnel d'apprentissage en ingénierie système.

L'objectif est de comprendre le fonctionnement interne des ordinateurs, des logiciels et des systèmes d'exploitation, en partant des fondations jusqu'à des sujets avancés :

- Architecture des ordinateurs et fonctionnement du processeur.
- Programmation système en C et C++.
- Gestion de la mémoire.
- Assembleur x86-64.
- Fonctionnement interne des systèmes d'exploitation.
- Windows Internals et Linux.
- Reverse engineering et analyse de binaires.
- Réseaux et cybersécurité.
- Programmation embarquée et développement bas niveau.
- Kernel development.

La priorité est la compréhension réelle des mécanismes, pas simplement la capacité à reproduire du code.

## 2. Méthode d'apprentissage

Chaque sujet doit être abordé selon cette progression :

1. Comprendre le concept et son utilité.
2. Étudier son fonctionnement interne.
3. Observer des exemples concrets.
4. Réaliser des exercices progressifs.
5. Vérifier les acquis avec des exercices sans aide.
6. Produire une fiche de synthèse.
7. Réaliser un petit projet pratique lorsque cela est pertinent.

Les exercices doivent être progressifs et ne pas donner directement la solution avant que le raisonnement ait été tenté.

## 3. Progression réalisée

### Module 01 — Fondamentaux de l'informatique

**Statut : notions introduites**

- [x] Comprendre le rôle du processeur (CPU).
- [x] Comprendre le rôle de la RAM.
- [x] Comprendre la relation entre CPU, RAM et registres.
- [x] Comprendre le rôle d'un moteur JavaScript.
- [x] Comprendre le principe de compilation et d'exécution.
- [x] Première introduction à V8, Ignition et TurboFan.

### Module 02 — Architecture x86-64 et registres

**Statut : bases étudiées, consolidation nécessaire**

- [x] Comprendre la notion de registre.
- [x] Identifier les registres RAX, RBX, RCX, RDX, RSI, RDI.
- [x] Comprendre RSP et RBP.
- [x] Comprendre les sous-registres RAX, EAX, AX, AH et AL.
- [x] Comprendre l'effet d'une écriture dans EAX sur RAX.
- [x] Comprendre les instructions MOV, ADD et SUB.
- [x] Comprendre les différences entre valeurs et adresses.
- [x] Première introduction à l'hexadécimal.

### Module 03 — Mémoire et adressage

**Statut : bases étudiées, consolidation nécessaire**

- [x] Comprendre la différence entre registre et mémoire.
- [x] Comprendre la notion d'adresse mémoire.
- [x] Comprendre la différence entre `mov rax, 2000` et `mov rax, [2000]`.
- [x] Comprendre l'adressage indirect.
- [x] Comprendre les lectures mémoire.
- [x] Comprendre les écritures mémoire.
- [x] Comprendre le remplacement d'une valeur en mémoire.

Exemples étudiés :

```asm
mov rax, 2000
mov rbx, [rax]
```

```asm
mov [rbp-16], rax
mov rbx, [rbp-16]
```

### Module 04 — Stack et gestion de la pile

**Statut : bases étudiées, consolidation nécessaire**

- [x] Comprendre le principe LIFO.
- [x] Comprendre le rôle de RSP.
- [x] Comprendre le fonctionnement de PUSH.
- [x] Comprendre le fonctionnement de POP.
- [x] Comprendre la diminution et l'augmentation de RSP.
- [x] Comprendre que PUSH sauvegarde une copie de la valeur.
- [x] Comprendre que POP récupère une valeur sans l'ajouter à RSP.
- [x] Comprendre que la pile grandit vers les adresses mémoire inférieures sur x86-64.

### Module 05 — RBP et Stack Frames

**Statut : en cours**

- [x] Comprendre le rôle de RBP.
- [x] Comprendre la différence entre RSP et RBP.
- [x] Comprendre `mov rbp, rsp`.
- [x] Comprendre la réservation d'espace avec `sub rsp, 16`.
- [x] Comprendre la restauration de RSP.
- [x] Comprendre les accès mémoire relatifs à RBP.
- [x] Lire une valeur avec `[rbp-8]`.
- [x] Écrire une valeur avec `[rbp-16]`.
- [ ] Maîtriser une stack frame complète.
- [ ] Comprendre plusieurs variables locales.
- [ ] Comprendre les sauvegardes et restaurations de registres.
- [ ] Comprendre le prologue et l'épilogue d'une fonction.
- [ ] Comprendre CALL et RET en pratique.

**Dernier point étudié :**

Lecture et écriture de valeurs en mémoire à partir de RBP, avec des exercices combinant RAX, RBX et des adresses relatives à RBP.

**Fiche de synthèse :** `assembly/x86-64/stack.md` — tracé d'une stack frame complète (prologue, corps, épilogue) et erreurs classiques.

---

## 4. Feuille de route — Suite du parcours

### Phase 1 — Consolider l'architecture et l'assembleur

**Prochaine phase de travail**

- Terminer les stack frames.
- Étudier les variables locales.
- Étudier les appels de fonctions.
- Comprendre CALL et RET.
- Comprendre les adresses de retour.
- Étudier les conventions d'appel x86-64.
- Comprendre les différences entre Windows x64 et System V AMD64.
- Comprendre les instructions de comparaison et les sauts conditionnels.
- Étudier les boucles et les branchements en assembleur.

**Objectif :** être capable de lire un petit programme assembleur et de suivre précisément les changements de registres et de mémoire.

### Phase 2 — Apprentissage du C

- Types primitifs.
- Variables et constantes.
- Conditions et boucles.
- Fonctions.
- Tableaux et chaînes de caractères.
- Pointeurs.
- Références et adresses.
- Structures.
- Allocation dynamique.
- Stack et heap.
- Gestion manuelle de la mémoire.
- Compilation et édition de liens.

**Projet pratique :** créer un analyseur de fichiers binaires en C.

### Phase 3 — C++ et programmation système

- Différences entre C et C++.
- Classes et objets.
- Constructeurs et destructeurs.
- RAII.
- Références et pointeurs.
- Smart pointers.
- Allocation et durée de vie des objets.
- Pile et tas.
- Templates.
- STL.
- Gestion des erreurs.
- Compilation, linking et bibliothèques.

**Projet pratique :** développer un outil d'analyse de mémoire et de fichiers.

### Phase 4 — Architecture avancée et fonctionnement du processeur

- ALU et unités d'exécution.
- Registres et caches CPU.
- Hiérarchie mémoire.
- Pipeline processeur.
- Branch prediction.
- Cache L1, L2 et L3.
- Mémoire virtuelle.
- Paging.
- Traduction des adresses.
- TLB.
- Interruptions et exceptions.

**Objectif :** comprendre comment le processeur exécute réellement les instructions et accède à la mémoire.

### Phase 5 — Operating Systems Internals

- Processus.
- Threads.
- Context switching.
- Scheduling.
- Mémoire virtuelle.
- Permissions mémoire.
- Syscalls.
- Gestion des fichiers.
- Bibliothèques dynamiques.
- DLL et mécanismes de chargement.
- Synchronisation.
- Mutex et sémaphores.

**Objectif :** comprendre comment un système d'exploitation gère les programmes et les ressources matérielles.

### Phase 6 — Windows Internals et Linux Internals

- Architecture Windows.
- User mode et kernel mode.
- Process Environment Block (PEB).
- Thread Environment Block (TEB).
- Portable Executable (PE).
- DLL loading.
- Windows API.
- Linux processes.
- `/proc`.
- ELF.
- System calls Linux.
- Permissions et gestion des ressources.

**Projet pratique :** développer un outil qui inspecte les processus de son propre système.

### Phase 7 — Reverse Engineering

- Architecture des exécutables.
- Désassemblage.
- Décompilation.
- Analyse statique.
- Analyse dynamique.
- Debugging.
- Breakpoints.
- Ghidra.
- GDB et WinDbg.
- Analyse des symboles.
- Analyse des appels de fonctions.
- Identification des structures de données.

**Projet pratique :** compiler un programme personnel en C++, puis analyser son exécutable avec Ghidra.

### Phase 8 — Réseaux et cybersécurité

- Modèle OSI et TCP/IP.
- Ethernet.
- ARP.
- IP.
- TCP et UDP.
- DNS.
- HTTP et HTTPS.
- Sockets.
- TLS.
- Analyse réseau avec Wireshark.
- Vulnérabilités mémoire.
- Buffer overflows.
- Stack canaries.
- ASLR.
- DEP/NX.
- Fuzzing.
- Sécurité des applications.

**Objectif :** comprendre les mécanismes techniques des vulnérabilités et les méthodes de protection.

Les exercices offensifs seront réalisés uniquement sur des programmes personnels, des environnements de laboratoire ou des systèmes pour lesquels une autorisation explicite existe.

### Phase 9 — Embedded Systems et IoT

- Architecture des microcontrôleurs.
- GPIO.
- Interruptions.
- UART.
- SPI.
- I²C.
- ADC et PWM.
- Gestion des ressources limitées.
- ESP32.
- FreeRTOS.
- MQTT.
- Communication entre microcontrôleurs et serveurs.

**Projet pratique :** développer un système de mesure connecté autour d'un ESP32.

### Phase 10 — Kernel Development

- Architecture d'un noyau.
- Boot process.
- Interruptions.
- Gestion mémoire.
- Gestion des processus.
- Drivers.
- Communication avec le matériel.
- Kernel modules.
- Développement d'un noyau minimal.

**Projet final :** développer un petit noyau expérimental en environnement virtuel.

---

## 5. Ressources et documentation

### C++ et programmation

| Ressource | Utilisation | Lien |
|---|---|---|
| LearnCpp | Cours principal de C++ | https://www.learncpp.com/ |
| cppreference | Documentation de référence C++ | https://en.cppreference.com/ |
| Beej's Guide to C | Comprendre C, pointeurs et mémoire | https://beej.us/guide/bgc/ |
| Compiler Explorer | Observer le code assembleur généré | https://godbolt.org/ |

### Architecture et assembleur

| Ressource | Utilisation | Lien |
|---|---|---|
| OpenSecurityTraining2 | Architecture et assembleur x86/x64 | https://ost2.fyi/ |
| Intel Software Developer Manuals | Documentation officielle des instructions x86 | https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html |
| AMD Developer Documentation | Documentation architecture AMD64 | https://www.amd.com/en/developer.html |
| Computerphile | Comprendre les concepts informatiques | https://www.youtube.com/@Computerphile |

### Systèmes d'exploitation

| Ressource | Utilisation | Lien |
|---|---|---|
| Microsoft Learn | Documentation Windows et Windows API | https://learn.microsoft.com/ |
| Linux man-pages | Documentation des appels système et fonctions Linux | https://man7.org/linux/man-pages/ |
| OSDev Wiki | Architecture et développement de systèmes d'exploitation | https://wiki.osdev.org/ |

### Reverse Engineering et debugging

| Ressource | Utilisation | Lien |
|---|---|---|
| Ghidra | Analyse et désassemblage de binaires | https://ghidra-sre.org/ |
| GDB | Debugging | https://www.sourceware.org/gdb/ |
| WinDbg | Debugging Windows | https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/ |
| Malware Unicorn | Exercices d'analyse et reverse engineering | https://malwareunicorn.org/ |

### Réseaux et cybersécurité

| Ressource | Utilisation | Lien |
|---|---|---|
| Wireshark | Analyse de paquets réseau | https://www.wireshark.org/ |
| Beej's Guide to Network Programming | Programmation réseau avec les sockets | https://beej.us/guide/bgnet/ |
| PortSwigger Web Security Academy | Sécurité web et laboratoires | https://portswigger.net/web-security |
| OWASP | Références de sécurité applicative | https://owasp.org/ |

### Embedded et IoT

| Ressource | Utilisation | Lien |
|---|---|---|
| ESP-IDF | Framework officiel ESP32 | https://docs.espressif.com/projects/esp-idf/en/stable/ |
| FreeRTOS | Systèmes temps réel | https://www.freertos.org/ |
| MQTT | Protocole de communication IoT | https://mqtt.org/ |

---

## 6. Organisation du dépôt

```text
UnderTheHood/
│
├── README.md
├── ROADMAP.md
├── LICENSE
├── .gitignore
│
├── foundations/
│   ├── computer-architecture/
│   ├── memory-management/
│   └── operating-systems/
│
├── programming/
│   ├── c/
│   └── cpp/
│
├── assembly/
│   └── x86-64/
│       ├── registers.md
│       ├── memory-addressing.md
│       ├── stack.md
│       └── calling-conventions.md
│
├── windows-internals/
│   ├── processes/
│   ├── threads/
│   ├── dll/
│   └── pe-format/
│
├── reverse-engineering/
│   ├── ghidra/
│   └── binary-analysis/
│
├── networking/
├── cybersecurity/
├── embedded/
├── kernel-development/
│
├── projects/
│
└── notes/
    ├── learning-log.md
    └── resources.md
```

## 7. Suivi de progression

Chaque module doit avoir son propre statut :

- `NOT STARTED` : pas encore commencé.
- `IN PROGRESS` : en cours d'apprentissage.
- `INTRODUCED` : notions découvertes, mais pas encore maîtrisées.
- `PRACTICED` : exercices réalisés.
- `CONSOLIDATED` : compréhension vérifiée par des exercices indépendants.
- `APPLIED` : notions utilisées dans un projet pratique.

Un module ne doit pas être marqué comme maîtrisé simplement parce que sa théorie a été expliquée.

## 8. Prochaine session

**Module actif : RBP, RSP et Stack Frames**

Prochaines notions :

1. Réaliser une stack frame complète.
2. Comprendre plusieurs variables locales.
3. Suivre leurs adresses mémoire.
4. Comprendre le prologue et l'épilogue.
5. Étudier CALL et RET.
6. Réaliser un exercice récapitulatif.

**Critère de validation :** être capable de suivre seul les modifications des registres, de la pile et des variables locales dans une fonction simple.

---

*Ce document doit être mis à jour au fil de l'apprentissage. Le dépôt GitHub constitue la référence principale pour suivre la progression du projet.*
