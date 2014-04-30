OpenGuild2047 posiada własny system cuboidów. Cuboidy zakładają się automatycznie po założeniu gildii i są permanentne. Oznacza to, że nie da się go przenieść. Planujemy możliwość powiększania cuboidów za odpowiednie itemy.

### Konfiguracja cuboidów w pliku konfiguracyjnym
Przejdźmy do pliku konfiguracyjnego `config.yml`.
Za cuboidy odpowiadają linijki od 10 do 25.

* `min-radius` Minimalny promień cuboida. Jest to domyślnie przyznawany promień po założeniu gildii.

* `max-radius` Maksymalny możliwy promień cuboida. Jest to granica powiększania przez <i>/g powieksz</i>

* `canenterarea` Obce gildie nie mogą wejść na teren nie-sojuszniczej gildii.

* `extra-protection` Jeżeli chcesz aby na cuboidach były chronione skrzynki/drzwi/piecyki przed otwieraniem przez obcych graczy ustaw tą opcję na `true`. Inaczej na `false`.

* `item-types` Lista itemów którymi można zniszczyć blok na terenie obcej gildii. Lista itemów wygląda dla przykładu tak `item-types: [DIAMOND_PICKAXE, IRON_PICKAXE]`. Nazwy itemów <b>musza</b> pochodzić [stąd](http://jd.bukkit.org/rb/apidocs/org/bukkit/Material.html).

* `damage` Siła zadawana itemowi podczas niszczenia bloku. Jeżeli ustawisz `0`, funkcja niszczenia bloków na terenie obcej gildii zostanie wyłączona.
***
<b>To wszystko!</b> <i>Czy chcesz przejść do trybu hardcore?</i>