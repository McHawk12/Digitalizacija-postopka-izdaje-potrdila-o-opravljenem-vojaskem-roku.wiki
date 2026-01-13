# COBIT 2019: Podprtost cilja BAI06 - Upravljane IT spremembe

## 1) Katere prakse cilja BAI06 so podprte s storitvijo GitHub in v kolikšni meri so podprti?

### BAI06.01 – Evaluate, prioritize and authorize change requests
**Podprtost: visoka**

**Kako GitHub podpira prakso**
- **Formalna zahteva za spremembo:** GitHub **Issue** (po možnosti Issue Template / Issue Form) predstavlja change request.
- **Kategorizacija:** **Labels** (npr. `component/*`, `type/*`, `priority/*`, `security`, `gdpr`, `bug`) za razvrščanje sprememb.
- **Prioritizacija in planiranje:** **Projects** (board/backlog) + **Milestones** (verzije/release).
- **Odobritev spremembe:** **Pull Request (PR)** + **Reviews/Approvals** + **Branch protection rules** (zahtevani reviewerji, status checks).
- **Ocena vpliva (impact):** PR/Issue **templates** (checklista: vpliv, tveganje, testiranje, rollback plan) + komentiranje.
- **Sledljivost:** povezava **Issue ↔ PR**, zgodovina (audit trail) v PR/Issue timeline.

**Omejitve**
- Poslovni del impact analize (BCP, pravni/regulativni vpliv) ni avtomatski; GitHub nudi okvir (template + review), vsebino pa doda ekipa.

---

### BAI06.02 – Manage emergency changes
**Podprtost: srednja**

**Kako GitHub podpira prakso**
- **Označitev nujnosti:** label npr. `emergency` ali veja `hotfix/*`.
- **Fast-track obravnava:** Projects (poseben stolpec za emergency) + filtri po labelih.
- **Kontrola in evidenca spremembe:** emergency sprememba naj gre prek **PR** (tudi če je hitra) zaradi sledljivosti.
- **Naknadna avtorizacija:** pravilo “post-approval” (npr. PR mora po incidentu dobiti review/approval + zapis v Issue).
- **Post-implementation review:** Issue (postmortem) + povezave na incident/napake.

**Omejitve**
- GitHub ne prepozna emergency samodejno; to določi ekipa (label/pravilo).
- “Avtorizirano po incidentu” zahteva procesno pravilo, GitHub ga sam ne izračuna brez dogovorjenih kriterijev.

---

### BAI06.03 – Track and report change status
**Podprtost: visoka**

**Kako GitHub podpira prakso**
- **Sledenje statusu:** stanje Issue/PR (open/closed/merged) + Projects kolone (Backlog/In progress/Review/Done/Rejected).
- **Poročanje:** filtri in pogledi v Projects, iskanje (queries), možnost izvoza prek API (če je potrebno).
- **Audit trail:** celotna zgodovina sprememb v Issue/PR (kdo, kdaj, kaj).

**Omejitve**
- “Pravočasno poročanje deležnikom” (SLA) ni out-of-the-box metrika; potrebno je definirati SLA in nato meriti iz datumov/zgodovine.

---

### BAI06.04 – Close and document the changes
**Podprtost: visoka**

**Kako GitHub podpira prakso**
- **Zapiranje spremembe:** zaprt Issue in/ali merged PR z jasnim povzetkom “kaj je bilo narejeno”.
- **Dokumentiranje:** dokumentacija kot koda (Markdown v repozitoriju ali Wiki) posodobljena prek PR.
- **Enak nivo review:** branch protection + required reviews tudi za dokumentacijo; po možnosti **CODEOWNERS** za `/docs`.
- **Dokazila:** PR/Issue priloge, povezave na CI rezultate, logi, screenshot-i, reference na release.

**Omejitve**
- “Retention policy” (formalno obdobje hrambe) je predvsem organizacijska politika; Git zgodovina sicer ohrani spremembe, a pravila hrambe niso avtomatsko COBIT-skladna brez interne politike.

---

## 2) Katere metrike cilja BAI06 so na storitvi GitHub podprte samodejno?

### Metrike iz COBIT BAI06 (in podprtost na GitHub)

#### Samodejno (out-of-the-box)
- **BAI06.03.a – Number and age of backlogged change requests**
  - GitHub samodejno omogoča: št. odprtih Issue/PR in njihovo starost (created/updated/closed datumi), backlog v Projects.

#### Delno / posredno (zahteva dogovor o procesu ali označevanje)
- **BAI06.02.b – Percent of total changes that are emergency fixes**
  - Možno, če dosledno uporabljamo label `emergency` ali vejo `hotfix/*`. Delež se nato izračuna iz števila označenih Issue/PR.
- **BAI06.02.a – Number of emergency changes not authorized after the incident**
  - Možno, če imamo pravilo: “vsak emergency PR mora imeti naknadni approval” in to preverjate (ročno ali z avtomatizacijo).
- **BAI06.01.a – Amount of rework caused by failed changes**
  - GitHub ne označi rework sam, posredno prek: reopen Issue, revert PR, follow-up Issue/PR, CI failov (Actions) in incident povezav.
- **BAI06.01.b – Percent of unsuccessful changes due to inadequate impact assessments**
  - Potrebujete proces: impact checklist + označevanje razlogov v postmortem (npr. label `impact-missed`) → potem se izračuna delež.
- **BAI06.03.b – Percent of change request status reported to stakeholders in a timely manner**
  - Potrebna definicija “timely” (SLA) in način poročanja; GitHub nudi časovne žige in audit trail, ne pa končne metrike brez pravil.
- **BAI06.04.a – Number of review errors found in the documentation**
  - GitHub beleži review komentarje; za metriko je potreben dogovor, kaj šteje kot “doc error” (label/šablona).
- **BAI06.04.b – Percent of user documentation and procedures updates performed in a timely manner**
  - Možno, če definirate pravilo (npr. “docs PR pred release”) in merite datume PR/release.

---

## Minimalna priporočena nastavitev v GitHub (da bo podprtost BAI06 visoka)
- **Branch protection** na `main`: required PR, required approvals, required status checks (CI).
- **Issue/PR templates**: obvezna polja (vpliv, tveganje, test evidence, rollback plan).
- **Labels**: `priority/*`, `component/*`, `type/*`, `emergency`, `standard-change`.
- **Projects** board: Backlog → In progress → Review → Done (+ Rejected).
- **CODEOWNERS**: zahtevani reviewerji po komponentah in za dokumentacijo.
