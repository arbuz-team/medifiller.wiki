Zmienne komunikacji POST/JSON:
* **\_\_content\_\_** - pobiera zawartość strony, treść wewnętrzną. Jest dopełnieniem zapytania GET pod prawie każdy adres.
* **\_\_form\_\_** - waliduje przesłany formularz i zwraca informacje zwrotną podsyłając adres przekierowań.
* **\_\_exist\_\_** - zwraca w JSON odpowiedź, czy istnieje w bazie danych wartość dla danego pola.
* **\_\_edit\_\_** - edytuje wartość wskazanego pola. Zwraca w JSON odpowiedź, czy bezbłędnie.
* **\_\_delete\_\_** - usuwa rekord z bazy danych o wskazanym ID w tym polu.
* **\_\_url\_\_** - zawiera adres url przekierowania (zazwyczaj na stronę komunikatów).
* **\_\_message\_\_** - zawiera komunikat.

Dla wielokrokowych formularzy:
* **\_\_step_name\_\_** - informuje, który krok został wykonany. W miejsce "name" wpisywana jest wybrana nazwa dla aktualnego kroku.