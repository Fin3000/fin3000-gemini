# Fin3000.com für Gemini CLI

**Fin3000.com – die AI-First-Buchhaltungslösung aus Deutschland.**

**Buchhaltung selber machen lassen.**

Für Selbstständige und Unternehmen jeder Größe.

Verbinde die Gemini CLI per MCP mit Fin3000.com und gib deinem KI-Agenten einen Auftrag.

> Mach meine Buchhaltung für November. Zeig mir, welche Belege noch fehlen.

Dein KI-Agent ordnet Belege zu, gleicht Zahlungen ab und bucht nach DATEV
mit dem Kontenrahmen SKR03 oder SKR04. Er kann Rechnungen schreiben und
deine Umsatzsteuer-Voranmeldung für den ELSTER-Versand vorbereiten.
Du legst fest, was er tun darf. Die Meldung sendest du selbst in Fin3000.com ab.

Version 1.7.0 · [Einrichtung](https://fin3000.com/hilfe/ki-assistent-mit-mcp-verbinden/) · [Berechtigungen](https://app.fin3000.com/features#mcp) · [Datenschutz](https://fin3000.com/datenschutz/)

## Einrichtung

Für weiterhin unterstützte Gemini-CLI-Installationen. Prüfe mit `gemini extensions list`, ob die Erweiterung `fin3000` bereits vorhanden ist. Sichere eine bestehende Konfiguration. Aktiviere die Verbindung nur einmal, auch wenn sie in `settings.json` bereits manuell eingerichtet wurde.

Installiere die Erweiterung außerhalb der interaktiven Gemini-Sitzung aus dem öffentlichen Repository.

```sh
gemini extensions install https://github.com/Fin3000/fin3000-gemini
```

Starte Gemini neu und prüfe mit `/mcp`, ob der Server `fin3000` angezeigt wird. Folge dem angezeigten Anmeldeweg. Falls dein Tarif Antigravity verwendet, nutze das [separate Antigravity-Paket](https://github.com/Fin3000/fin3000-antigravity).

Mit `gemini extensions update fin3000` aktualisierst du die Erweiterung. Mit `gemini extensions uninstall fin3000` entfernst du sie.

## Erste Abfrage

Prüfe die Adresse `https://api.fin3000.com/mcp`. Melde dich als Kontoinhaber über den Browser an. Gib keinen API-Schlüssel im Chat ein. Die Rechte für KI-Assistenten gelten für alle verbundenen Clients. Für diese Frage genügt Lesezugriff.

> Welche Kundenrechnungen sind heute bei meiner Firma Musterbüro überfällig? Zeige Rechnungsnummer, offenen Betrag und Stichtag. Berücksichtige alle Seiten. Ändere nichts.

Ersetze Musterbüro durch deinen Firmennamen. Vergleiche die Antwort mit den offenen Posten derselben Firma zum selben Stichtag. Auch null Treffer sind ein gültiges Ergebnis. Bei einem Anmeldefehler prüfe den aktivierten KI-Zugang und die Anmeldung als Kontoinhaber. Bei einer abgewiesenen Rücksprungadresse melde Client und Version an den [Support](https://fin3000.com/kontakt/). Sende keine Zugangsdaten.

Trenne beim Entfernen auch die zugehörige OAuth-Verbindung. Eine Änderung der gemeinsamen Rechte wirkt sich auf andere Assistenten aus.
