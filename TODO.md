# TODO.md — Roadmap, Limitations & Extensions

> Diese Datei ist die **Arbeitsliste**: was offen ist, was bewusst nicht gebaut wird, und welche
> Designfragen ungeklärt sind — mit Priorität. Erledigtes steht in
> [`PROGRESS.md`](./PROGRESS.md) (technisches Log) und [`CHANGELOG.md`](./CHANGELOG.md)
> (Feature- und Fix-Übersicht), **nicht hier**. Vorhaben, die eine eigene Route brauchen, stehen in
> [`MILESTONES.md`](./MILESTONES.md).

## Open work

### Priorität hoch
- [ ] **Tastaturnavigation der Canvas** — der Accessibility-Pass hat ARIA und Fokus abgedeckt, nicht
      die Bewegung. Pan/Zoom per Tastatur fehlt komplett.
- [ ] **Aggregierte Target/Fallback-Listen** — Drag-to-reorder der Zeilen und Validierung pro Zeile.
      Heute ist das der unangenehmste Teil der Oberfläche.
- [ ] **Größe der Hintergrund-Werkzeuge ändern** — Sticky Notes, Boxen und Marker lassen sich nur
      platzieren, nicht skalieren.

### Priorität mittel
- [ ] **`toWriteShape` und `createNativeRule` schließen** — dieselbe Regel wird an zwei Orten
      unabhängig gedreht, mit abweichenden Antworten: `bifrostApi.ts` schreibt `weight: t.weight`
      roh durch, `bifrostDb.ts` schreibt `Number(t.weight ?? 1)`; `description` fehlt im
      Write-Shape, ist `''` in der DB-Zeile. Dazu die Boolean→SQL-Coercion viermal. Richtung ist
      „`ruleShape.ts` konsequent weiterziehen", nicht „irgendwann aufräumen".
- [ ] **`TopBar` exportiert config.json im API-Modus ohne Key-Namen** — `keyNameById()` kommt
      über `getDb()`, und im API-Modus ist das `[]`. Die Key-Pins aus `fallbacks` fallen thereby
      still aus dem Export. Braucht eine Entscheidung (was soll der Export ohne DB tun?), keine
      Fehlerbehandlung.
- [ ] **`query` mit deterministischen ids erzeugen** — `ruleShape.queryForWrite` mintet bei jedem
      Aufruf neue ids (`grp_…`, `r_…`). Deshalb schließt `sync.ts:97` das Feld aus dem
      Write-Fingerprint aus. Mit stabilen ids aus Feld/Op/Wert fiele der Ausschluss weg. **Nicht
      blind umsetzen:** es ändert den Payload, den das Gateway-Dashboard bekommt, also einen
      dokumentierten Vertrag. Erst gegen ein echtes Gateway prüfen, ob das Dashboard die
      wiederverwendeten ids akzeptiert.
- [ ] **Read-only SQL-Abfrager** im SQL Browser, hinter einer Statement-Allowlist. Power-User-Frage.
- [ ] **Snapshots pro Projekt** — Snapshots existieren, sind aber global und nicht an ein
      Nutzerprojekt gebunden.

### Braucht erst eine Architekturentscheidung
- [ ] **Serverseitige Persistenz & Audit Trail** — die Bridge speichert nichts; Settings, Projekte
      und Secrets liegen in `localStorage`. Hängt an den Designfragen unten.
- [ ] **Multi-User-Zusammenarbeit** — Präsenz-Cursor, geteilte Workspaces. Braucht einen Sync-Server
      und ist mit der browser-first-Architektur nicht vereinbar.
- [ ] **Mobile Begleitansicht** — nur-Lesen-Regelbrowser mit Deep-Links.

## Known limitations

- **Kein Inference-Proxy** — by design. Das Werkzeug plant und editiert Konfiguration; es leitet
  keinen Traffic.
- **Modellkatalog im API-Modus kommt jetzt vom Gateway** — `fetchModels` liest `GET /api/models`,
  `fetchProviders` liest `GET /api/providers` samt Keys. Bleibt als Rest: ein Provider ohne Keys hat
  auch keine Modelle und taucht deshalb in keiner der beiden Listen auf. Er fällt in
  `providerWarnings` weiter als unbekannt durch, obwohl das Gateway ihn kennt — der Hinweis ist
  also keine lokale Ersatzliste mehr, aber weiterhin kein Befund.
- **`ttft_timeout_ms` ist rule-level und bleibt ausschließlich lesend** — die offizielle
  Routing-Doku sagt „rule-level field, not a target field"; die ursprüngliche 2.3.0-Changelog-
  Lesart (Target) war falsch. `ApiRule.ttft_timeout_ms` ist damit korrekt getippt, das Feld ist
  seit 2.3.0 beschreibbar. Der Canvas hat bewusst kein Feld dafür: es bleibt aus
  `writeFingerprint` (`sync.ts`) ausgeschlossen und wird nie geschrieben — sonst schriebe jeder
  Sync. Eine Nachverifikation gegen eine echte Instanz (GET + PUT-Rücklesen) ist nicht mehr
  blockierend, nur noch Bestätigung.
- **Fallbacks lösen seit 2.5.0 auch bei 4xx des Primärtargets aus** — vorher galt die Kette
  praktisch als Fehler-Fallback. Die Simulation zeigt das nicht (nur „upstream error (4xx/5xx)"
  als Mock-Note); die Regel-Gestalt ändert sich nicht, es gibt nichts zu validieren.
- **`complexity_tier` ist seit 2.6.0 deprecated, aber weiterhin gültig** — die Routing-Doku
  verweist auf Routers als Ersatz in Bifrost v3.0.0, das bestehende Regeln migriert. Bis dahin
  wertet das Gateway das Feld unverändert aus; Feld und Node-Pfad bleiben. Beim v3.0.0-Upgrade
  erneut prüfen, dann zusammen mit der dortigen Migration anpassen.
- **Model Routers werden nicht modelliert** — bewusst. Sie sind ein eigenes Gateway-Feature
  (`/api/routing/model-routers`, eigenes Schema, eigene Tabelle) und laufen *nach* den Routing
  Rules; das Studio bleibt ein Editor für `governance.routing_rules[]`.
- **Simulation ist ein Mock** — CEL läuft gegen einen festen synthetischen Request-Kontext mit
  randomisierten Ergebnissen. Sie zeigt den Pfad, keine Live-Kapazität.
- **Team-/customer-scoped Regeln matchen seit Bifrost 2.9.0 alle Memberships** eines Requests,
  nicht nur die primäre. Die Simulation kennt je *einen* `team_name`/`customer_id`; für Requests,
  die mehreren Teams angehören, kann sie daher anders entscheiden als das Gateway.
- **Header-Lookup in der Simulation ist case-insensitiv** — `headers["X-Tier"]` findet `x-tier`.
  HTTP verlangt das, aber ob echtes Bifrost es auch so macht, ist **nicht** gegen ein echtes Gateway
  verifiziert. Bei Abweichung entscheidet die Simulation anders als das Gateway.
- **Browser-Sreibmodell** — im File-Modus schreibt „Save" in die In-Memory-DB plus den
  IndexedDB-Cache, „Download" erzeugt die geänderte `.sqlite`. Zurück an einen beliebigen Pfad
  schreiben kann der Browser nicht.
- **Eine Quelle im Speicher** — zurzeit eine Datenbank oder ein Gateway; ein Wechsel öffnet eine
  neue Kopie. Der Modus ist seit Build 26101020 eine Entscheidung (`openFileSource`), aber der
  Wechsel selbst ist weiterhin destruktiv: eine geöffnete Datei wird beim Gateway-Connect
  geschlossen, und umgekehrt.
- **Simulation ohne Live-Daten** — kein Link auf echte Bifrost-Metriken.

### API-Modus
- **Keine Konflikterkennung** — beim Connect gewinnt die API, danach der Canvas. Parallele Edits im
  Bifrost-Dashboard werden beim nächsten Push überschrieben.
- **Scope-Wechsel sind zerstörend** — Biflosts Update-Endpoint kann `scope` nicht ändern, also ist
  ein Verschieben Delete + Create: die Regel existiert kurz nicht und bekommt eine neue id.
- **Keine Offline-Queue** — ist die Bridge aus, bleiben Änderungen bis zum nächsten manuellen Push
  unsynchron.
- **Keine RBAC-Scopes pro Key** — bei Bifrost Enterprise-only, deshalb bietet die UI sie nicht an.
- **Direktmodus hält den Token im Browser-Speicher** — nur für die Sitzung, nie persistiert, aber
  nicht für mehr als eine lokale Testinstanz geeignet.
- **Dasselbe gilt für das Token-Feld im Connect-Screen.** Seit Build 26100702 lässt sich der
  Gateway-Token dort eingeben, statt ihn in der Bridge-Umgebung zu setzen. Session-only, nie
  persistiert, und die Requests gehen weiterhin *durch* die Bridge. Anders als im Direktmodus
  quert der Token aber das Netz — im Klartext, solange der Dev-Server ohne
  `BFRS_TLS_KEY`/`BFRS_TLS_CERT` läuft. Für alles außerhalb eines vertrauenswürdigen LANs HTTPS
  einschalten.
- **„Token gültig" ist womöglich eine Anzeige, die nicht rot werden kann** — ob echtes Bifrost
  `/api/version` ohne Auth ausliefert, ist ungeklärt; der Mock tut es, und die Doku sagt nichts
  dazu. Falls ja, fällt ein falsches Token erst beim Verbinden auf, nicht in der Statuszeile.

## AI Rule Assistant — offene Punkte

- [ ] Full Canvas Optimizer und AI-generierte Simulationskontexte.
- [ ] Opt-in-Kontext für große Setups: Full Canvas, Diagnostics und Simulation nur auf Anforderung
      mitschicken. Default ist bewusst eng — ausgewählte Rules plus Provider-/Model-Katalog.
- [ ] Anthropic-kompatible API (`/v1/messages`) zusätzlich zu OpenAI-compatible.
- [ ] Simulation-Beispiele im Draft-Schema.
- [ ] Audit Trail für AI-Vorschläge: Prompt, Modell, Draft, angewendet/verworfen, Zeitpunkt.
- [ ] Serverseitige Ablage für API Keys und AI-Settings — hängt an der Secret-Storage-Frage unten.

## Offene Designfragen

- [ ] **Auth/Benutzerkonzept** für einen serverseitigen Store: Single-user lokal, Multi-user später
      oder Profile ohne Login?
- [ ] **Secret Storage**: plain lokale DB verboten? OS-Keyring? Passphrase-Verschlüsselung? ENV-only?
- [ ] **Umfang des serverseitigen Stores** — auch Workspaces und DB-Snapshots, oder nur Settings
      und AI-History?
- [ ] **Kontextumfang für die KI** — darf sie vollständige SQLite-Inhalte sehen oder nur den
      normalisierten Canvas-/Provider-Kontext?
- [ ] **Maximale Kontextgröße und Kürzungsstrategie** bei großen Routing-Setups.
