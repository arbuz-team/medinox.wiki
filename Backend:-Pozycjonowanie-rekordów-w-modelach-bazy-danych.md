# Jak to działa?
W modelu bazy danych zapisana jest informacja dotycząca położenia istniejącego rekordu (position) oraz przesunięcia względem niego (direction).
## Model:
Model bazy danych musi dziedziczyć po klasie `Abstract_Model`
## View:
Zarządzanie elementami odbywa się poprzez klasę `Position_Manager`. Należy utworzyć obiekt tej klasy, a następnie wykorzystać jedną z dostępnych opcji:

***

### Insert_Element(model, new_object):
#### Parametry:
* **model** - Model bazy danych, na którym ma zostać wykonana operacja
* **new_object** - nowy obiekt, który ma zostać dodany do bazy danych
#### Opis:
Z pobranych danych z obiektu (position, direction) edytuje położenie wszystkich obiektów modelu ustawiając odpowiednio położenie nowego obiektu - w skrócie, wciska nowy element w miejsce określone w nowym obiekcie.

***

### Button_Service(model):
#### Parametry:
* **model** - Model bazy danych, na którym ma zostać wykonana operacja
#### Opis:
Zarządza operacjami usuwania i przesuwania elementów wybranego modelu. `__button__` zawiera jedną z wartości: delete, move_up, move_down; a element na którym ma zostać wykonana operacja jest przesłana w zmiennej `value` w postaci klucza głównego.

***

### Get_Direction():
#### Opis:
Otrzymuje zmienną `direction` (other_value) i zwraca enum klasy Direction.

***

### Change_Position(model, position, move=Direction.NONE):
#### Parametry:
* **model** - Model bazy danych, na którym ma zostać wykonana operacja
* **position** - Pozycja elementu do przesunięcia (unique - get object)
* **move** - Kierunek, w którą stronę przesunąć element 
#### Opis:
Zmienia położenie elementu o podanej pozycji 

***
