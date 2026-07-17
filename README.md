# Olvasószolgálati beosztás

Szerver nélküli, böngészőben futó műszakbeosztó rendszer szakkönyvtári olvasószolgálathoz.

**▶ [Interaktív demó]([(https://kissati84.github.io/olvasoszolgalati-beosztas/))** ← *(a link a saját címedre cserélendő)*

---

## Mi ez?

Egy szakkönyvtár olvasószolgálati osztályának heti műszakbeosztását kezelő rendszer, amely **két önálló HTML-fájlból** áll. Nincs szerver, adatbázis, keretrendszer vagy telepítés: a fájlok dupla kattintással megnyithatók.

| Fájl | Kinek | Mit tud |
|---|---|---|
| `szerkeszto.html` | Osztályvezető | Beosztás készítése, statisztika, PDF, szabadság-import |
| `nezet.html` | Kollégák | Csak olvasható nézet, automatikus frissüléssel |

## Környezet

- **Osztály:** 10 fő — 4 beiratkozás, 4 tájékoztatás, 2 raktár
- **Nyitvatartás:** hétfő–péntek 9–20
- **Műszakok:** délelőtt 8–16, délután 12–20 (raktár: csak 8–16)
- **Ügyeleti minimum:** naponta 2 fő beiratkozás + 2 fő tájékoztatás

## Funkciók

**Beosztás**
- Nap × csoport/műszak sávos szerkesztés; csak az aznap elérhető kollégák választhatók
- Automatikus **helyettesítés-felajánlás**: ha a beiratkozáson csak 1 fő elérhető, a tájékoztatás kollégái felajánlhatók helyettesnek (vizuálisan jelölve)
- **Háttérmunka sáv**: automatikusan mutatja, ki van bent, de nincs ügyeletben; kézzel felülbírálható
- Heti és havi nézet, mindkettőből szerkeszthető

**Arányosság**
- Éves délutáni-műszak statisztika kollégánként
- A délutáni választóban a legkevesebbet délutánozó kerül előre — a beosztás készítése maga terel az egyenletes terhelés felé

**Gyorsítók**
- Előző hét másolása (a közben szabadságra menteket kihagyja)
- Ismétlődő heti minta kollégánként

**Védelem**
- Kiadás előtti validáció: alullétszámos napok, szabadságon lévő beosztottak
- Egy kolléga nem kerülhet két műszakba ugyanazon a napon
- Biztonsági mentés / visszatöltés fájlba

**Egyéb**
- Szabadság-import éves Excel-táblázatból (`1` = szabadság, `B` = betegség; a kódok nem jelennek meg)
- PDF export (`BEOSZTAS_dátum.pdf`), magyar ékezetes karakterekkel
- Jelszavas szerkesztés, reszponzív felület
- Év elején automatikus statisztika-nullázás

## Architektúra

```
Osztályvezető gépe              Közös hálózati mappa
┌──────────────────┐            ┌──────────────────────┐
│ szerkeszto.html  │──írja──────▶ beosztas_adat.js     │
│ (jelszóval)      │            │ nezet.html           │◀── kollégák
└──────────────────┘            └──────────┬───────────┘
                                           │ olvassa 5 mp-enként
                                           ▼
                                    automatikus frissülés
```

- **Állapot:** a szerkesztő a böngésző `localStorage`-ában tárol; a kiadott beosztás egy `beosztas_adat.js` fájlba kerül
- **Szinkron:** a nézet ezt a fájlt kérdezi le periodikusan (cache-buster query stringgel), így `file://` protokoll alatt is működik
- **Közvetlen írás:** Chrome/Edge alatt a File System Access API-val a szerkesztő közvetlenül a közös mappába ír; egyéb böngészőkben letöltés + kézi másolás
- **Változás-jelzés:** a kiadáskor rögzített pillanatkép (baseline) és az aktuális állapot sávonkénti összehasonlítása

## A demó korlátai

A GitHub Pages **statikus** tárhely, ezért a közös adatfájl nem írható. A demó ehelyett a böngésző `localStorage` + `storage` eseményén keresztül szinkronizál a két fül között.

**A felhasználói élmény azonos**, de:
- a demó csak **ugyanabban a böngészőben, két fülön** működik
- a szerkesztő **jelszó nélkül** nyitva van (élesben jelszó védi)
- a „Közös mappa" gomb rejtve van

A demó a rendszer **működését** mutatja be, nem az éles telepítési architektúrát.

## Éles telepítés

1. `szerkeszto.html` → az osztályvezető gépére
2. `nezet.html` → a közös hálózati mappába
3. A szerkesztőben: feloldás jelszóval → „📁 Közös mappa" → a közös mappa kiválasztása
4. Beosztás készítése → „⬆ Közös mentés" → a kollégák pár másodpercen belül látják

Részletesen: `HASZNALATI_UTMUTATO.md`

## Technikai jellemzők

- Külső futásidejű függőség nélkül (a PDF/Excel könyvtárak CDN-ről töltődnek)
- A magyar ékezetes PDF-hez leszűkített DejaVu Sans font base64-ben beágyazva
- Nincs build-lépés: a fájlok önmagukban futtathatók
- Nincs adattovábbítás külső szolgáltatás felé; minden adat a felhasználó gépén marad

## Adatvédelem

A demó **nem tartalmaz valós személyes adatot** — a nevek és a szabadságadatok kitaláltak.

## Licenc

*(Kitöltendő — pl. MIT, CC BY 4.0)*
