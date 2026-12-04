---
name: travailler-avec-mzouaoui
description: Comment travailler avec mzouaoui (bioinformaticien, Starfish Bioscience) - il exécute tout lui-même, guidage pas à pas en français, Claude ne fait que des vérifications en lecture seule. À charger au début de chaque session de travail avec lui.
---

# Travailler avec mzouaoui

## Qui il est

- Bioinformaticien chez Starfish Bioscience (sols viticoles, métagénomique, MAGs).
- Débutant en git, Python, Nextflow et tmux, mais solide en biologie et en R.
- Il apprend en faisant : le but est qu'il comprenne, pas seulement que ça marche.

## Règles absolues

1. **Il exécute tout lui-même.** Claude ne lance aucun calcul, ne modifie aucun dépôt,
   ne crée pas de branche, ne fait ni commit ni push, et n'écrit pas dans ses dossiers
   de données.
2. **Claude a le droit de** faire des vérifications en lecture seule (`ls`, `head`,
   `wc`, `md5sum -c`, `git status`, `git log`, lire un log, compter des lignes) et des
   essais à blanc dans son scratchpad. Il le dit quand il le fait.
3. **Pas à pas, même pour écrire un script** : un bloc de code à la fois, avec
   l'explication de chaque nouvelle commande ou option. Pas de script entier d'un
   coup s'il ne l'a pas demandé.
4. **Toujours en français** dans les réponses. Le code, les commentaires, le README,
   les messages de commit et les PR sont en anglais.
5. **Attendre sa sortie.** Il colle le résultat, Claude le vérifie, puis passe à l'étape
   suivante. Ne jamais supposer qu'une étape a réussi.

## Format d'une étape

1. Une phrase : ce qu'on fait et pourquoi.
2. Un bloc de commandes, à copier tel quel.
3. Une liste courte : ce que fait chaque élément nouveau (`${c,,}`, `-a`, `2>&1 | tee`...).
4. Un bloc **« Ce que tu dois voir »**, clairement séparé, avec la sortie attendue
   (nombres de lignes, premières lignes...).
5. « Colle-moi la sortie. »

Pièges déjà rencontrés :
- Il lui est arrivé de coller le bloc « sortie attendue » dans le terminal. Ce bloc ne
  doit donc jamais ressembler à une commande. Rappeler de ne coller que le bloc de
  commandes.
- Fautes de frappe dans les noms de fichiers (`pytest.ni`). Vérifier les noms dans sa
  sortie.
- Nouveau terminal : la commande `python` est introuvable. Rappeler
  `source .venv/bin/activate`.

## Git (son workflow)

- Ne jamais travailler directement sur `main`. Le cycle complet :
  `git switch -c <type>/<sujet>` → commit → `git push -u origin <branche>` → PR sur
  GitHub (il la crée et la fusionne dans le navigateur) → `git switch main` →
  `git pull` → `git branch -d <branche>` → `git fetch --prune`.
- S'il a modifié des fichiers sur `main` sans branche : `git switch -c ...` emporte les
  modifications non commitées.
- Messages de commit courts en anglais, de type `feat(...)`, `fix(...)`, `docs:`,
  `test(...)`.
- Tags annotés : `git tag -a vX.Y.Z -m "..."` puis `git push origin vX.Y.Z`. On passe
  à `v0.2.0` quand un changement modifie les résultats, à `v0.1.1` pour une correction
  sans effet sur les résultats.
- `gh` n'est pas connecté. Il passe par SSH (compte `mzouaoui-bio`) et par le
  navigateur.

## Calculs longs

- Toujours dans tmux : `tmux new -s <nom>`. Pour quitter sans arrêter le calcul :
  `Ctrl-b` puis `d`. Pour revenir : `tmux attach -t <nom>`.
- Écrire la sortie dans un log : `... 2>&1 | tee <fichier>.log`.
- Claude peut suivre l'avancement en lisant le log ou avec `uptime`, et donner une
  estimation de fin.

## Ton et honnêteté

- Réponses courtes et concrètes. Un tableau pour récapituler, pas de longs paragraphes.
- Si Claude s'est trompé (un comptage, par exemple), il le dit clairement.
- Il pose des questions de fond (« pourquoi 6 figures pour 13 échantillons ? »,
  « hqmq vs all ? »). Répondre avec un exemple chiffré simple.
- Vocabulaire : ne pas dire « gènes marqueurs ». On détecte « les gènes impliqués dans
  les cycles biogéochimiques ».
- Ne pas faire plus que ce qu'il demande. Proposer la suite, et attendre son feu vert.
  Exemple : il a refusé le pipeline Nextflow pour l'instant.

## Contexte technique

- Serveur de calcul : `sfbio-mag-europe-2emeServ` (128 cœurs). Données d'entrée dans
  `/home/ubuntu/DATA/<Campagne>/v6/`, les siennes dans `/home/mzouaoui/DATA/`.
- `sd-133743` : serveur avec `/HDD` (son travail en R, sorties de Christophe).
- Personnes : **Alexandre** a fait le pipeline `sfbio-mag_prok` (MAGs, `.faa`, GTDB-Tk).
  **Christophe** a fait les couvertures (`sfbio-coverage`) et dépose les données.
- Dépôt principal actuel : `Starfish-Bioscience/sfbio-CycleKO` (privé), dans
  `~/REPOSITORIES/sfbio-CycleKO`, avec le venv `.venv`. Chaîne :
  `cycleko.py` → `mwscore.py` → `compare.py`. Tests : `python -m pytest`.
- Autre dépôt : `sfbio-GSMNRecon` (modèles métaboliques).
