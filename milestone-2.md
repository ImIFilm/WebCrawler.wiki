### lista funkcjonalności programu:
* pobranie strony
* posiekanie na zdania
* poszukanie pasujących
* poszukanie linków
* poukładanie wszystkiego


### problem RegexCreatora:
można szukać zdań, które zawierają sentencePattern i tych, które zawierają forbiddenWords i potem wybrać tylko to, co spełnia warunek pierwszy, ale nie spełnia drugiego. Rozwiązanie problemu może być pewnym ułatwieniem, ale jest opcjonalne

Można mieć osobną klasę z Patternem i wrzucamy do niego zdanie i on za pomocą regexpCreator mówi czy pasuje czy nie. I to jest kwestia bardzo ważna i do zrobienia

i przez to Formatter słuzy nam tylko do dzielenia na zdania. Dostaje stringa.
A Parser dostaje URLa i zwraca arraylistę tekstów

lepiej zrobić fasadę, która będzie miała pod sobą: Parser (daje mu URLa, a on ściąga i zwraca stronę), Formatter (kroi stronę na zdania i je zwraca np. w formie arrayListy) i Pattern (który decyduje czy w zdaniu jest pattern, a on swoją drogą jeszcze robi koniunkcję warunków żeby jedno było spełnione i drugie żeby na pewno nie)

ma t wyglądać mniej więcej tak:
![](https://github.com/ImIFilm/WebCrawler/blob/master/fasada.jpg)

### Zadanie domowe:
* refactroring wedle tego co na górze
* zmienić diagram klas
* dodać możliwość różnych stron
* ogarnąć to, żeby nie ściąg 10 razy tej samej strony
* crawler będzie trzymał listy
* zmienić stronę na wiki o tym jak działa Crawler

wątpliwości:
* czy znajdowanie linków i parsowanie strony to powinny być dwie klasy, czy jedna jako funkcjonalność parsingu

Aktualny diagram klas:
![](https://github.com/ImIFilm/WebCrawler/blob/master/ProjectSchema2_validator.jpg)