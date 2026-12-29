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
| Rešenje reklamacije | Jedan način rešavanja reklamacije | resenje.tip | reklamacije |
| Datum | Jedan kalendarski dan | datum_key | Generisana tabela |

Kupce izdvajamo iz porudžbina jer nemamo poseban fajl sa podacima o kupcima.

## Tabele po slojevima

| Sloj | Tabela | Jedan red je | Ključ | Nastaje iz |
|---|---|---|---|---|
| raw | porudzbine | Jedna porudžbina sa stavkama | broj | JSON fajlovi porudžbina |
| raw | reklamacije | Jedna verzija reklamacije | id i izmenjeno (proveriti jedinstvenost) | JSONL fajlovi reklamacija |
| raw | proizvodi | Jedan proizvod u određenom pakovanju | id nije jedinstven | proizvodi.csv |
| raw | dostave | Jedna dostava | delivery_id | CSV fajlovi dostava |
| refined | kupci | Jedan registrovani kupac | kupac_id | raw.porudzbine |
| refined | porudzbine | Jedna porudžbina | porudzbina_id | raw.porudzbine |
| refined | reklamacije | Poslednja verzija reklamacije | reklamacija_id | raw.reklamacije |
| modeled | dim_kupci | Jedan registrovani kupac | kupac_id | refined.kupci |
| modeled | dim_datum | Jedan kalendarski dan | datum_key | Generisana tabela |
| modeled | dim_resenje | Jedan način rešavanja reklamacije | resenje_id | refined.reklamacije |
| modeled | fact_porudzbine | Jedna porudžbina | porudzbina_id | refined.porudzbine |
| modeled | fact_reklamacije | Jedna reklamacija | reklamacija_id | refined.reklamacije i refined.porudzbine |

Novčane iznose (ukupno, popust i iznos_povracaja) čuvamo kao decimal(12,2).

## Veze

- Jedan kupac može imati više porudžbina.
- Jedan kupac može imati više reklamacija.
- Jedna porudžbina može imati više reklamacija.
- Preko broja porudžbine povezujemo reklamaciju sa kupcem.
- Na osnovu ID-ja kupca pratimo njegove naredne kupovine.
- Preko dimenzije datuma pratimo porudžbine i reklamacije po vremenskim periodima.
- Preko dimenzije rešenja pratimo povratak kupaca u zavisnosti od načina rešavanja reklamacije.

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

    dim_resenje {
        int resenje_id PK
        string tip_resenja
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

    fact_reklamacije {
        string reklamacija_id PK
        string porudzbina_id FK
        int kupac_id FK
        date datum_prijave_key FK
        int resenje_id FK
        timestamp vreme_prijave
        timestamp vreme_poslednje_izmene
        string kategorija
        string status
        decimal iznos_povracaja
    }

    dim_kupci o|--o{ fact_porudzbine : kupac_id
    dim_kupci o|--o{ fact_reklamacije : kupac_id
    dim_datum ||--o{ fact_porudzbine : datum_key
    dim_datum ||--o{ fact_reklamacije : datum_prijave_key
    dim_resenje o|--o{ fact_reklamacije : resenje_id
    fact_porudzbine o|--o{ fact_reklamacije : porudzbina_id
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
