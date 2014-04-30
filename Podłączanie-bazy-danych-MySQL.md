W obecnej wersji do zapisywania wszelkich danych wymagana jest baza MySQL. Planujemy dodanie zapisywania informacji w lokalnych plikach.

### Instalacja bazy
Jeżeli posiadasz serwer VPS typu "Hosting serwera Minecraft" możesz pominąć ten krok.
Przed przystąpieniem do podłączania musisz posiadać bazę danych [MySQL](http://www.mysql.com/downloads/) (najlepiej najnowszą). Śledź [następne kroki](http://dev.mysql.com/doc/refman/5.1/en/linux-installation.html). Domyślnym kontem będzie `root` o haśle `password`. Zaleca się stworzenie nowego konta z ograniczonymi uprawnieniami, zaś to o zmianę hasła (najlepiej jakieś generowane).

### Konfiguracja bazy w pliku konfiguracyjnym
Jeżeli już posiadasz bazę danych MySQL czas pobrać plik konfiguracyjny pluginu poprzez FTP (lub SFTP przy SSH).
W configu za bazę odpowiedzialne są (linijki 40 - 41):
> \# Ustaw styl zapisywania danych; dostepne opcje to MYSQL oraz FILE

> database: MYSQL

oraz (linijki 48 - 57)
> \# Twoj adres bazy danych

> adres: test.pl

> \# Twoja nazwa bazy danych

> baza-danych: openguild

> \# Twoj login do bazy danych

> login: user

> \# Twoje haslo do bazy danych

> haslo: passy321

> \# Informowanie w konsoli serwera o wszystkich komendach do bazy MySQL

> debug: false

Pamiętaj, że `database` musi być ustawione na `MYSQL` (jak pokazano to wyżej oraz jest to domyślne).

* `adres` Adres Twojej bazy danych. Jeżeli posiadasz maszynę dedykowaną lub VPS jest to najczęściej `localhost`. Jeżeli posiadasz serwer VPS typu "Hosting serwera Minecraft" adres do bazy dostaniesz podczas zakupu usługi.

* `baza-danych` Nazwa Twojej bazy danych. Jeżeli posiadasz maszynę dedykowaną lub VPS zaleca się stworzenie nowej bazy danych komendą `CREATE DATABASE openguild;` - w tym przypadku tej linijki nie zmieniamy. Jeżeli posiadasz serwer VPS typu "Hosting serwera Minecraft" nazwę bazy dostaniesz podczas zakupu usługi.

* `login` Login czyli nazwa użytkownika do bazy. Jeżeli posiadasz maszynę dedykowaną lub VPS nie zaleca się używania konta `root` ze względu na nielimitowane uprawnienia. Jeżeli posiadasz serwer VPS typu "Hosting serwera Minecraft" nazwę użytkownika dostaniesz podczas zakupu usługi (najczęściej jest taka sama nazwa jak bazy danych).

* `haslo` Hasło do tego konta do bazy danych. Jeżeli posiadasz serwer VPS typu "Hosting serwera Minecraft" hasło dostaniesz podczas zakupu usługi (najczęściej jest takie samo hasło jak to do Twojego konta na hostingu).

* `debug` Tą linijkę pozostaw na `false`.
***
<b>To wszystko!</b> <i>Czy chcesz przejść do [konfiguracji cuboidów](https://github.com/grzegorz2047/OpenGuild2047/wiki/Cuboidy) pluginu?</i>