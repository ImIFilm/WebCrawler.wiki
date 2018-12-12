### problemy:
* Stringi z _Query_ można trzymać w _SearchPattern_
* kwestia umieszczenia głębokości (sugestia, by głębokość znalazła się w _HtmlParser_, a nie _Query_)
* łamanie SRP: _Query_ reprezentuje to co w GUI, ale reprezentuje dwa aspekty: urle i głębokość i matchowanie
* warto dodać ostrzeżenie: "użytkowniku, zbliżasz się do gigabajta, strzeż się" przed memorystudio
* w _Crawlerze_ w _getDomain_ użyć URL a nie matchera (najlepiej URL z jsoup)
* w _Crawlerze_ nie używajmy _tmp_ - to słaba nazwa
* w _Crawlerze_ _evalQuery _ma problem jeśli znajdziemy tą samą stronę na innej głębokości 
* warto odświeżać GUI nie ciągle, ale co jakiś czas - czy mamy dobrze?

### dobre aspekty
* struktura obiektowa dobrze reprezentuje GUI