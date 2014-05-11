Wersja gildii 0.3 ([przejrzyj zmiany](https://github.com/grzegorz2047/OpenGuild2047/wiki/Update-0.3)) wprowadza nam moduł Hardcore. Idealny na serwery typu Hardcore! Śmierć gracza zapisuje się w bazie danych (MySQL/SQLite).

### Konfiguracja modułu _Hardcore_ w pliku konfiguracyjnym
Przejdźmy do pliku konfiguracyjnego `config.yml`.
Za moduł odpowiadają linijki od 27 do 30.

* `enabled` Jeżeli na `true` bany po śmierci zostaną włączone. Jeżeli na `false` bany po śmierci będą wyłączone
* `ban-time` Czas trwania bana. Podaje się według formatu `czas``format`. Dostępne formaty to `s` - sekundy, `m` - minuty, `h` - godziny, `d` - dni. Przykłady: `30s` - 30 sekund, `10m` - 10 minut, `12h` - 12 godzin, `3d` - 3 dni.
* `kick-message` Wiadomość wyświetlana graczowi tuż po jego śmierci na tzw. "kick-screen". Ustaw wiadomość wyświetlaną graczowi, możesz używać kolorów poprzedzonych znakiem `&`. W tej wiadomości dostępna jest jedna zmienna - `%TIME` - czas pokazany w formacie `dzień-miesiąc-rok godzina:minuta`.
* `login-message` Wiadomość wyświetlana graczowi podczas próby zalogowania podczas jego śmierci (bana). Ustaw wiadomość wyświetlaną graczowi, możesz używać kolorów poprzedzonych znakiem `&`. W tej wiadomości dostępna jest jedna zmienna - `%TIME` - czas pokazany w formacie `dzień-miesiąc-rok godzina:minuta`.

### Uprawnienia oraz komendy
Moduł ten posiada uprawnienia oraz komendy. Pamiętaj! Dobrze rozpisane uprawnienia - dobry serwer!
* `openguild.hardcore.bypass` Ignorowanie bana. Gracz (w zasadzie admin/mod) ma możliwość wejścia na serwer nawet gdy ma bana za śmierć!
* `openguild.hardcore.unban` Dostęp do komendy `/gildia unban <gracz>` (w skrócie `/g ub <gracz>`). Komenda ta umożliwia odbanowanie gracza ze śmierci. Możliwość podpięcia pod na przykład ItemShop :)

***
<b>To wszystko!</b> <i>Czy chcesz przejść do [listy modułów](https://github.com/grzegorz2047/OpenGuild2047/wiki/Konfiguracja#modu%C5%82y)?</i>