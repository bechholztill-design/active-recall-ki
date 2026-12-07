# Active Recall mit KI

Anweisungen, mit denen Claude, ChatGPT, Gemini und NotebookLM nach der Lernmethode **Active Recall** mit dir lernen: Die KI fragt dich zuerst ab, korrigiert erst nach deiner Antwort und fragt deine Fehler später erneut ab, statt dir einfach den Stoff zusammenzufassen. Funktioniert für jedes Fach, von Mathe und Medizin über Jura bis zu Sprachen und Programmieren.

**Active Recall** heißt: Wissen aktiv aus dem Gedächtnis abrufen und sich selbst prüfen, statt Unterlagen noch einmal zu lesen. Jeder Abruf verankert das Wissen stärker im Langzeitgedächtnis (Testing-Effekt, z. B. [Roediger & Karpicke, 2006](https://doi.org/10.1111/j.1467-9280.2006.01693.x)).

## Dateien

| Datei | Wofür |
|---|---|
| [`active-recall-tutor.zip`](active-recall-tutor.zip) | Skill für Claude (zum Hochladen) |
| [`active-recall-tutor/SKILL.md`](active-recall-tutor/SKILL.md) | Inhalt des Skills zum Lesen |
| [`prompt.txt`](prompt.txt) | Anweisung für ChatGPT, Gemini oder jede andere KI |
| [`notebooklm/quelle-active-recall.md`](notebooklm/quelle-active-recall.md) | Quelle für NotebookLM |
| [`notebooklm/chat-anweisung.txt`](notebooklm/chat-anweisung.txt) | Kurz-Anweisung für den NotebookLM-Chat |

Einzelne Datei herunterladen: Datei anklicken, dann oben rechts auf das Download-Symbol. Alles auf einmal: grüner Button **Code → Download ZIP**.

## Einrichten

### Claude
1. [`active-recall-tutor.zip`](active-recall-tutor.zip) herunterladen (nicht entpacken).
2. In Claude: **Einstellungen → Fähigkeiten → Skills → Skill hochladen** und die ZIP auswählen. Je nach Version heißen die Menüs etwas anders.
3. Im Chat zum Beispiel schreiben: „Frag mich zu Zellatmung ab“ oder „Blurting zu Kapitel 3“.

Ohne Skill-Funktion: den Text aus [`prompt.txt`](prompt.txt) in die Anweisungen eines Projekts kopieren.

### ChatGPT
Ein eigenes GPT oder ein Projekt anlegen und den Text aus [`prompt.txt`](prompt.txt) unter **Anweisungen** einfügen. Ohne Abo: den Text als erste Nachricht in einen neuen Chat kopieren.

### Gemini
Ein **Gem** erstellen und den Text aus [`prompt.txt`](prompt.txt) unter **Anweisungen** einfügen.

### NotebookLM
1. [`notebooklm/quelle-active-recall.md`](notebooklm/quelle-active-recall.md) herunterladen und im Notebook als **Quelle** hinzufügen, neben deinen Lernunterlagen.
2. Im Chat auf **Chat konfigurieren → Benutzerdefiniert** klicken und den Text aus [`notebooklm/chat-anweisung.txt`](notebooklm/chat-anweisung.txt) einfügen.
3. Starten mit: „Frag mich zu Kapitel 3 ab.“

## Modi

Sag der KI einfach, welchen Modus du willst:

- **Abfragen:** Frage für Frage, Fehler kommen später wieder.
- **Blurting:** Du schreibst ohne Unterlagen alles auf, was du weißt. Die KI vergleicht und fragt die Lücken ab.
- **Erklären:** Du erklärst ein Thema wie für jemanden ohne Vorwissen, die KI hakt an unklaren Stellen nach.
- **Karteikarten:** Die KI erstellt Karten im Format `Frage ; Antwort`, importierbar in Anki oder Quizlet.
- **Probeklausur:** Aufgaben im Prüfungsstil, Korrektur erst am Ende.

Am Ende jeder Sitzung bekommst du eine Übersicht „sitzt / wackelt / fehlt“ und einen Vorschlag, wann du was wiederholen solltest.

## Tipp

Wiederholungen über Tage verteilen (z. B. morgen, in 3 Tagen, in 1 Woche, kurz vor der Prüfung) und die KI nicht als Erklärer, sondern als Abfrager nutzen. Und: Auch die KI kann sich irren. Bei Zweifeln im Skript nachschauen.
