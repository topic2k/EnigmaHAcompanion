# Projektregeln

- Das Projekt ist veröffentlicht. Bei Änderungen Rückwärtskompatibilität zu
  veröffentlichten Projektversionen beachten.
- Bei Änderungen an APIs, Menüformat, gespeicherter Konfiguration oder internen
  Schnittstellen bestehende Installationen berücksichtigen. Wenn Änderungen eine
  Migration erfordern, entsprechende Migrationen bereitstellen.
- Notwendige Migrationen und gegebenenfalls erforderliche Neueinrichtung kurz
  dokumentieren. Bestehende Nutzerdaten nicht ungefragt löschen. Die zugesagte
  Unterstützung der aktuellen Zielsysteme OpenATV und HA beibehalten.
- Entwicklung und Receiver-Tests erfolgen ausschließlich für und auf OpenATV.
- Für HA-Tests `V:\enigma2-connect\dev\ha\` verwenden. Receiver-Tests auf der VU+ mit den
  Zugangsdaten aus `V:\EnigmaHACompanion\.local_info\.zugänge.json` weiterhin ausschließlich
  unter OpenATV durchführen.
- Für die Testumgebungen HA-Testlabor und VU+ sind keine Backups erforderlich.
  Beide Instanzen dienen ausschließlich Tests.
- Für die Entitätsauswahl im HA-Editor native HA-Selector-Komponenten mit Filtern nutzen.
- Zugangsdaten, `.local_info/`, `.work/` und `.temp/` nicht committen.
  Tests vor Übergabe passend zur Änderung ausführen.
- Keine Informationen zu ausgeführten Tests oder deren Erfolg bzw. Fehlschlag in
  Changelogs, Dokumentation oder Release-Informationen aufnehmen.
- Release-Informationen zweisprachig verfassen, zuerst auf Englisch und dann
  auf Deutsch. Ganz oben `[Zur deutschen Fassung](#deutsch)` einfügen. Die
  Sprachfassungen mit einer horizontalen Markdown-Linie (`---`) trennen und die
  deutsche Überschrift als `## <a id="deutsch"></a>Deutsch` schreiben.
- Release-Informationen enthalten nur kurze Zusammenfassungen der Änderungen,
  gruppiert nach „Allgemein“, „Home Assistant“ (nur HA betreffend) und „Receiver“
  (nur Receiver betreffend). Leere Gruppen weglassen. Innerhalb jeder Gruppe zuerst
  benutzersichtbare Änderungen nennen; ausführliche technische Details vermeiden.
- Rückwärtsinkompatible Änderungen in Release-Informationen gesondert unter
  „Rückwärtsinkompatible Änderungen“ hervorheben und erforderliche Migrationen oder
  Neueinrichtung kurz nennen.
- `.local_info/` enthält Dateien, die der Benutzer dauerhaft lokal behalten möchte.
  Vorhandene Dateien dort belassen und nicht als temporäre Arbeitsdateien behandeln.
- `.work/` ist für während der Arbeit erzeugte Dateien vorgesehen, die gelöscht
  werden können. Neu erstellte Update- oder Funktionstestprotokolle dort speichern;
  dauerhaft aufzubewahrende lokale Protokolle gehören nach `.local_info/`.
