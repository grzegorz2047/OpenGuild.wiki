Nastąpiła aktualizacja 0.5

### Zmiany
* Dodano sprawdzanie wersji silnika.
* Po założeniu gildii tworzy się [bedrock](http://minecraft-pl.gamepedia.com/Ska%C5%82a_macierzysta) oraz [jajko enderdragona](http://minecraft-pl.gamepedia.com/Jajo_Smoka).
* Naprawiono chat gdy gracz nie był w żadnej gildii.
* Dodano lokalny chat gildii przy komendzie `/team <wiadomość...>` lub/i `/t <wiadomość...>`.
* Usunięto bug z próbą generowania pliku `players.yml`.
* Dodano system modułów - [pokaż ich listę](https://github.com/grzegorz2047/OpenGuild2047/wiki/Konfiguracja#modu%C5%82y).
* Od teraz zbędne słuchacze w pluginie nie nie będą się już włączać przez to plugin jest bardziej zoptymalizowany.
* Od teraz ustawienie `file-dir` w `config.yml` jest już działające.
* Dodano skróty do komendy `/guild`. Są to `/og` oraz `/openguild`.
* Dodano możliwość odbanowania gracza ze śmierci komendą `/g unban <gracz>` - w skrócie `/g ub <gracz>`.
* Wszystkie wiadomości związane z bazą danych (MySQL oraz SQLite) zostały przetłumaczone na język angielski.
* Dodano stronę pomocy dla operatora serwera pod komendą `/g pomoc admin` - w skrócie `/g ? admin`. Komenda ukrywa także komendy z wyłączonych modułów.
* Przed każdą wiadomością dodano prefix `[OpenGuild]`.
* Naprawiono tagi nad głowami.
* Naprawiono bug który pokazywał tzw "Usage" komendy po jej wykonaniu.
* Zmieniono system zapraszania. Stary: gracz zaprasza, gildia akceptuje. Nowy: gildia zaprasza, gracz akceptuje.
* Dodano komendę `/g list` pokazującą listę wszystkich gildii na serwerze.
* Dodano komendę `/g czlonkowie` pokazującą listę wszystkich członków Twojej gildii.
* Dodano komendę `/g itemy` pokazującą listę wszystkich wymaganych itemów na gildię. Komenda zlicza także wszystkie materiały które posiadasz w ekwipunku!
* Dodanie informacji do gracza gdy wszedł na teren obcej gildii.
* Dodanie informacji do członków gildii, gdy nieznajoma osoba weszła na jej cuboid.
* Dodano dźwięk do członków gildii, gdy nieznajoma osoba weszła na jej cuboid.
* Po zamknięciu gildii [jajko enderdragona](http://minecraft-pl.gamepedia.com/Jajo_Smoka) wraz z [bedrockiem](http://minecraft-pl.gamepedia.com/Ska%C5%82a_macierzysta) zostaje usunięte.
* Dodano globalne wiadomości gdy gracz założy gildię, dołączy do gildii, wyjdzie z gildii, zamknie gildię, zostanie wyrzucony z gildii oraz gdy zostaje liderem gildii.
* Dodano sprawdzanie istnienia gildii z ignorancją wielkości liter.
* Dodano trochę uprawnień. Zobacz [ich listę](https://github.com/grzegorz2047/OpenGuild2047/blob/master/src/main/resources/permissions.txt).
* Logi gdy gracz (operator z uprawnieniem) integruje w teren gildii.
* Dodano nowe ustawienie `notify-permission` w pliku `config.yml`.
* Naprawiono bug z wyrzucaniem samego siebie (lidera) z gildii.
* Naprawiono pokazywanie "usage"ów przy /g pomoc.
* Dodano wstępne API pluginu.

***
* **Pamiętaj, aby zregenerować Twój plik z wiadomościami oraz config.yml!**

* **Przeładowywanie serwera (tzw "reload") nie jest wspomagany!**

***
### **[Pobierz OpenGuild2047 v0.5](https://github.com/grzegorz2047/OpenGuild2047/releases/tag/0.5)**