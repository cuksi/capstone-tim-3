# Šta smo dobili od klijenta

Od klijenta smo dobili dnevne fajlove sa porudžbinama i reklamacijama za januar i februar 2024. (po jedan fajl za svaki dan) i jedan fajl sa spiskom svih proizvoda.

## Popis

Za svaki izvor: koliko fajlova ima i koji period pokrivaju, koliko redova, šta je jedan red, i po čemu se red prepoznaje.

| Izvor       | Fajlova |             Period              | Redova |                Jedan red je                 |       Ključ, i da li je jedinstven        |
| ----------- | :-----: | :-----------------------------: | :----: | :-----------------------------------------: | :---------------------------------------: |
| porudzbine  |   60    | od 2024-01-01 <br>do 2024-02-29 | 79174  | jedna porudzbina, sa jednom ili vise stavki | da,<br>broj porudzbine<br>(kolona: broj)  |
| reklamacije |   65    | od 2024-01-01 <br>do 2024-03-05 | 11285  |  jedna reklamacija, sa razlogom i resenjem  | nije,<br>broj reklamacije<br>(kolona: id) |
| proizvodi   |    1    | od 2024-01-10 <br>do 2024-02-01 |  132   |    jedan proizvod, sa opisom i kolicinom    |           nije,<br>(kolona: id)           |

## Nalazi

1) Porudzbine:
	1) Svi izvorni fajlovi nemaju iste kolone a predstavljaju istu vrednost (pojavljuje se kolicina i kol kolona).
	2) Postoje porudzbine koje nemaju kupce, ukupno 6349.
2) Reklamacije:
	1) Postoje reklamacije sa istim kljucem, ukupno 6570.
	2) Postoje reklamacije bez broja porudzbine, ukupno 2380.
	3) Kategorije imaju razlicite nazive za isto.
3) Proizvodi:
	1) Kljuc nije jedinstven, promenjena kolicina_u_pakovanju. Vazi od 1 februara.
	2) Proizvodi imaju razlicite jedince mere, a za 4 proizvoda nedostaje kolicina (NULL),

## Veze

- Porudzbina sa dostavama 78004, a 1170 bez dostava.
- Od svih 187006 dostava iz januara i februara samo 76942 dostava ima svoju porudžbinu iliti samo 41.15%
- Od ukupno 712016 stavki, 709357 ima proizvod unutar kataloga. A 120 proizvoda ima bar jednu porudzbinu.
- Broj reklamacija koji se nalazi unutar porudzbina 8908, razlika 2380.

## Pitanja za klijenta

| #   | Pitanje                                                   | Odgovor klijenta                                                                                                           | Šta zbog toga radimo                                                                      |
| --- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 1   | Ko je kupac bez id ?                                      | Gost: poručio je bez naloga. Ne možemo da kažemo da li je isti<br>gost poručio dva puta.                                   | Kupce bez id-a necemo korisiti u analizi.                                                 |
| 2   | Isti kupac ima različito ime i telefon. Šta važi?         | Kupac to kuca sam pri svakoj porudžbini. Pouzdan je samo id .                                                              | Za identifikaciju kupca koristimo samo id.                                                |
| 3   | Zašto ista reklamacija ima više redova?                   | Svaki put kad operater nešto promeni, izvoz napravi nov red.<br>Važi poslednji.                                            | Koristicemo samo zadnju reklamaciju, gledano vremenski.                                   |
| 4   | Šta sa reklamacijom bez broja porudžbine?                 | Operater ga nije uneo. Nekad ga je upisao u tekst. Ostale ne<br>umemo da povežemo.                                         | Proveriti da li postoji broj reklamacije u tekstu, ako nema onda se ne koristi u analizi. |
| 5   | Koje kategorije reklamacija postoje?                      | Sedam: kašnjenje, oštećenje, pogrešan artikal, nedostaje artikal,<br>kvalitet, kurir, naplata. Operateri pišu kako stignu. | Moramo da ujednacimo kategorije koje imaju isto znacenje a drugaciji zapis.               |
| 6   | Može li se reklamacija vezati za kupca<br>preko telefona? | Može da se pokuša, ali brojevi su pisani na razne načine i ne<br>garantujemo da je to ista osoba.                          | Posto nije sigurno da je isti kupca, vezivanje kupca raditi samo preko id-a.              |

## Otvorena pitanja

- Da li povratak kupca posmatramo od trenutka podnošenja reklamacije ili od trenutka njenog rešavanja?

- Da li postoji vremenski period u kojem kupac treba ponovo da poruči da bi se smatrao povratnikom?

- Kako posmatramo kupce koji imaju više reklamacija sa različitim ishodima?

- Kako tretiramo reklamacije koje još uvek nisu rešene?

- Kako posmatramo povratak kupaca kojima je reklamacija rešena krajem februara, s obzirom na to da podatke o porudžbinama imamo zaključno sa 29. februarom?
