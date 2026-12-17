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
- Cause du 2e run plus rapide : je pensais que le code était déjà compilé, mais Maven a recompilé. Ce sont les dépendances qui étaient déjà dans le cache, donc pas retéléchargées.

### Étape 7 : `maven.compiler.release` à 25

- Prédiction (14:20) : les deux branches, `build (21)` et `build (25)`, compileront encore.
- Écart : seule `build (25)` a compilé. Le JDK 21 ne connaît pas Java 25, il ne peut compiler que pour sa version ou une plus ancienne.

```text
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]
```

### Étape 10 : chemin d'artifact inexistant, sans `if-no-files-found: error`

- Prédiction (17/12, 13:33) : job vert, car sans cette ligne l'action affiche un simple avertissement (`warn`). Rien dans les artifacts, même pas un vide.
- Écart : aucun, `build (25)` est vert et le run n'a pas d'artifact.

```text
Warning: No files were found with the provided path: dossier-inexistant/demo-cicd-*.jar. No artifacts will be uploaded.
```

## TP 08

### Étape 7 : seuil JaCoCo à 80 % sur `Version`

- Prédiction (17/12, 13:58) : le build passe, juste au-dessus de 80 %, car `parse` et `compareTo` sont testées. Méthode qu'aucun test n'appelle : `nextPatch`.
- Écart : pari perdu, 0,75 au lieu de 0,80. `nextPatch` était bien oubliée, mais le refus des négatifs, la fin de `compareTo` et le refus des lettres dans `parse` n'étaient pas testés non plus, et ensemble ils pèsent plus que prévu.

```text
[WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.75, but expected minimum is 0.80
```

### Étape 12 : défaut attrapé par SpotBugs

- Diagnostic : SpotBugs reproche au code de comparer deux textes avec `==`, qui vérifie si c'est le même objet en mémoire et pas le même mot ; donc même si `HEALTH` vaut « down », la comparaison donnera faux et l'appli se dira en bonne santé alors qu'elle est en panne.

```text
[ERROR] Low: Comparison of String objects using == or != in org.sebsy.cicd.App.health(HttpExchange) [org.sebsy.cicd.App] At App.java:[line 38] ES_COMPARING_STRINGS_WITH_EQ
```

Run rouge : https://github.com/firminndacleu-alt/demo-cicd-ndacleu/actions/runs/50063658477

### Étape 18 : PR sous le seuil, fusion bloquée

```text
[WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.79, but expected minimum is 0.80
```

Zone de fusion de la PR https://github.com/firminndacleu-alt/demo-cicd-ndacleu/pull/5 :

```text
Some checks were not successful
2 failing, 2 successful checks
CI / build (21) (pull_request)  Failing after 16s  Required
CI / build (25) (pull_request)  Failing after 17s  Required
Merging is blocked due to failing merge requirements
```
