# Hinweise für Claude

Dieses Repo enthält die Transkripte einer arabischen (Fusha) Erklärung der *al-Shamā'il al-Muḥammadiyya*
von al-Tirmidhi durch المحدث الشيخ نعيم العرقسوسي (Shaykh Na'im al-Irqsusi) (72 Vorträge, rund 47.1 Stunden Audio (vollständig)).
Der Nutzer fragt meist auf Deutsch. Schwester-Repos zum selben Buch: `shamail-hassan-al-hindi`
(arabisch, Shaykh Hassan al-Hindi) und `shamail-irshaad-sedick` (englisch, Shaykh Irshaad Sedick).

## Wo was steht

- `vortraege/<playlist-nr>-vortrag.md` – ein Vortrag pro Datei; der arabische Kapiteltitel (باب …, mit
  Teilnummer جـ1, جـ2 …) steht in der ersten Zeile und in `INHALT.md`.
- Vorträge 43–47: Exkurs „قسوة القلب“ (Ursachen und Heilmittel der Herzenshärte).
- `vortraege.json` – Liste aller Vorträge mit Titel, Video-ID und Dateipfad.
- `lesen/` enthält dieselben Texte als Sammeldateien; zum Suchen `vortraege/` verwenden.

## Wie suchen

- Für ein Thema zuerst in `INHALT.md` das passende Kapitel (باب) suchen.
- Im Text auf Arabisch suchen, ohne Vokalzeichen, z. B. „خاتم“, „نعل“, „عمامة“, „تواضع“, „أم زرع“.
  Whisper schreibt Hamza und Ta marbuta nicht immer einheitlich (أ/ا, ة/ه) – Varianten probieren.

## Wie antworten

- Antworte in der Sprache der Frage (meist Deutsch). Arabische Zitate wörtlich aus dem Transkript
  übernehmen und übersetzen.
- Nenne zu jeder Aussage den Vortrag (Nummer und Kapiteltitel) und den Zeitstempel als Link,
  so wie er im Transkript steht, z. B. [12:34](https://www.youtube.com/watch?v=ID&t=754s).
- Die Transkripte sind automatisch erzeugt (Whisper) und enthalten Hörfehler, besonders bei
  Namen. Erkennbare Fehler stillschweigend richtig deuten, bei Unklarheit darauf hinweisen.
  Nichts erfinden, was nicht im Transkript steht.
