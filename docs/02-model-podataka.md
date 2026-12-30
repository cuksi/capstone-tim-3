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
| raw | raw_porudzbine | Jedna stavka porudžbine | broj nije jedinstven, proveriti kombinaciju sa sifra | JSON fajlovi porudžbina |
| raw | raw_reklamacije | Jedna verzija reklamacije | id i izmenjeno (proveriti jedinstvenost) | JSONL fajlovi reklamacija |
| refined | refined_kupci | Jedan registrovani kupac | kupac_id | raw.raw_porudzbine |
| refined | refined_porudzbine | Jedna porudžbina | porudzbina_id | raw.raw_porudzbine |
| refined | refined_reklamacije | Poslednja verzija jedne reklamacije | reklamacija_id | raw.raw_reklamacije |
| modeled | dim_kupci | Jedan registrovani kupac | kupac_id | refined.refined_kupci |
| modeled | dim_datum | Jedan kalendarski dan | datum_key | Generisana tabela |
| modeled | fact_porudzbine | Jedna porudžbina | porudzbina_id | refined.refined_porudzbine |
| modeled | fact_reklamacija_ishod | Jedna reklamacija sa ishodom i podacima o narednim kupovinama | reklamacija_id | refined.refined_reklamacije i refined.refined_porudzbine |

U raw sloju čuvamo izvorne podatke sa nazivom izvornog fajla,
datumom fajla i vremenom učitavanja.

U raw.raw_porudzbine jedan red predstavlja jednu stavku porudžbine.
U refined.refined_porudzbine izdvajamo jedinstvene porudžbine kako
ne bi došlo do višestrukog sabiranja ukupnog iznosa porudžbine.

U refined.refined_reklamacije zadržavamo poslednju verziju svake
reklamacije prema koloni izmenjeno. Ujednačavamo nazive kategorija
i pokušavamo da izdvojimo nedostajući broj porudžbine iz teksta
reklamacije.

Novčane iznose (ukupno, popust i iznos_resenja) čuvamo kao decimal(10,2)
u refined i modeled sloju.

U tabeli fact_porudzbine pratimo redni broj kupovine za svakog
registrovanog kupca.

U tabeli fact_reklamacija_ishod pratimo sledeće pokazatelje:

- vreme_prijave – vreme prijave reklamacije.
- vreme_sledece_porudzbine – vreme prve naredne porudžbine.
- tip_resenja – način na koji je reklamacija rešena.
- iznos_resenja – iznos povraćaja po reklamaciji.
- porucio_ponovo – pokazatelj da li je kupac ponovo poručio (1 ili 0).
- broj_ponovnih_porudzbina – broj narednih porudžbina u posmatranom periodu.
- dani_do_sledece_porudzbine – broj dana do prve naredne porudžbine.

Ukoliko reklamaciju nije moguće povezati sa kupcem, pokazatelji
ponovne kupovine imaju vrednost NULL.

Početak i trajanje perioda u kojem posmatramo ponovnu kupovinu
potrebno je dodatno definisati.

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

U tabeli raw.raw_porudzbine lične podatke sadrže kolone ime,
tel, telefon, email i adresa.

U tabeli raw_reklamacije lični podaci se mogu nalaziti
u kolonama prijavio, tekst i resenje.operater.

Lični podaci se zadržavaju u raw sloju i ne prenose se
u refined i modeled sloj.

Pristup ličnim podacima dozvoljen je samo korisničkoj podršci.

## Odluke

### Odluka 1: Ponovno učitavanje istog fajla ne duplira podatke

- **Datum i status:** 29.12.2026, predlog
- **Kontekst:** Isti dnevni fajl može biti učitan više puta.
- **Odluka:** Prilikom ponovnog učitavanja zamenjujemo podatke za taj dan.
- **Druga mogućnost:** Pri svakom učitavanju dodajemo sve redove.
- **Posledice:** Sprečavamo dupliranje podataka i obezbeđujemo idempotentnost.

### Odluka 2: Zadržavamo poslednju verziju reklamacije

- **Datum i status:** 29.12.2026, predlog
- **Kontekst:** Svaka izmena reklamacije pravi novi red sa istim ID-jem.
- **Odluka:** U refined sloju zadržavamo poslednju verziju reklamacije prema koloni izmenjeno.
- **Druga mogućnost:** Zadržavamo sve verzije reklamacije u refined sloju.
- **Posledice:** Svaku reklamaciju brojimo samo jednom, a istoriju izmena čuvamo u raw sloju.

### Odluka 3: Kupce identifikujemo preko kupac_id

- **Datum i status:** 29.12.2026, predlog
- **Kontekst:** Isti kupac može prilikom poručivanja uneti različito ime, telefon ili adresu.
- **Odluka:** Kupce identifikujemo preko kupac_id.
- **Druga mogućnost:** Kupce identifikujemo preko telefona ili email adrese.
- **Posledice:** Izbegavamo pogrešno povezivanje kupaca. Za goste bez ID-ja ne možemo da utvrdimo da li su ponovo poručili.
