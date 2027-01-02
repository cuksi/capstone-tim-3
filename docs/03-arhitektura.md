# Arhitektura

## Put podataka


![](images/cap 2.JPG)
## Šta stiže kada

Fajlovi klijenata reklamacije i porudzbine stizu na dnevnom nivou, jedan fajl dnevno.

## Šta job pokreće

| Zadatak | Fajl | Čita | Upisuje | Zavisi od |
|---|---|---|---|---|
| refined_kupci | tok/refined/refined_kupci.ipynb | raw.raw_porudzbine | refined.refined_kupci | raw_porudzbine |
| refined_reklamacije | tok/refined/refined_reklamacije.ipynb | raw.raw_reklamacije | refined.refined_reklamacije | raw_reklamacije |
| dim_kupci | tok/modeled/dim_kupci.ipynb | refined.refined_kupci, refined.refined_porudzbine | modeled.dim_kupci | refined_kupci, refined_porudzbine |

## Kako se koja tabela puni

| Tabela | Način | Zašto |
|---|---|---|
| refined.refined_kupci | INSERT OVERWRITE | Pri svakom pokretanju iz svih dostupnih porudžbina izdvajamo jedinstvene registrovane kupce i računamo vreme njihove prve i poslednje porudžbine. |
| refined.refined_reklamacije | INSERT OVERWRITE | Pri svakom pokretanju ponovo obrađujemo sve podatke iz raw.raw_reklamacije i zadržavamo poslednju verziju svake reklamacije prema koloni izmenjeno. Količina podataka je mala, pa je ovaj način punjenja prihvatljiv. |
| modeled.dim_kupci | INSERT OVERWRITE | Pri svakom pokretanju ponovo računamo broj jedinstvenih porudžbina po kupcu i određujemo da li je kupac poručio više od jednog puta. |


## Šta tok radi kada nešto nije kako treba

> Odgovori na pitanja iz vežbi: opseg bez fajlova, ispravljen fajl, greška koja je prolazna i ona koja nije. (Časovi 41 i 42)

## Nadoknada

> Poređenje pokretanja dan po dan i jednog pokretanja za ceo opseg, i kada birate koje. (Čas 42)

## Kako se tok pokreće sam

> Šta ga pokreće, koje vrednosti parametara dobija pokretanje koje niko nije pokrenuo ručno, i zašto je to bezbedno. (Čas 43)

## Kada se dan zaustavlja

> Šta se meri, koje su granice i po čemu su određene, i šta se dešava sa danom koji ih ne prođe. (Čas 43)

## Podela na job-ove

> Koji job pokreće šta i preko čega su povezani; šta sme da se desi, a šta ne sme. (Čas 43)

## Dashboard u job-u

> U kom job-u je zadatak koji osvežava dashboard, od čega zavisi, i šta bi bilo da je na drugom mestu. (Čas 44)

## Odluke

> Najmanje tri odluke sa razlogom, svaka u obliku iz [SMERNICE.md](../SMERNICE.md). Odluka se ne briše: kada je promenite, pišete novu, a kod stare upisujete koja ju je zamenila.

### Odluka 1: (odluka kao kratka tvrdnja)

- **Datum i status:**
- **Kontekst:**
- **Odluka:**
- **Druga mogućnost:**
- **Posledice:**
