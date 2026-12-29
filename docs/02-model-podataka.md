# Model podataka

## Čemu baza služi

Baza služi za analizu povratka kupaca i njihovog ponašanja nakon reklamacije, u zavisnosti od načina na koji je reklamacija rešena.

Izveštaj treba da odgovori na sledeća pitanja:

1. Koliko kupaca je poručilo samo jednom, a koliko više puta?
2. Koliki procenat kupaca je ponovo poručio nakon reklamacije, u zavisnosti od načina njenog rešavanja?
3. Koliko prosečno dana prođe od reklamacije do naredne kupovine?

## Entiteti

| Entitet | Jedan red predstavlja | Ključ | Izvor |
|---|---|---|---|
| Kupac | Jednog registrovanog kupca | kupac.id | porudzbine |
| Porudžbina | Jednu porudžbinu | broj | porudzbine |
| Reklamacija | Jednu reklamaciju u poslednjem poznatom stanju | id | reklamacije |
| Datum | Jedan kalendarski dan | datum_key | Generisana tabela |

Kupce izdvajamo iz porudžbina jer nemamo poseban fajl sa podacima o kupcima.

## Tabele po slojevima

| Sloj | Tabela | Jedan red je | Ključ | Nastaje iz |
|---|---|---|---|---|
| raw | porudzbine | Jedna porudžbina sa stavkama | broj | JSON fajlovi porudžbina |
| raw | reklamacije | Jedna verzija reklamacije | id i izmenjeno (proveriti jedinstvenost) | JSONL fajlovi reklamacija |
| refined | kupci | Jedan registrovani kupac | kupac_id | raw.porudzbine |
| refined | porudzbine | Jedna porudžbina | porudzbina_id | raw.porudzbine |
| refined | reklamacije | Poslednja verzija reklamacije | reklamacija_id | raw.reklamacije |
| modeled | dim_kupci | Jedan registrovani kupac | kupac_id | refined.kupci |
| modeled | dim_datum | Jedan kalendarski dan | datum_key | Generisana tabela |
| modeled | fact_porudzbine | Jedna porudžbina | porudzbina_id | refined.porudzbine |
| modeled | fact_reklamacija_ishod | Jedna reklamacija sa ishodom i podacima o narednim kupovinama | reklamacija_id | refined.reklamacije i refined.porudzbine |

U raw sloju čuvamo sve izvorne podatke sa nazivom izvornog fajla i vremenom učitavanja.

U refined.reklamacije zadržavamo poslednju verziju svake reklamacije prema koloni izmenjeno.

Novčane iznose (ukupno, popust i iznos_resenja) čuvamo kao decimal(12,2).

U tabeli fact_porudzbine pratimo redni broj kupovine za svakog registrovanog kupca.

U tabeli fact_reklamacija_ishod pratimo sledeće pokazatelje:

- vreme_prijave – vreme prijave reklamacije.
- vreme_sledece_porudzbine – vreme prve naredne porudžbine u posmatranom periodu.
- tip_resenja – način na koji je reklamacija rešena.
- iznos_resenja – iznos povraćaja po reklamaciji.
- porucio_ponovo – pokazatelj da li je kupac ponovo poručio (1 ili 0).
- broj_ponovnih_porudzbina – broj narednih porudžbina kupca u posmatranom periodu.
- dani_do_sledece_porudzbine – broj dana do prve naredne porudžbine.

Ukoliko reklamaciju nije moguće povezati sa kupcem, pokazatelji ponovne kupovine imaju vrednost NULL.

Početak i trajanje perioda u kojem posmatramo ponovnu kupovinu potrebno je dodatno definisati.

## Veze

- Jedan kupac može imati više porudžbina.
- Jedan kupac može imati više reklamacija.
- Jedna porudžbina može imati više reklamacija.
- Preko broja porudžbine povezujemo reklamaciju sa kupcem.
- Na osnovu ID-ja kupca pratimo njegove naredne kupovine.
- Preko dimenzije datuma pratimo porudžbine i reklamacije po vremenskim periodima.

Kupac_id u tabeli fact_reklamacija_ishod dobijamo povezivanjem reklamacija sa porudžbinama preko porudzbina_id, jer izvorni podaci o reklamacijama ne sadrže identifikator kupca.

```mermaid
erDiagram
    dim_kupci {
        int kupac_id PK
    }

    dim_datum {
        date datum_key PK
        int godina
        int mesec
        int dan
        string dan_u_nedelji
    }

    fact_porudzbine {
        string porudzbina_id PK
        int kupac_id FK
        date datum_key FK
        timestamp vreme_kreiranja
        string status
        decimal ukupno
        decimal popust
        int redni_broj_kupovine
    }

    fact_reklamacija_ishod {
        string reklamacija_id PK
        string porudzbina_id FK
        int kupac_id FK
        date datum_prijave_key FK
        timestamp vreme_prijave
        timestamp vreme_sledece_porudzbine
        string kategorija
        string status
        string tip_resenja
        decimal iznos_resenja
        int porucio_ponovo
        int broj_ponovnih_porudzbina
        int dani_do_sledece_porudzbine
    }

    dim_kupci o|--o{ fact_porudzbine : kupac_id
    dim_kupci o|--o{ fact_reklamacija_ishod : kupac_id
    dim_datum ||--o{ fact_porudzbine : datum_key
    dim_datum ||--o{ fact_reklamacija_ishod : datum_prijave_key
    fact_porudzbine o|--o{ fact_reklamacija_ishod : porudzbina_id
```

## Lični podaci

> Koje kolone sadrže ime, telefon ili mejl, u kom sloju se zaustavljaju, i ko sme da ih vidi.

## Odluke

> Najmanje tri mesta na kojima ste mogli i drugačije, svako u obliku iz [SMERNICE.md](../SMERNICE.md): kontekst, odluka, druga mogućnost, posledice.

### Odluka 1: (odluka kao kratka tvrdnja)

- **Datum i status:**
- **Kontekst:**
- **Odluka:**
- **Druga mogućnost:**
- **Posledice:**
