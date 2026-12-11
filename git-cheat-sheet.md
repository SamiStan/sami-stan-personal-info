# Mein Git Cheat Sheet

## git clone
Kopiert ein Remote-Repository (z. B. von GitHub) auf meinen Computer.

    git clone https://github.com/SamiStan/sami-stan-personal-info.git

## git status
Zeigt, welche Dateien untracked, geändert oder gestaged sind und ob mein Branch vor oder hinter dem Remote ist.

    git status

## git add
Legt Änderungen in die Staging Area, damit sie beim nächsten Commit gespeichert werden.

    git add index.html

## git commit
Speichert die gestagten Änderungen als neuen Commit im lokalen Repository.

    git commit -m "Add personal information page"

## git log
Zeigt die Liste der bisherigen Commits (Autor, Datum, Nachricht).

    git log --oneline

## git push
Lädt meine lokalen Commits ins Remote-Repository auf GitHub hoch.

    git push

## git pull
Holt neue Commits vom Remote-Repository und übernimmt sie in meinen lokalen Branch.

    git pull
