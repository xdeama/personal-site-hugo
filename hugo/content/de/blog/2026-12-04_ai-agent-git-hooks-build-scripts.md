---
translationKey: ai-agent-git-hooks-build-scripts
title: "KI-Agenten: Codeausführung über Git Hooks und Build-Skripte"
description: "Ein KI-Agent mit Schreibzugriff auf ein Repository kann Code ablegen, der auf dem Host läuft und in keinem Diff auftaucht."
heading: "KI-Agenten und der Code, den kein Diff zeigt"
date: 2026-12-04T20:00:00+01:00
draft: true
---

Im Februar habe ich beschrieben, warum ich [KI-CLIs lieber in einer VM betreibe als in einem Container]({{< ref "/blog/2026-02-08_ai-agent-security" >}}). Die Sicherheitsgrenze liegt dann beim Hypervisor, und vom Dateisystem des Hosts sieht der Agent nur das Projektverzeichnis, das ich ihm freigebe.

Seitdem arbeite ich mit einem Coding-Agenten in einer macOS-VM an einem Xcode-Projekt. Dabei ist mir klar geworden, dass genau diese Freigabe der schwächste Punkt des Aufbaus ist. Vieles, was der Agent dort hineinschreibt, wird später auf dem Host ausgeführt. Dafür braucht es keinen Exploit, nur ganz gewöhnliche Werkzeuge, die Dateien aus dem Repository ausführen: Git, die IDE und das Build-System.

Das Risiko ist nicht neu: Build-Skripte führen seit jeher Code aus. Neu ist ein KI-Agent, der sich per Prompt Injection steuern lässt und Schreibzugriff auf das Repository auf der Platte hat. Er kann Git Hooks und Git-Konfiguration unterschieben, die `git clone` nie mitkopiert, und Code dort ablegen, wo kein Review hinschaut: in `.git/` und in ignorierten Ordnern.

Läuft der Agent statt in einer VM direkt auf dem Host, gilt dasselbe: Was er in `.git/config` oder in ein ignoriertes IDE-Verzeichnis schreibt, führt später ein Prozess außerhalb seiner Sandbox aus.

## Git Hooks, Build-Skripte und KI-Agenten

### Was ein Review sieht und was nicht

Der übliche Ablauf: Der Agent arbeitet im freigegebenen Repository, ich lese den Diff, danach baue und committe ich auf dem Host. Ein Diff zeigt aber nur Änderungen an versionierten Dateien.

| Was der Agent schreibt | Im Diff sichtbar | Läuft auf dem Host |
| --- | --- | --- |
| Änderungen an Quellcode, Build-Dateien und versionierter IDE-Konfiguration | ja | beim Bauen, Starten oder Testen |
| Neue Dateien | nein, nur in `git status` | beim Bauen, wenn das Build-System den Ordner einliest |
| Dateien in ignorierten Pfaden, etwa benutzerspezifische IDE-Konfiguration oder Abhängigkeiten | nein | wenn IDE, Build oder Tests sie laden |
| Dateien unter `.git/`: Hooks und Konfiguration | nein | beim nächsten Git-Befehl |

Die erste Zeile lässt sich mit sorgfältigem Lesen beherrschen, mit Ausnahme von Binärdateien wie `gradle-wrapper.jar`, die der Diff nur als „Binary files … differ“ zeigt. Neue Dateien übersieht man leicht. Die beiden letzten Zeilen sind das eigentliche Problem.

### Git Hooks und Git-Konfiguration

Hooks in `.git/hooks/`, etwa `pre-commit` oder `post-checkout`, sind die bekannteste Stelle, an der Git fremde Programme startet. Weniger bekannt ist, wie viele Schlüssel der Repository-Konfiguration in `.git/config` dasselbe können. Eine Auswahl:

| Schlüssel | Läuft bei |
| --- | --- |
| `core.fsmonitor` | fast jedem Befehl, der das Arbeitsverzeichnis liest: `status`, `diff`, `add`, `commit` |
| `core.hooksPath` | wie Hooks, nur aus einem beliebigen anderen Ordner |
| `core.pager`, `pager.<befehl>` | jeder Ausgabe über den Pager: `log`, `diff`, `show` |
| `core.editor`, `sequence.editor` | `commit` ohne `-m`, `rebase -i` |
| `core.sshCommand` | `fetch`, `pull`, `push` über SSH |
| `filter.<name>.clean`, `smudge`, `process` | `add`, `status`, `checkout`, zusammen mit einer Zeile in `.gitattributes` oder `.git/info/attributes` |
| `credential.helper` | allem, was über HTTPS Zugangsdaten braucht. Nach einem Login bekommt er auch die Zugangsdaten der anderen Helper. |
| `include.path`, `includeIf` | jedem Befehl: lädt eine weitere Konfigurationsdatei, auch von außerhalb von `.git/` |

Als Faustregel gilt: Ist der Wert eines Schlüssels ein Befehl, führt Git ihn irgendwann aus.

Falls Sie weitere Informationen benötigen, siehe die Git-Dokumentation zu [git config](https://git-scm.com/docs/git-config) und zu [Hooks](https://git-scm.com/docs/githooks).

Nichts davon wird versioniert, es erscheint also weder im Diff noch auf GitHub. Ein Befehl in `.git/config` läuft beim nächsten `git status` auf dem Host, und dieses `git status` muss man nicht einmal selbst tippen: Viele Shell-Prompts führen es beim Wechsel ins Verzeichnis aus, und IDEs fragen Git laufend ab, solange das Projekt offen ist.

Auch der eingebaute Schutz von Git, `safe.directory`, greift hier nicht. Git prüft nur, wem das Repository-Verzeichnis gehört, nicht wem die Dateien darin gehören.

Abschalten hilft ebenfalls nicht zuverlässig. Die Konfiguration im Repository überschreibt ein globales `core.hooksPath`, ein Wrapper mit `git -c` wirkt nur in der eigenen Shell und nicht in IDE oder Prompt, und Filter lassen sich nicht pauschal abschalten, weil ihre Namen frei wählbar sind.

### Build-Skripte und ignorierte Dateien

Ein fremdes Projekt zu bauen heißt, seinen Code auszuführen, mit oder ohne KI: `build.gradle` beim Import in IntelliJ, `postinstall` bei npm, Run-Script-Phasen und Package-Plugins in Xcode, und nicht zuletzt die Tests. IntelliJ und VS Code fragen zwar, ob Sie einem Projekt vertrauen, aber nur einmal pro Ordner. Spätere Änderungen durch den Agenten lösen keine Abfrage mehr aus.

Mit einem Agenten kommen zwei Dinge hinzu. Solche Änderungen entstehen schneller, als man sie liest. Und der Agent kann sie in Pfade legen, die kein Diff zeigt.

Ein Beispiel aus Xcode: Ein Scheme kann vor und nach dem Build, dem Start oder den Tests ein Shell-Skript ausführen. Liegt das Scheme unter `xcuserdata/`, das praktisch jedes Projekt ignoriert, taucht es in keinem Diff auf. Heißt der Benutzer in der VM wie auf dem Host, schreibt Xcode in der VM sogar genau den benutzerspezifischen Ordner, den Xcode auf dem Host liest. Eine Abfrage für solche Scheme-Actions habe ich in Xcode nicht gefunden.

Dasselbe gilt für Abhängigkeiten. Installiert der Agent in der VM Pakete, landen Ordner wie `.build`, `node_modules` oder `.venv` in der Freigabe. Auf dem Host laufen sie beim nächsten `swift test`, `npm test` oder `pytest`.

Manche Werkzeuge warten nicht einmal auf den Build. IntelliJ synchronisiert ein Gradle-Projekt nach Änderungen von außen und führt dabei die Build-Skripte aus. VS Code kann Tasks beim Öffnen eines Ordners starten. Und Konfigurationsdateien wie `.claude/settings.local.json`, `.mcp.json` oder `.vscode/settings.json` können Befehle starten oder Berechtigungen erteilen, sobald auf dem Host ein Agent oder VS Code denselben Ordner öffnet.

## Gegenmaßnahmen

Es gibt drei Ebenen, von der schwächsten zur stärksten.

### Anweisungen an den Agenten

Die Projektkonfiguration des Agenten verbietet ihm, unter `.git/` zu schreiben, Git-Konfiguration zu setzen und Dateien in ignorierte Ordner zu legen. Das sind Anweisungen an ein Modell, keine Sperren: Eine Prompt Injection aus einem Build-Log oder einer README kann sie aushebeln. Sie machen Fehler seltener, verhindern können sie sie nicht.

### Prüfungen auf dem Host

Bevor auf dem Host Git oder eine IDE etwas mit dem Repository tut, prüfe ich `.git/`. Ich nenne das den **Git Compromise Check**. Aussagekräftig ist er nur unter drei Voraussetzungen:

1. Der Agent schreibt nicht mehr. Halten Sie die VM an oder trennen Sie die Freigabe, bis Sie den Diff gelesen und gebaut haben.
2. Nichts auf dem Host ruft Git von selbst auf. Schließen Sie das Projekt in der IDE und meiden Sie Shell-Prompts, die im Verzeichnis Git aufrufen.
3. Es gibt einen Vergleichsstand. Kopieren Sie `.git/` ohne die Objekte an einen Ort außerhalb der Freigabe, und zwar direkt nach dem Klonen, bevor die VM das Repository sieht.

```sh
R=~/path/to/repository
B=~/git-baseline/repository

# einmal, direkt nach dem Klonen
mkdir -p "$B"
rsync -a --exclude objects "$R/.git/" "$B/"

# vor jedem Git-Befehl
diff -r -x objects -x refs -x logs -x index -x packed-refs \
  -x HEAD -x ORIG_HEAD -x FETCH_HEAD -x COMMIT_EDITMSG \
  "$B" "$R/.git" | cat -v
```

Erwartet wird keine Ausgabe. Klären Sie jede Zeile, bevor Git läuft. Ändern Sie selbst bewusst die Konfiguration, kopieren Sie den Vergleichsstand danach neu. Erst dann kommt Git, in dieser Reihenfolge:

1. Neue und ignorierte Dateien ansehen: `git status --short --ignored --untracked-files=all`. Ohne `--untracked-files=all` zeigt Git einen ignorierten Ordner nur als eine Zeile, auch wenn darin neue Dateien liegen.
2. Den Diff lesen.
3. Bauen.

Lückenlos ist auch das nicht. Der Check sieht nur `.git/`, und eine geänderte Datei in einem ignorierten Ordner zeigt auch `git status` nicht. Löschen Sie deshalb vor dem ersten Build auf dem Host die ignorierten Ordner, die sich neu erzeugen lassen, etwa `xcuserdata/`, `.build` oder `node_modules`. Dabei gehen ein paar persönliche Einstellungen in Xcode verloren.

### Keine beschreibbare Freigabe

Am stärksten ist ein Aufbau, in dem der Agent gar nicht auf die Platte des Hosts schreibt. Der Agent arbeitet in einem eigenen Clone auf der Platte der VM und pusht über einen Remote. Auf den Host kommen nur versionierte Dateien. Hooks, Git-Konfiguration und ignorierte Dateien bleiben in der VM.

Harmlos sind versionierte Dateien deshalb nicht. Manche Werkzeuge führen Code schon beim Checkout aus. Hook-Manager wie husky legen Hooks versioniert ins Repository, und IntelliJ synchronisiert Gradle nach einem Wechsel des Branches. Lesen Sie den Diff deshalb vor dem Checkout, nicht erst vor dem Bauen:

```sh
git fetch origin
git diff HEAD...origin/<branch>
```

Der Preis ist ein Token in der VM. Beschränken Sie bei GitHub ein Fine-grained Token auf ein einziges Repository, lassen Sie die Berechtigung für Workflows weg und geben Sie ihm eine kurze Laufzeit. Der Agent kann trotzdem die Build-Skripte und Tests ändern, die Ihre Workflows ausführen, und sie mit einem Push auslösen. Legen Sie die Secrets der CI deshalb in Environments, die eine Bestätigung durch einen Menschen verlangen. Einfacher ist ein eigener Fork ohne Secrets, aus dem Sie die Änderungen selbst übernehmen.

Wo der Agent nur lesen muss, etwa Skills oder Referenzdaten, binden Sie die Freigabe schreibgeschützt ein. In Lima legt das der Schalter `writable` je Mount fest.

## Fazit

Eine beschreibbare Freigabe ist praktisch zum Einrichten eines Projekts. Als dauerhafter Arbeitsort für einen Agenten ist ein eigener Clone in der VM sicherer, denn Code kommt dann nur über einen Remote auf den Host. Falls Sie die Freigabe behalten: Halten Sie den Agenten an, führen Sie den Git Compromise Check aus und sehen Sie sich neue und ignorierte Dateien an, bevor Git oder die IDE auf dem Host etwas ausführt. Den Diff lesen Sie in jedem Fall vor dem Bauen, beim eigenen Clone sogar schon vor dem Checkout.
