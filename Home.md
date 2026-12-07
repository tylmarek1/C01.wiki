# Courtly — wiki projektu

Courtly je rezervační systém sportovních kurtů (tenis, volejbal, badminton) týmu **VTG Courts**
(Marek Tyl, Adam Mikoláš, Adam Vrána, Josef Glogar), který vznikl v předmětu SWI (VŠB-TUO, 2026/27).
Hráč si zarezervuje kurt, krátce ho drží (hold) a potvrdí ho. Na kurtu se schvalováním
potvrzením podá žádost, o které rozhodne správce. Databáze zaručuje, že dvě
rezervace, které kurt blokují, se nikdy nepřekryjí.

Tato wiki slouží k **orientaci**. Nic v ní není jediný zdroj pravdy: každá stránka odkazuje do
dokumentu, kde daná věc skutečně je (specifikace, ADR, evidence, kód, testy). Pokud se wiki
s odkazovaným dokumentem rozchází, platí dokument.

Na webu je stejná wiki jako [GitHub Wiki](https://github.com/tylmarek1/C01/wiki). Generuje se
z této složky skriptem [`to-github-wiki.py`](https://github.com/tylmarek1/C01/blob/main/docs/wiki/to-github-wiki.py), takže zdroj je jen jeden.

## Kudy začít

| Máte… | Čtěte |
|---|---|
| **5 minut**, chcete vědět, co a kde je | [Pro hodnotitele: kritéria → důkazy](Pro-hodnotitele) |
| **15 minut**, chcete to spustit a ověřit sami | [Rychlý start a ověření](Rychly-start) |
| **30 minut**, chcete pochopit návrh | [Architektura na jedné stránce](Architektura), pak [Confirm Reservation od cíle po test](Confirm-od-cile-po-test) |
| konkrétní cvičení C01–C12 | [Cvičení C01–C12](Cviceni-C01-C12) |
| ID, kterému nerozumíte (BR-02, VE-03.6, DD-T7, R-09 …) | [Glosář ID a pojmů](Glosar) |
| konkrétní endpoint, funkci, metodu nebo komponentu | [API](API-endpointy), [Backend](Backend-reference), [Frontend](Frontend-reference) |

## Stránky

1. [Pro hodnotitele: kritéria → důkazy](Pro-hodnotitele): každé kritérium závěrečného
   hodnocení (CP1 20 b., CP2 25 b.) s odkazy na důkazy a s mezerami, které přiznáváme.
2. [Rychlý start a ověření](Rychly-start): spuštění, testy, demo data a co má vyjít.
3. [Architektura na jedné stránce](Architektura): tři rozhodnutí, která drží invarianty, a
   kde jsou diagramy.
4. [Confirm Reservation od cíle po test](Confirm-od-cile-po-test): deklarovaná dokončená
   funkce prošlá vrstvu po vrstvě s klikacími odkazy.
5. [Cvičení C01–C12](Cviceni-C01-C12): co zadání chtělo, co jsme odevzdali, kde je důkaz a co chybí.
6. [Glosář ID a pojmů](Glosar): všechny řady identifikátorů a kde je která definovaná.

**Referenční příručka kódu.** Tyto stránky jsou generované z docstringů a JSDoc v kódu
skriptem [`gen-code-reference.py`](https://github.com/tylmarek1/C01/blob/main/docs/wiki/gen-code-reference.py). Dokumentace tedy žije u kódu a
stránky ji jen sbírají. CI selže, pokud v kódu přibude nezdokumentovaná funkce, metoda, třída
nebo komponenta.

7. [API: všechny endpointy](API-endpointy): metoda, cesta, obsluhující funkce a popis. Totéž
   ukazuje běžící backend na `/docs` (Swagger UI).
8. [Backend: moduly, třídy a funkce](Backend-reference): každý modul `backend/src/reservations/` s
   docstringy a odkazem na řádek.
9. [Frontend: stránky, komponenty, hooky a funkce](Frontend-reference): každý soubor `frontend/src/`.

## Hlavní dokumenty (zdroje pravdy)

| Dokument | Co vlastní |
|---|---|
| [`SUBMISSION.md`](https://github.com/tylmarek1/C01/blob/main/SUBMISSION.md) | závěrečné odevzdání podle šablony kurzu: verze, stav produktu, deklarovaná funkce, index C01–C12, závěr |
| [`docs/course/`](https://github.com/tylmarek1/C01/tree/main/docs/course) | zadání kurzu doslovně (C01–C12, závěrečné odevzdání) |
| [`docs/specification.md`](https://github.com/tylmarek1/C01/blob/main/docs/specification.md) | aktuální specifikace v0.4: stavy, pravidla BR-xx, operace OP-xx, požadavky REQ-xx, ověření VE-xx, diagramy |
| [`docs/architecture-and-decisions.md`](https://github.com/tylmarek1/C01/blob/main/docs/architecture-and-decisions.md) | ADR-000…010, architektura C03, detailní návrh C05 |
| [`docs/evidence-and-evolution.md`](https://github.com/tylmarek1/C01/blob/main/docs/evidence-and-evolution.md) | co se skutečně spustilo a s jakým výsledkem; append-only deník s daty |
| [`docs/intent-and-change.md`](https://github.com/tylmarek1/C01/blob/main/docs/intent-and-change.md) | Project Frame (C01) a Change Card CR-01 (C08) |
| [`docs/project-state.md`](https://github.com/tylmarek1/C01/blob/main/docs/project-state.md) | aktuální stav každého cvičení a otevřené brány |
| [`docs/validation-plan.md`](https://github.com/tylmarek1/C01/blob/main/docs/validation-plan.md) | validační plány A–D (C11) a C12 |
| [`docs/operations-trials.md`](https://github.com/tylmarek1/C01/blob/main/docs/operations-trials.md) | protokol provozních situací (C10) |
| [`CHANGELOG.md`](https://github.com/tylmarek1/C01/blob/main/CHANGELOG.md) | co přinesla která verze |
| [`README.md`](https://github.com/tylmarek1/C01/blob/main/README.md) | produkt a spuštění (anglicky) |

## Jak číst historii

Některé dokumenty jsou **snímky**, které se zpětně nepřepisují, aby bylo vidět, co tým věděl
v daném okamžiku: specifikace v0.1–v0.3, C03 Part A (AS-IS), originály CP1 z 2026-11-01. Deník
evidence se jen doplňuje. Když se pozdější zjištění liší od dřívějšího zápisu, je to zapsané
jako nový „Follow-up“ s tím, který zdroj se mýlil. Starý zápis se nemaže. Proto evidence občas
obsahuje dvě různá čísla pro stejnou věc: každé platí pro svůj tag a datum.

---
_Generováno z [`docs/wiki/`](https://github.com/tylmarek1/C01/tree/main/docs/wiki) — upravujte tam, ne tady._
