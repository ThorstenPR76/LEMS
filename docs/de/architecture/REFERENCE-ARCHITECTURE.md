# Referenzarchitektur

```text
Authoritative Publisher
        ↓
Verified State Change
        ↓
Signed Bulletin
        ↓
Authorized Subscriber
        ↓
lokale Policy / lokale Entscheidung / lokales Audit
```

LEMS verwendet bevorzugt signierte, nummerierte Bulletins im Pull- und Batch-Modell. Der Publisher veröffentlicht einmal; viele Subscriber können die Ausgabe prüfen und lokal verarbeiten.
