Zmienne komunikacji POST/JSON:
* **\__content__** - pobiera zawartość strony, treść wewnętrzną. Jest dopełnieniem zapytania GET pod prawie każdy adres.
* **\__form__** - waliduje przesłany formularz i zwraca informacje zwrotną podsyłając adres przekierowań.
* **\__exist__** - zwraca w JSON odpowiedź, czy istnieje w bazie danych wartość dla danego pola.
* **\__url__** - zawiera adres url przekierowania (zazwyczaj na stronę komunikatów).
* **\__error__** - zawiera komunikat o błędzie.
* **\__message__** - zawiera komunikat.

Dla wielokrokowych formularzy:
* **\__step_<name>__** - informuje, który krok został wykonany. W miejsce <name> wpisywana jest wybrana nazwa dla aktualnego kroku.