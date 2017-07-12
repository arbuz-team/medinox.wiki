# Przyciski

### Lista
* auto_form
* event_button
* file_converter
* hide_form
* little_form
* post_button
* selected_form
* tooltip
* validator


## Event button
### Przeznaczenie
Event button to przycisk służący do uruchamiania [ogólnodostępnych wydarzeń](https://github.com/arbuz-team/medinox/wiki/Frontend:-Og%C3%B3lnodost%C4%99pne-wydarzenia) na stronie.

### Jak używać?
```
<button class="[button] event_button [is-brown]"
        type="button"
        data-name="{wyjątkowa nazwa dla tego typu przycisku}"
        data-reload="{nazwy głównych fragmentów strony oddzielone spacjami}"
        data-redirect="{adres, na który zostanie przekierowany główny fragment}"
        data-event="{ogólnodostępne wydarzenie np. 'plugins.close_cart'}">
    Show changes
</button>
```
