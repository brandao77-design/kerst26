# Kerst 2026

Statische website: elke QR-code opent een pagina die één MP3 afspeelt.
Gehost via GitHub Pages: https://brandao77-design.github.io/kerst26/

## Nummer toevoegen

1. Zet het bestand in `mp3/` (bestandsnaam zonder spaties, bv. `opa-zingt.mp3`).
2. Voeg een regel toe aan `songs.json`:
   ```json
   { "id": "opa", "titel": "Opa zingt", "bestand": "mp3/opa-zingt.mp3", "tekst": "Vrolijk kerstfeest!" }
   ```
3. Commit en push. Na een minuut staat het online.

## QR-codes afdrukken

Open https://brandao77-design.github.io/kerst26/qr.html en druk af (Ctrl+P).
Elke code verwijst naar `…/kerst26/?n=<id>`. Verander een `id` dus niet meer
nadat de codes zijn afgedrukt.

Let op: de repo is openbaar, dus de MP3's zijn voor iedereen met de link te beluisteren.
