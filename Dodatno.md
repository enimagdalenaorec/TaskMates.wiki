# TaskMates 

TaskMates je web aplikacija koja korisnicima omogućuje organizaciju i praćenje poslova unutar zajednica poput cimerstva, obitelji ili prijateljskih grupa. Aplikacija omogućuje kreiranje grupa, dodavanje zadataka, definiranje težine i rokova te praćenje izvršavanja zadataka putem Leaderboarda i raznih statistika.


## **Značajke**
- **Upravljanje grupama:** Kreirajte grupe (npr. "Cimerstvo" ili "Obitelj") i pozovite članove putem koda ili linka za pridruživanje.
- **Dodjela zadataka:** Dodajte zadatke s definiranom težinom, odnosno broj bodova koje će nositi (100-500), vremenskim rokom, optimalnom količinom ljudi potrebnih za zadatak te mu dodjelite simbol koji će kasnije biti vidljiv u kalendaru.
- **Grupni razgovor:** Razgovarajte, diskutirajte i zabavite se u grupnom razgovoru između članova jedne grupe.
- **Leaderboard i Gamifikacija:**
    - Leaderboard rangira korisnike prema bodovima skupljenim izvršavanjem zadataka.
    - Bedževi i razine za postizanje određenih ciljeva.
- **Praćenje zadataka:** Pratite status zadataka (npr. "Full", "Available", "Finished", "Failed") i pratite napredak.
- **ChatBot:** Personalizirani ChatBot koji pomaže korisnicima u korištenju aplikacije i odgovara na pitanja.

## **Pokretanje Frontenda**
Prvo pokretanje:
- Ukoliko nemate instaliran Angular treba ga globalno instalirati s naredbom: npm install -g @angular/cli
- U folderu gdje je frontend (task-mates) izvrsiti naredbu: npm install (kako biste u folder povukli sve potrebne pakete iz node modules)
- U folderu gdje je frontend (task-mates) izvrsiti naredbu: ng serve
- Otvorit adresu u browseru (vjerojatno localhost:4200)

Svako sljedeće pokretanje:
- U folderu gdje je frontend (task-mates) izvrsiti naredbu: ng serve
- Otvorit adresu u browseru (vjerojatno localhost:4200)

## **Pokretanje Backenda**
Potrebno: Python 3.x.x (najnovija verzija je 3.13.0, ali bi i starije verzije trebale biti ok) Visual Studio Code

Postupak prije 1. pokretanja:

- Ako ExecutionPolicy nije RemoteSigned (to se može pogledati u poweshellu sa komandom Get-ExecutionPolicy) potrebno ga postaviti sa Set-ExecutionPolicy RemoteSigned (Powershell je potrebno runnati kao admin)

- Nakon toga potrebno instalirati virtual environment preko powershella: pip install virtualenv (ako imate pip u PATH-u) ili py -m pip install virtualenv (ako ne radi instalirajte noviju verziju pythona)

Postupak pri pokretanju:

- U VSC-u otvorite folder Backend

- U terminalu VSC-a u direktoriju Backend runnate komandu py -m venv myenv To će stvoriti virtualno okruženje

- Onda runnate kommandu myenv/Scripts/Activate Sada bi trebali biti u virtualnom okruženju (prije direktorija u terminalu će pisati (myenv) zelenim slovima)

- Zatim runnate pip install -r requirements.txt Ovo će instalirati sve pakete koji se koriste za backend, uključujući i django

- Za pokrenuti django server potrebno je runnati komandu py manage.py runserver Sa Ctrl+C se gasi server
 
**Potrebni paketi koje treba instalirati:**
pip uninstall django-allauth
pip install django-allauth

pip install --upgrade cryptography

pip uninstall requests
pip install requests

pip install django-cors-headers



## **Jednostavan dijagram arhitekture**

<img width="586" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/39e51d92-0043-40c8-84f2-52425ba8e761">

## **Use case dijagrami**
<img width="586" alt="Use case diagram" src="https://github.com/user-attachments/assets/63976acd-0674-4b81-968a-cd55c87728cd">

## **Sekvencijski dijagrami**
![Sekvencijski dijagram - Add new task](https://github.com/user-attachments/assets/21396949-46d8-4687-8aa4-79be7675e549)
![Sekvencijski dijagram - Create group](https://github.com/user-attachments/assets/30c7f463-1999-4760-a7b8-e94f8b478918)
![Sekvencijski dijagram - Finish task](https://github.com/user-attachments/assets/fab3667a-b39c-48c2-87e6-e0a8221915e3)
![Sekvencijski dijagram - Profile view](https://github.com/user-attachments/assets/c8ab254b-44e0-4ae0-ab8f-584807ec5e48)
![Sekvencijski dijagram- View ofone task](https://github.com/user-attachments/assets/2a7edf83-ac85-4616-be7e-9e27df483561)


## **Dijagrami razreda**

## **Dokumenti koji opisuju endpointe, funkcijske zahtjeve i bazu**
1. PDF raspisa funkcijskih zahtjeva/endpoint-ova: [Funkcijski zahtjevi.pdf](https://github.com/user-attachments/files/17689562/Funkcijski.zahtjevi.pdf)

2. Figma dizajn link:  https://www.figma.com/design/kYgnIQ1aTYT6AlMjZ1G8K3/Untitled?node-id=1-5&node-type=canvas&t=fMY1XVKKaIODW1Im-0
