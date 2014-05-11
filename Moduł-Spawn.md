W wersji gildii 0.5 został dodany moduł _Spawn_. Moduł ten zabezpiecza region Twojego spawna między innymi przez zakładaniem gildii. Moduł ten posiada jeden odpowiedni "region" który należy ustawić za teren spawna. Istnieje także możliwość zmiany wyświetlanej wiadomości podczas próby założenia gildii w tym terenie. Zabezpieczenie jest zakładane od bedrocka (poziom 0) do końca mapy (poziom 256).

### Konfiguracja modułu _Spawn_ w pliku konfiguracyjnym
Przejdźmy do pliku konfiguracyjnego `config.yml`.
Za moduł odpowiadają linijki od 11 do 14.

* `location-max` Jest to lista. Należy ją ustawić według wzoru `[Świat, maksymalna pozycja X regionu, maksymalna pozycja Y regionu]`. Przykład (region ma rozmiar 100x100): `location-max: [survival, 134, -568]`
* `location-min` Jest to lista. Należy ją ustawić według wzoru `[Świat, minimalna pozycja X regionu, minimalna pozycja Y regionu]`. Przykład (region ma rozmiar 100x100): `location-min: [survival, 34, -668]`

**File wideo na temat zakładania regionu modułu Spawn już wkrótce!**
***
<b>To wszystko!</b> <i>Czy chcesz przejść do [listy modułów](https://github.com/grzegorz2047/OpenGuild2047/wiki/Konfiguracja#modu%C5%82y)?</i>