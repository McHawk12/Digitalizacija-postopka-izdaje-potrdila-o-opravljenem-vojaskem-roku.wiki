# COBIT 2019: Podprtost cilja BAI06 - Upravljane IT spremembe

## 1) Katere prakse cilja BAI06 so podprte s storitvijo GitHub in v kolikšni meri?

### BAI06.01 – Evaluate, prioritize and authorize change requests
**Podprtost: visoka**
- GitHub Issues: formalni “change request” zapis
- Labels: kategorizacija (gdpr, cookies, bug, security ...)
- Projects (board): vidna prioritizacija/obravnava po fazah
- Komentarji: dokumentiranje analize vpliva in odobritve
- Milestones: planiranje in grupiranje sprememb

Omejitev: formalne odobritve (npr. podpis CAB) GitHub ne “vsili”; je procesno pravilo ekipe.

### BAI06.02 – Manage emergency changes
**Podprtost: srednja**
- Label (npr. `emergency`) + fast-track skozi board
- Ločena pravila ekipe v Wiki (kdo odobri, kaj je nujno)

Omejitev: GitHub ne prepozna nujnosti samodejno, to določi ekipa.

### BAI06.03 – Track and report change status
**Podprtost: visoka**
- Status issue-ja (open/closed), zgodovina aktivnosti
- Board prikazuje trenutno fazo spremembe (Backlog…Done)
- Milestone napredek (% dokončano)

### BAI06.04 – Close and document changes
**Podprtost: visoka**
- Zapiranje issue-jev + komentar “kaj je bilo izvedeno”
- Priloge (screenshots, logi) kot dokaz izvedbe
- Wiki dokumentacija (npr. pravila privolitve, verzije izjave o zasebnosti)

## 2) Katere metrike cilja BAI06 so na GitHubu podprte samodejno?

### Samodejno (out-of-the-box)
- Število odprtih/zaprtih issue-jev
- Čas odprtosti issue-ja (datum odprtja/zaprtja)
- Aktivnost in sled sprememb (kdo je komentiral/spremenil)
- Napredek po milestone-u (dokončani vs. odprti issue-ji)
- Število issue-jev po labelih (kategorizacija sprememb)

### Posredno (izpeljano iz podatkov)
- “Rework zaradi neuspešnih sprememb”:
  - reopen issue-jev, dodatni follow-up issue-ji, premiki iz Testing nazaj v In progress
- “% neuspešnih sprememb zaradi slabe ocene vpliva”:
  - issue-ji, ki se po testiranju vračajo v prejšnje faze + komentarji o razlogih
