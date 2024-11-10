# Uvod
Prije čitanja dokumentacije aplikacije TaskMates, bitno je znati da ovu dokumentaciju prate use case, sekvencijski i dijagrami razreda, zajedno sa priloženim temeljnim dokumentima o zahtjevima, arhitekturi i endpointovima koji se nalaze na Početnoj stranici Wiki sektora repozitorija. Na ovoj stranici biti će detaljnije opisane funkcionalnosti te će se moći pratiti svi "flowovi" koji čine ugodan user experiance! Sve slike priložene na ovoj stranici su snimke zaslona iz dizajn alata Figma, u kojem smo prije razvoja same aplikacije skicirali izglede i funkcije teme (https://www.figma.com/design/kYgnIQ1aTYT6AlMjZ1G8K3/Untitled?node-id=4-5&node-type=canvas&t=YnXI8yZRF534XqaV-0).

---
# Arhitektura
Backend se ostvaruje pomoću frameworka Django čije su glavne stavke kontroleri koji prosljeđuju i čekaju informacije iz dubljih slojeva. Frontend se ostvaruje pomoću frameworka Angular čije su glavne stavke komponente koje se sastoje od html, css i typescript datoteka koje informacije dijele međusobno i sa servisima. 

---
# Komunikacija frontenda i backenda, backenda i baze
Svaka potreba za prikazom informacija zahtjeva poziv na backend. Angular će tada u typescript datoteci komponente pomoću HttpClienta pozvati rutu backenda, što znači da backend tada mora biti runnan te otvoren na zahtjeve sa adrese Angulara; localhost:4200 (podešen CORS Policy). Backend dočeka zahtjev na određenoj ruti kontrolera (api/ime_kontrolera/ime_metode). U prvim stadijima razvoja aplikacije nije isprogramirana veza backenda i baze jer za to moraju biti spremni i repozitoriji i ostali slojevi backenda, stoga smo prvo priredili mock kontrolere. Oni se nalaze na backendu u folderu apps u datoteci views.py, te vraćaju hardcodirane vrijednosti kako bi front mogao razvijati izgled stranica. To je pogodno jer front već sada može imati uvid u oblik objekata koje kasnije može očekivati i od stvarnih kontrolera. Stvarni kontroleri prosljeđivat će obrađene objekte do repozitorija koji ostvaruje komunikaciju s bazom, te će isto tako primati informacije iz baze te ih slagati u objekte koje će slati frontendu.

---
# Zahtjevi i endpointi (pojašnjavanje funkcionalnosti)
##  **Home** <br>
<img src="https://github.com/user-attachments/assets/5af5d748-90cb-46db-ba7e-47116c6b3989" width="600"><br><br>
Nema potrebe za pozivom na backend pošto za sve funkcionalnosti aplikacije korisnik treba biti ulogiran. <br>
Klikom je korisnik upućen na login.

---

##  **Autentifikacija/Login**
- **Metoda**: OAuth 
- **Pružatelj usluge**: Google Autentifikator
- **Opis**: Autentificira korisnika i generira token. Od ovog trenutka će se userId moći čitati iz tokena.
---

##  **My Groups**<br>
<img src="https://github.com/user-attachments/assets/90c2b494-3db1-4900-8b62-8f432ba2d4ee"  width="600"><br>
<br> U prikazu jedne grupe vidimo izlist svih grupa u koje smo pridruženi, te nam je dana mogućnost stvaranja nove grupe (preusmereni smo na stranicu stvaranja grupe) i pridruživanje novoj grupi. <br> Klikom na jednu grupu prosljeđeni smo na stranicu detalja jedne grupe.
#### Dohvati Sve Grupe
- **Endpoint**: `GET /api/groups`
- **Odgovor**:
  ```json
  {
    "groups": [
      {
        "name": "string",
        "image": "string (base64)",
        "id": "string",
        "notificationsCount": "number",
        "availableTasksCount": "number"
      }
    ]
  }
  ```

#### Pridruži Se Grupi
- **Endpoint**: `POST /api/groups/join`
- **Zahtjev**:
  ```json
  {
    "code": "string"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```
---



## **Kreiraj Grupu**
<img src="https://github.com/user-attachments/assets/02ae5ec5-73b6-4e7e-bc32-f5639596c7ad"  width="600"><br><br>
Pozadinska slika grupe će se moći birati između desetak predodređenih slika.

- **Endpoint**: `POST /api/groups`
- **Zahtjev**:
  ```json
  {
    "name": "string",
    "image": "string (base64)"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```

---


## **Group -> Task**
<img src="https://github.com/user-attachments/assets/278097a9-1386-4378-b7fc-65e43ff10b24"  width="600"><br><br>
Ovisno o statusu zadatka, razlikujemo nekoliko prikaza taskova, te ih po statusu možemo filtrirati.<br>
Taskove koje smo preuzeli možemo vidjeti označene u kalendaru u sidebaru.<br>
Desno je prikazan i grupni razgovor (detalje o njegovoj implmentaciji znati ćemo kada proučimo taj vanjski servis).


#### Dohvati Zadataka po ID Grupe
- **Endpoint**: `POST /api/tasks/get-tasks-by-group-id`
- **Zahtjev**:
  ```json
  {
    "groupId": "string"
  }
  ```
- **Odgovor**:
  ```json
  {
    "tasks": [
      {
        "id": "string",
        "name": "string",
        "icon": "string?",
        "deadline": "date?",
        "members": [
          {
            "name": "string"
          }
        ],
        "maxCapacity": "number",
        "currentCapacity": "number",
        "points": "number"
      }
    ]
  }
  ```

---




## **Group -> Members**
<img src="https://github.com/user-attachments/assets/91550296-e5f9-4602-b60e-46b4616af023"  width="600"><br><br>
Izlist svih članova grupe i mogućnost dijeljenja koda za pridruživanje trenutnoj grupi

#### Dohvati sve članove grupe
- **Endpoint**: `POST /api/groups/get-all-members`
- **Zahtjev**:
  ```json
  {
    "groupId": "string"
  }
  ```
- **Odgovor**:
  ```json
  {
    "members": [
      {
        "name": "string",
        "picture": "string (base64)"
      }
    ]
  }
  ```

#### Dohvati kod za pridruživanje grupi
- **Endpoint**: `POST /api/groups/get-code-link`
- **Zahtjev**:
  ```json
  {
    "groupId": "string"
  }
  ```
- **Odgovor**:
  ```json
  {
    "code": "string"
  }
  ```
---





## **Group -> Statistics**
Ovu stranicu moći ćemo detaljnije opisati kada proučimo način korištenja vanjskog servise.
- Leaderboard po bodovima
- Leaderboard po ocjenama
- Dodatne specifične statistike (tko daje najbolje/najlošije ocjene, tko je
napravio najviše/najmanje taskova, …)

---





## **View of One Task**
<img src="https://github.com/user-attachments/assets/92939583-d3d2-4354-a1f7-d3e4b339c830"  width="800"><br><br>
Prikaz jednog zadatka dosta se razlikuje ovisno o statusu. <br>
U nastavku je opis svakog statusa i kako utječe na izgled stranice: 
- Ako je task popunjen (**full**) tada maximalan broj ljudi radi na tasku, gumb
'Join task' je onemogućen. Ako je user jedan od ljudi koji rade na tasku
prikazuju mu se opcije da napusti zadatak ('Leave') ili da ga u ime svih
članova taska završi ('Finish'). Ako ga napusti mijenja mu se status, a
ukoliko ga završi, otvara se pop up u kojem može priložiti sliku odrađenog
posla te se također mijenja status taska. Ukoliko user nije jedan od
članova koji rade na tasku, nema prikazanih tipki za napuštanje ili
završavanje zadataka. <br>
- Ako je task dostupan (**available**) tada nitko nije preuzeo task ili netko radi
na tasku, ali nije popunjen maximalan broj ljudi. Ako je user jedan od
članova na tasku, 'Join task' je disablean, ali se 'Leave' i 'Finish' prikazuju
jer task ne mora ispuniti puni kapacitet ljudi kako bi se obavio. Ako user
nije jedan od članova, može se pridružiti tasku sa 'Join task', a ne vidi tipke
Leave i Finish (barem dok se ne pridruži). <br>
- Ako je task uspješno završen (**finished**), tipka 'Join task' je disableana (ili
se ne prikazuje), tipke za 'Leave' i 'Finish' se također ne prikazuju. Moguće
je dati ocjenu (zvjezdice 1 – 5) ukoliko user nije bio član zadatka. Jedna
osoba može jednom ocjeniti task (kad se jednom ocjeni zvjezdice postanu
sive ali se još uvijek vidi koliko je zvjezdica dano). Također se prikaže slika
ukoliko je priložena. Timer je zaustavljen na vrijeme koliko se prije roka
izvršio zadatak. <br>
- Ako je task neuspješno dovršen (**failed**) znači da je isteklo vrijeme a nitko
ga nije završio. Ukoliko ga nitko nije preuzeo, nitko nije dobio negativne niti
pozitivne bodove. Ukoliko ga je netko preuzeo ali nije ispunio, pridaje mu
se -25% negativnih bodova, zbog čega će u ovom prikazu bodovi biti
crveni i negativni. Nema mogućnosti recenzije. Timer je na 0:00. <br>

#### Dohvati Detalje Zadatka po ID
- **Endpoint**: `POST /api/tasks/get-task-by-id`
- **Zahtjev**:
  ```json
  {
    "taskId": "string"
  }
  ```
- **Odgovor**:
  ```json
  {
    "groupName": "string",
    "members": [
      {
        "name": "string",
        "picture": "string (base64)"
      }
    ],
    "maxCapacity": "number",
    "currentCapacity": "number",
    "description": "string",
    "points": "number",
    "status": "string",
    "timeLeft": "string?",
    "alreadyReviewed": "boolean"
  }
  ```

#### Pridruži se Zadatku
- **Endpoint**: `POST /api/tasks/join`
- **Zahtjev**:
  ```json
  {
    "taskId": "string"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```

#### Napusti Zadatak
- **Endpoint**: `POST /api/tasks/leave`
- **Zahtjev**:
  ```json
  {
    "taskId": "string"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```

#### Završetak Zadatka
- **Endpoint**: `POST /api/tasks/finish`
- **Zahtjev**:
  ```json
  {
    "taskId": "string",
    "picture": "string (base64)"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```

#### Ocijeni Zadatak
- **Endpoint**: `POST /api/tasks/review`
- **Zahtjev**:
  ```json
  {
    "taskId": "string",
    "value": "number"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```
---







##  **Add New Task**
<img src="https://github.com/user-attachments/assets/d4842bd6-5dcb-423d-90fc-79e7fed8841a"  width="600"><br><br>
Pri stvaranju novog zadatka, uz ostale atribute, odmah se pridjeljuje njegova težina, odnosno koliko bodova nosi (100 - 500).


- **Endpoint**: `POST /api/tasks/add-task`
- **Zahtjev**:
  ```json
  {
    "name": "string",
    "icon": "string?",
    "description": "string",
    "maxCapacity": "number",
    "date": "date?",
    "timeOfDay": "string?",
    "points": "number"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```
---







##  **Notifications**
<img src="https://github.com/user-attachments/assets/acadb01c-1566-4fc2-b484-7124ecc0cefc"  width="600"><br><br>
Scenariji u kojima user dobiva notifikaciju (neke će biti slane na mail, a
neke kao push obavijesti:
- Eni you have 6 hours to finish task XY in group XY
- Ana was added in group XY
- Ena added new task in group XY
- Vito failed to finish task in group XY
- Tomislav finished task in group XY
- Sven declined a task in group XY. Grab it now!

#### Dohvati Sve Obavijesti
- **Endpoint**: `GET /api/notifications/get-all`
- **Odgovor**:
  ```json
  {
    "notifications": [
      {
        "message": "string",
        "sent_at": "date?"
      }
    ]
  }
  ```
---






##  **Profile**
<img src="https://github.com/user-attachments/assets/efc29a4b-beb5-4ada-a7ec-0dd3072d16e0"  width="600"><br><br>
Prikaz svih zadataka koje smo preuzeli ali nismo dovršili.<br>
Mogućnost uređenj username-a i profilne slike.

#### Dohvati Aktivne Taskove
- **Endpoint**: `GET api/users/get-active-tasks`
- **Odgovor**:
  ```json
   {
      "tasks": {
      "id": "string"
      "taskName": "string"
      "groupName": "string"
      "timeLeft": "date"
      "icon": "string"
      "points": "number"
      } []
   }
  ```

#### Dohvati Osnovne Informacije o Korisniku
- **Endpoint**: `GET /api/users/get-basic-info`
- **Odgovor**:
  ```json
  {
    "profilePicture": "string (base64)",
    "username": "string",
    "email": "string"
  }
  ```

#### Promijeni Korisničko Ime
- **Endpoint**: `POST /api/users/change-username`
- **Zahtjev**:
  ```json
  {
    "username": "string"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```

#### Promijeni Profilnu Sliku
- **Endpoint**: `POST /api/users/change-profilePicture`
- **Zahtjev**:
  ```json
  {
    "profilePicture": "string (base64)"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```
---







## **Admin**
<img src="https://github.com/user-attachments/assets/73f0193c-4462-46ab-9829-7185a2467245"  width="600"><br><br>
Admin može pronaći određenu grupu po imenu i obrisati ju (ili ju
bez traženja uočiti u popisu svih grupa te ju obrisati). <br>
U kasnijem razvoju aplikacije moguće je proširenje funkcionalnosti na izbacivanje članove grupa.<br>
Svojstvo da je osoba admin vidi se kroz role u tokenu (isAdmin).


#### Dohvati Sve Grupe
- **Endpoint**: `GET /api/admin/get-all-groups`
- **Odgovor**:
  ```json
  {
    "groups": [
      {
        "name": "string",
        "image": "string (base64)",
        "id": "string"
      }
    ]
  }
  ```

#### Obriši Grupu
- **Endpoint**: `POST /api/admin/delete-group`
- **Zahtjev**:
  ```json
  {
    "groupId": "string"
  }
  ```
- **Odgovor**:
  ```json
  {
    "message": "string (uspjeh ili greška)"
  }
  ```

#### Pronađi Grupu imenom
- **Endpoint**: `POST api/admin/find`
- **Zahtjev**:
  ```json
      "groupName": "string"
  ```
- **Odgovor**:
   ```json
       "name": "string"
       "image": "string(base64?)" 
       "id": "string"
   ```
---





