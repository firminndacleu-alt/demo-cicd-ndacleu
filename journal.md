## TP 07

### Étapes 4 et 5 : durée et cache

| Run     | Heure | Durée      | Lien du run |
| ------- | ----- | ---------- | ----------- |
| prévu   | 14:04 | 5 à 10 min | —           |
| 1er run | 14:06 | 31 s       | https://github.com/firminndacleu-alt/demo-cicd-ndacleu/actions/runs/49546910108/attempts/1 |
| 2e run  | 14:09 | 26 s       | https://github.com/firminndacleu-alt/demo-cicd-ndacleu/actions/runs/49546910108/attempts/2 |

Log `setup-java` :

```text
1er run : maven cache is not found
2e run  : Cache hit for: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f
```

- Écart : j'avais prévu 5 à 10 min, le run a pris 31 s. J'ai surestimé le téléchargement des dépendances et le démarrage de la machine, vu que mon PC est plutôt lent et que j'ai quelques soucis de réseau.

### Étape 7 : `maven.compiler.release` à 25

- Prédiction (14:20) : les deux branches, `build (21)` et `build (25)`, compileront encore.
