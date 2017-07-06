# Jak to działa?
W modelu bazy danych zapisana jest informacja dotycząca położenia istniejącego rekordu (position) oraz przesunięcia względem niego (direction).
## Model:
Model bazy danych musi dziedziczyć po klasie `Abstract_Model`
## View:
Zarządzanie elementami odbywa się poprzez klasę `Position_Manager`. Należy utworzyć obiekt tej klasy, a następnie wykorzystać jedną z dostępnych opcji:
* Insert_Element(model, new_object):
  ### Parametry:
  * **model** - Model bazy danych, na którym ma zostać wykonana operacja
  * **new_object** - nowy obiekt, który ma zostać dodany do bazy danych
  ### Opis:
  Z pobranych danych z obiektu (position, direction) edytuje położenie wszystkich obiektów modelu ustawiając odpowiednio położenie nowego obiektu