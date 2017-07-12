## Lista
* [auto form](#auto-form)
* [event button](#event-button)
* file converter
* hide form
* little form
* post button
* selected form
* tooltip
* validator


## Auto form
### Przeznaczenie
Auto form to formularz, który zależnie od typu jaki posiada przesyła automatycznie wartość swojego pola.

Dzielimy go na poniższe typy, które przesyłają wartość pola:
* domyślnie             - gdy wartość się zmieni lub zostanie wciśnięty enter,
* input[type=checkbox]  - gdy wartość się zmieni,
* `only_enter`          - tylko gdy zostanie wciśnięty enter,
* `always`              - po odpuszczeniu klawisza z klawiatury,
* `only_number_3`       - gdy naciśniesz klawisz numeryczny oraz długość wartości jest mniejsza lub równa 3.

### Jak używać?
Żeby formularz był typu `auto_form` musisz nadać rodzicowi formularza lub formularzowi klasę `auto_form` a następnie dodać do każdego pola, które ma być automatycznie przesłane klasę `auto_field`.
```html
<div class="searcher-searcher [auto_form]">
    <form [class="auto_form"] action="/searcher/" data-origin="filter" data-target="ground">
        <input class="input [auto_field]"
               type="text"
	       name="search"
	       placeholder="Search"
	       data-name="phrase" />
    </form>
</div>
```


## Event button
### Przeznaczenie
Event button to przycisk służący do uruchamiania [ogólnodostępnych wydarzeń](https://github.com/arbuz-team/medinox/wiki/Frontend:-Og%C3%B3lnodost%C4%99pne-wydarzenia) na stronie.

### Jak używać?
```html
<button class="[button] event_button [is-brown]"
        type="button"
        data-name="{wyjątkowa nazwa dla tego typu przycisku}"                     // Obowiązkowe
        data-reload="{nazwy głównych fragmentów strony oddzielone spacjami}"      // Opcjonalne
        data-redirect="{adres, na który zostanie przekierowany główny fragment}"  // Opcjonalne
        data-event="{ogólnodostępne wydarzenie np. 'plugins.close_cart'}">        // Opcjonalne
    Show changes
</button>
```
Event button może lecz nie musi być zwykłym guzikiem. Jest też możliwość, by przekształcić każdy inny element w event button.
```html
<div class="[button] event_button [is-brown]"
     data-name="{wyjątkowa nazwa dla tego typu przycisku}"                     // Obowiązkowe
     data-reload="{nazwy głównych fragmentów strony oddzielone spacjami}"      // Opcjonalne
     data-redirect="{adres, na który zostanie przekierowany główny fragment}"  // Opcjonalne
     data-event="{ogólnodostępne wydarzenie np. 'plugins.close_cart'}">        // Opcjonalne
    Show changes
</div>
```


## File converter
### Przeznaczenie
### Jak używać?
```html
```