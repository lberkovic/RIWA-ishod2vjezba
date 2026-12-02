# Provjera 2.ishoda
Lana Berković, 2.12.2026.

APLIKACIJA - početna stranica:
http://localhost:9001/#/quiz

<q-btn
    to="/"
    label="gumb"
    outline
    color="purple"
 />

Testiranje backend aplikacije pomoću Postmana

HTTP zahtjev
Metoda: POST
URL: http://localhost:3000/api/ime
raw - JSON

POSLANI PODACI:
{
    "ime": "Lana",
    "prezime": "Berkovic"
}

ODGOVOR U POSTMANU:
Ime je:Lana Berkovic

ISPIS U TERMINALU:
Ispiši ime:Lana Ispiši prezime:Berkovic