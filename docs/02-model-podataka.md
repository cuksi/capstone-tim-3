# Model podataka

> Popunjava se na Času 40 (vežba 2) kao nacrt, i menja svaki put kada se promeni neka tabela. Ispod svakog naslova je jedna rečenica o tome šta tu piše; obrišite je kada deo popunite.

## Čemu baza služi

> Poslovno pitanje u jednoj rečenici, i tri upita koja će izveštaj postavljati.

## Entiteti

> Koje „stvari" postoje u podacima a potrebne su za odgovor; za svaku šta je jedan red, po čemu se prepoznaje i iz kog izvora dolazi.

## Tabele po slojevima

> Za svaku tabelu u slojevima `raw`, `refined` i `modeled`: jedan red, ključ, izvor.

| Sloj | Tabela | Jedan red je | Ključ | Nastaje iz |
|---|---|---|---|---|
| | | | | |

## Veze

- Jedan kupac može imati više porudžbina.
- Jedan kupac može imati više reklamacija.
- Jedna porudžbina može imati više reklamacija.
- Preko broja porudžbine povezujemo reklamaciju sa kupcem.
- Na osnovu ID-ja kupca pratimo njegove naredne kupovine.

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
