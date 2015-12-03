#Menda

Zespół: Kamila Lis, Kinga Staszkiewicz, grupa 3AR
<br> <br> 
### I Konstrukcja
<p align="justify">    Robot jest niewielki, zbudowany zwarcie, tak, by masę skoncentrować na dość niewielkiej przestrzeni i zapewnić mu zwinność. Dla zagwarantowania stabilności kostka EV3 (po włożeniu akumulatorów najcięższy element konstrukcji) umocowana jest bezpośrednio nad kołami w sposób umożliwiający szybkie odpięcie i wymianę baterii. Silniki umieszczone są z tyłu robota i napędzają koła niezależnie. Przód podpierany jest przez parę biernych kulek sferycznych (trolej) w celu możliwie dużego zmniejszenia tarcia. 
<br>    Do rozpoznawania linii służą przymocowane równolegle na przedzie robota czujniki światła i&nbsp;koloru. Ich położenie względem kół zapewnia kompromis pomiędzy szybką reakcją na ostre kąty a dokładnym śledzeniem linii. Czujniki zostały ustawione równolegle w takiej odległości od siebie, by każdy z nich mógł obserwować zewnętrzną krawędź linii i na tyle nisko, na ile pozwala na to konstrukcja (w celu jak najlepszego odczytu). Czujnik koloru znajduje się po lewej stronie, natomiast czujnik światła po prawej. Takie ustawienie zapewnia nam możliwość płynnego sterowania i łatwego warunku przejazdu przez skrzyżowanie. W celu późniejszej możliwości odnoszenia się do wartości odczytów koloru białego i czarnego, przed rozpoczęciem jazdy wczytywane są kolejno te wartości.
<br>    Na przodzie robota, równolegle do podłoża, znajduje się sonar mający za zadanie wykryć przeszkodę i tym samym zapoczątkować algorytm wymijania. Aby zapewnić stuprocentowość zauważania przeszkody o dowolnej wysokości został on umieszczony stosunkowo nisko. </p>
<br>
### II Oprogramowanie
<p align="justify">Robot został zaprogramowany w języku Python. 
<br>    Podstawą algorytmu sterowania jest regulacja PID. Prędkość podawana na silnik jest zależna od różnic korekcji liczonych oddzielnie dla obu kół. W ten sposób robot śledzi dokładnie obie krawędzie linii i szybko reaguje na pojawiający się w przypadku zakrętów uchyb. 
<br>    Dodatkowo zaimplementowana została funkcja zapewniająca powrót na linię po jej zgubieniu. Polega ona na zapamiętywaniu, którym czujnikiem, jako ostatnim robot przekroczył linię. W ten sposób po wyjechaniu na białą powierzchnię robot będzie skręcał w odpowiednią stronę, natomiast w przypadku odczytywania przez oba czujniki wartości czarnej czytana korekcja nie różni się i dzięki temu robot jest w stanie przejechać prosto przez skrzyżowanie.</p>
<br>
###III Schemat blokowy algorytmu
<br>![](https://scontent-arn2-1.xx.fbcdn.net/hphotos-xap1/v/t34.0-12/12309215_770460703076771_106393026_n.jpg?oh=a19017970f497a8bc3a4ca9321a75df0&oe=5663513D)
<br><br>
###IV Zdjęcia robota
<br>Widok robota z boku:
![Widok robota z boku](https://scontent-arn2-1.xx.fbcdn.net/hphotos-xal1/v/t35.0-12/12343162_1072360952809094_1395140676_o.jpg?oh=4990d49ae7a1e0f6cd3747f28fbf29dc&oe=56634957)
<br><br>Widok robota z dołu:
![Widok robota z dołu](https://scontent-arn2-1.xx.fbcdn.net/hphotos-xat1/v/t35.0-12/12343140_1072360946142428_1791534352_o.jpg?oh=c4f2fbc47fff9040c07ef357b34b2ba7&oe=566329B6)
<br><br>Widok robota z przodu:
![Widok robota z przodu](https://scontent-arn2-1.xx.fbcdn.net/hphotos-xtl1/v/t35.0-12/12334198_1072360956142427_1595419975_o.jpg?oh=c5dd11ce29eddda83675fb8373fdf314&oe=56626F3F)
<br><br>Widok robota z tyłu:
![Widok z tyłu robota](https://scontent-arn2-1.xx.fbcdn.net/hphotos-xpt1/v/t35.0-12/12318191_1072362792808910_889002855_o.jpg?oh=80368e65b42e5cd1cdc9eba2094a31a3&oe=56635312)

### V Filmik z przykładowym przejazdem robota po trasie
[![Pierwsze kroki Mendy](https://scontent-arn2-1.xx.fbcdn.net/hphotos-xfp1/v/t35.0-12/12334013_1072409752804214_1571268485_o.jpg?oh=57daab07e57fe865bbce909545fa8ecf&oe=566301E2)](https://youtu.be/R_y5X6WZiBI "Pierwsze kroki Mendy")