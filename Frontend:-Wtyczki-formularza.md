[Cofnij](https://github.com/arbuz-team/medinox/wiki/Frontend:-Spis-tre%C5%9Bci)

## Lista
* [auto form](#auto-form)
* [event button](#event-button)
* [file converter](#file-converter)
* [little form](#little-form)
* [post button](#post-button)
* [selected form](#selected-form)
* [tooltip](#tooltip)
* [validator](#validator)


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
<div class="file_shell">

    <!-- pole trzymające plik - jest niewidoczne -->
    <input class="input" 
           type="file"
           autofocus="false" 
           id="id_image" 
           name="image" >

    <!-- Przycisk, za pomocą którego otwierasz okno do wybrania pliku -->
    <button class="button" type="button">Select file</button>
    <div class="status">{{ field.errors }}</div>

    <!-- Pole, gdzie trafia plik skonwertowany do base64 - jest niewidoczne -->
    <input class="input"  
           type="text"
           autofocus="false" 
           hidden="true" 
           id="id_image_base64" 
           name="image_base64">

    &nbsp;or&nbsp;

    <!-- Pole, gdzie można podać url do zdjęcia -->
    <input class="input" 
           type="text" 
           autofocus="false" 
           id="id_image_url" 
           name="image_url" 
           placeholder="Paste image URL">
    <div class="status">{{ field.errors }}</div>

    <!-- Jeśli zdjęcia zostały już dodane to poniżej pokazują się ich miniaturki z możliwością usunięcia -->
    {% if image %}
        <div class="file-list">

            <div class="file-tile">
                <div class="file-tile-content">
                    <img class="file-tile-image" data-src="{{ image.url }}" src="/static/img/pixel.png" alt="image">

                    <div class="file-tile-remove fill-abs">
                        <button class="button is-icon" type="button">
                            <span class="button-icon img-waste_bin-64"> &nbsp; </span>
                        </button>
                    </div>
                </div>

                <div class="file-tile-title">{{ image.name }}</div>
            </div>

        </div>
    {% endif %}
</div>
```


## Little form
### Przeznaczenie

### Jak używać?
```html
<div class="little_form" 
     data-origin="little" 
     data-reload="{nazwy głównych fragmentów strony oddzielone spacjami}"      // Opcjonalne
     data-redirect="{adres, na który zostanie przekierowany główny fragment}"  // Opcjonalne
     data-event="{ogólnodostępne wydarzenie np. 'plugins.close_cart'}">        // Opcjonalne

    <input class="input"
           type="text"
           data-name="{{ form_name }}"
           placeholder="Name for new {{ form_name }}">

    <button class="button" type="button">Create</button>

</div>
```


## Post button
### Przeznaczenie

### Jak używać?
```html
<button class="[button] post_button"
        type="button"
        data-name="change_something"         // Obowiązkowe - wyjątkowa nazwa dla tego typu przycisku

        // Wartości przesyłane POSTem
        data-action="change"                 // Opcjonalne - tekst przesyłany w zmiennej POST o nazwie '__button__' 
        data-value="wartosc"                 // Opcjonalne - tekst przesyłany w zmiennej POST o nazwie 'value'
        data-other_1="zmienna_1:wartosc_1"   // Opcjonalne - nazwa zmiennej POST oraz jej wartość po dwukropku
        data-other_2="zmienna_2:wartosc_2"   // Opcjonalne - jak wyżej
        data-other_3="zmienna_3:wartosc_3"   // Opcjonalne - jak wyżej

        // Poniższe czynności zostaną wykonane po otrzymaniu poprawnej odpowiedzi od serwera
        data-reload="ground header"          // Opcjonalne - nazwy głównych fragmentów strony oddzielone spacjami
        data-redirect="/payment/"            // Opcjonalne - adres, na który zostanie przekierowany fragment 'ground'
        data-event="plugins.close_cart">     // Opcjonalne - ogólnodostępne wydarzenie
    Prev page
</button>
```
lub
```html
<div class="[button] post_button"
     data-name="change_something"         // Obowiązkowe - wyjątkowa nazwa dla tego typu przycisku

     // Wartości przesyłane POSTem
     data-action="change"                 // Opcjonalne - tekst przesyłany w zmiennej POST o nazwie '__button__' 
     data-value="wartosc"                 // Opcjonalne - tekst przesyłany w zmiennej POST o nazwie 'value'
     data-other_1="zmienna_1:wartosc_1"   // Opcjonalne - nazwa zmiennej POST oraz jej wartość po dwukropku
     data-other_2="zmienna_2:wartosc_2"   // Opcjonalne - jak wyżej
     data-other_3="zmienna_3:wartosc_3"   // Opcjonalne - jak wyżej

     // Poniższe czynności zostaną wykonane po otrzymaniu poprawnej odpowiedzi od serwera
     data-reload="ground header"          // Opcjonalne - nazwy głównych fragmentów strony oddzielone spacjami
     data-redirect="/payment/"            // Opcjonalne - adres, na który zostanie przekierowany główny fragment
     data-event="plugins.close_cart">     // Opcjonalne - ogólnodostępne wydarzenie
    Prev page
</div>
```


## Selected form
### Przeznaczenie

### Jak używać?
```html
```


## Tooltip
### Przeznaczenie

### Jak używać?
```html
```


## Validator
### Przeznaczenie

### Jak używać?
```html
```