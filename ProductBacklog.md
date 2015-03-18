[home](home)

# Product Backlog - **juwit** | **ju**_st **w**rite **it**

## Frontend

### HTML-WYSIWYG-Editor
- Text mit Formatierung kopieren
- Text mit Formatierung einfügen
- Punktliste, minimal 3 Stufen
- geordnete Liste, minimal 3 Stufen
- fette Schrift
- kursive Schrift
- unterstrichene Schrift
- Textausrichtung linksbündig
- Textausrichtung rechtsbündig
- Textausrichtung zentriert
- Kopfzeilen
- Fußzeilen
- Briefkopf
- Tastenkürzel für alle gängigen Operationen (copy&paste, B, I, U, Bearbeitung beenden)
- erstellt HTML5-Code
- wandelt HTML5-Code in LaTeX
- Verschickt JSON (LaTeX)
- Datenquellen unterstützen (Serienbriefe...)
- lauffähig in allen aktuellen Browsern (minimal FF, IE, SF, C)
- leichte Bedienung (klare eindeutige intuitive Bedienung)

### Preview
- LaTeX nahe Ausgabe (JS stuff)
- LESS Formatierung
- Datenquellen unterstützen (Serienbriefe...)
- lauffähig in allen aktuellen Browsern (minimal FF, IE11, SF, C)

_________________

## Backend

### Server
- empfängt in JSON verpacktes LaTeX
- kompiliert LaTeX-Code zu .pdf
- liefert .pdf aus
- Datenquellen unterstützen (Serienbriefe...)

_________________

## Allgemeine Anforderungen
- robust (Anwender darf kein unvorhergesehenes Verhalten hervorrufen können / die Software zum Abstrurz bringen)
- klare Schnittstellen