Tato wiki stránka slouží pro nahlédnutí do procesu tvorby semestrální práce do předmětu Vývoj internetových aplikací.

# První týden (3-9.10.2016)
* Založen repozitář zde na GitHubu
* Prostudování a instalace Node.js a Express.
* Vymýšlení tématu semestrální práce.

## Téma semestrální práce
<img src="https://github.com/matyapav/VIA_semestral_work/blob/master/images/ivebeentherelogo.png" alt="Logo" width="200" height="70"><br>
Rozhodl jsem se vytvořit aplikaci s pracovním názvem I've been there, kde se uživateli zobrazí na mapě restaurace a podobné podniky v jeho okolí (radius si specifikuje uživatel sám), o kterých si může zobrazit info a označit je, že už v nich byl, popřípadě si k nim přidat poznámku. Rád bych, aby taky viděl, kdo z jeho přátel navštívil stejný podnik. Uživatel se tedy bude muset registrovat a přihlásit.

### Která API zastanou výše zmíněné funkce
* Google Maps API - zobrazení mapy, vyhledání restaurací v daném okolí a jejich vyznačení na mapě.
* Facebook API - login, přátelé
* Moje API - označení místa, přidání poznámky, výpis navštívených míst, user management

# Druhý týden (10-16.10.2016)
* Základní vzhled webové stranky, která využívá API
* Implementace funkcí používajících Google Maps API
* Zprovoznění Facebook Loginu. Na to už nestačil vývoj na localhostu, proto jsem vytvořil GitHub page https://matyapav.github.io/VIA_semestral_work/ na které web běží.

# Třetí týden (17-23.10.2016)
* Studium Expressu a tvoření vlastního API

#Čtvrtý týden (24.10-30.10.2016)
* Rozběhnutí Node.js aplikace s Expressem na Openshiftu (https://ivebeenthereapi-matyapav.rhcloud.com)
* Appka využívá MongoDB, administrace skrz RockMongo
* Implementace CRUD pro usera
* FB login nyní vytvoří nového usera v DB pokud ještě neexistuje (podle shodnosti emailu)

#Pátý týden (1.11-6.11.2016)
* Oprava chování FB loginu (nyní pokud je user přihlášen při refreshi zůstává přihlášen a obdobně s odhlášením)
* Mírné stylování stránky

#Šestý týden (7.11-13.11.2016)
* Databázový model pro Místo
* Cesty pro CRUD operace nad místem
* Funkcionality pro připojení místa k uživateli a odpojení místa od uživatele

#Sedmý týden (14.11 - 20.11.2016)
* Pauza

#Osmý týden (21.11 - 27.11.2016)
* Pauza

#Devátý týden (28.11.2016 - 4.12.2016)
* Implementováno přidání a zobrazení poznámek
* Zobrazení FB přátel, kteří navštívili dané místo
* Tvorba loga pro appku
* Stylování
* Code refactoring
* Testování první "finální" verze

#Desátý týden (5.12.2016 - 11.12.2016)
* Pauza

#Jedenáctý týden (12.12.2016 - 18.12.2016)
* Drobné kosmetické úpravy
* Přidání dalších typů míst k vyhledání