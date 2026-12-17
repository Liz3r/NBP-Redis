## **Pokretanje**

### **1. Docker**
Aplikacija se može pokrenuti pomoću docker-a komandom: docker compose up --build
iz root direktorijuma
### **2. Ručno**
- instalirati npm zavisnosti (node modules) komadnom: nmp install
- pokrenuti redis-server sa administratorskim privilegijama (testirano je sa windows build-om redisa 3.2.100)
- pokrenuti express iz početnog direktorijuma aplikacije komandom: npm run server
- pokrenuti react aplikaciju iz početnog direktorijuma aplikacije komandom: npm start

## **Opis**

Frontend: React
Backend: express js
Database: Redis
Containerization: Docker

Jednostavna aplikacija koja implementira UNO društvenu igru kroz mehanizme redis baze podataka.
Cilj aplikacije je da predstavi jedan use-case in-memory baze podataka Redis.
Prednost in-memory baza podataka je brzina pristupa i izvršenja operacija nad podacima,
ova prednost omogućava izolovanje stanja igre isključivo u bazi (single source of truth) 
dok server pruža samo operacije prelaska u naredno stanje.
Klijent služi samo za prikaz stanja.
Za ažuriranje stanja klijenata koristi se Publisher-Subscriber mehanizam koji nudi
Redis u kombinaciji sa WebSocket bibliotekom.

## **Testiranje**
1. otvoriti dva različita taba u browseru i konektovati se na localhost sa portom 3000
2. u prvom tabu uneti korisničko ime pvog igrača i ime kanala a zatim klikom na dugme "create channel" kreira se kanal sa zadatim imenom i povezuje prvi igrač
3. u drugom tabu uneti ime drugog igrača i ime kanala na koji se povezuje i povezati se na kanal klikom na dugme "join channel" (da bi igra mogla da počne potrebno je da se oba korisnika povežu na kanal sa istim imenom)
4. nakon povezivanja potrebno je da oba igrača kliknu na dugme "Start" čime se inicijalizuje tabla i stanje igrača na serveru
5. kada se izvrši inicijalizacija igre na serveru, server šalje signal igračima (pomoću pub-sub mehanizma i socket io) da je igra inicijalizovana i da mogu da preuzmu prikaz table sa redisa
6. igrači naizmenično šalju svoje poteze (osim ukoliko je odigrana specijalna karta za preskakanje poteza) i updatuju svoj prikaz kada je novi potez odigran (signal da je odigran novi potez šalje se pomoću pub-sub mehanizma)
7. igra je završena kada jedan od igrača više nema karata u ruci (šalje se signal za kraj partije sa imenom pobednika)
8. nakon primljenog signala za kraj igre korisnici prikazju ekran za kraj partije i klikom na dugme "leave" vraćaju se na početni prikaz za priključenje/kreiranje kanala
9. moguće je odigravanje većeg broja partija istovremeno na različitim kanalima


## **Prikaz**
<img src="docs/images/Screenshot_3.png" width="100%" />

