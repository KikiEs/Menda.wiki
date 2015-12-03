#Menda

Zespół: Kamila Lis, Kinga Staszkiewicz, grupa 3AR
<br> <br> 
### I Konstrukcja
<p align="justify">    Robot jest niewielki i zbudowany w sposób zwarty. Jego masa skoncentrowana jest w większości na niewielkiej przestrzeni, co zapewnia mu większą zwrotność i mu zwinność. 
<br>Dla zagwarantowania stabilności kostka EV3, która po włożeniu akumulatorów jest najcięższym elementem konstrukcji, jest umocowana bezpośrednio nad kołami. Takie umiejscowienie kostki pozwala dodatkowo na jej szybkie odpięcie i łatwą wymianę baterii. 
<br>Dwa silniki umieszczone są równolegle w stosunku do siebie z tyłu robota. Koła są przez nie napędzane niezależnie. Z powodów konstrukcyjnych serwomechanizmy zostały umieszczone w robocie "tył naprzód". 
<br>Przód konstrukcji opiera się na prze biernych kulek sferycznych umieszczony symetrycznie względem osi symetrii robota. Zastosowane kulki pozwalają na możliwie duże zmniejszenia tarcia (zwłaszcza w porównaniu z płozami, które wykorzystywałyśmy na pierwszym etapie konstrukcji). 
<br>    Do rozpoznawania linii służą przymocowane równolegle na przedzie robota czujniki światła i&nbsp;koloru. Ich położenie względem kół zapewnia kompromis pomiędzy szybką reakcją na ostre kąty a dokładnym śledzeniem linii. Czujniki zostały ustawione równolegle w takiej odległości od siebie, by każdy z nich mógł obserwować zewnętrzną krawędź linii i na tyle nisko, na ile pozwala na to reszta konstrukcji. Rozstawienie czujników zostało wybrane metodą eksperymentalną. Obecne zapewnia optymalny, najlepszy do uzyskania przy zastosowanej przez nas budowie, odczyt z czujników. Czujnik koloru znajduje się po lewej, natomiast czujnik światła po prawej stronie robota. Takie ustawienie zapewnia możliwość płynnego sterowania robotem zarówno podczas jazdy po prostej linii, jak i łatwego do zaimplementowania przejazdu przez skrzyżowanie. 
<br>    Na przedzie robota, równolegle do podłoża, znajduje się także czujnik podczerwieni, który ma za zadanie wykryć na trasie ewentualną przeszkodę w celu rozpoczęcia manewru omijania. Aby zapewnić możliwie dużą skuteczność zauważania przeszkody o dowolnej wysokości, został on umieszczony stosunkowo nisko. </p>
<br>
### II Oprogramowanie
<p align="justify">Robot został zaprogramowany w języku Python. 
<br>    Podstawą algorytmu sterowania jest regulacja PID. Prędkość podawana na silnik jest zależna od różnic korekcji liczonych oddzielnie dla obu kół. W ten sposób robot śledzi dokładnie obie krawędzie linii i szybko reaguje na pojawiający się w przypadku zakrętów uchyb. 
<br>    Dodatkowo zaimplementowana została funkcja zapewniająca powrót na linię po jej zgubieniu. Polega ona na zapamiętywaniu, którym czujnikiem, jako ostatnim robot przekroczył linię. W ten sposób po wyjechaniu na białą powierzchnię robot będzie skręcał w odpowiednią stronę, natomiast w przypadku odczytywania przez oba czujniki wartości czarnej czytana korekcja nie różni się i dzięki temu robot jest w stanie przejechać prosto przez skrzyżowanie.</p>
<br>
###III Schemat blokowy algorytmu
<br>![](https://scontent-arn2-1.xx.fbcdn.net/hphotos-xpa1/v/l/t34.0-12/12346893_773366979452810_661396870_n.jpg?oh=a9d5aafe9df6890f27e3eba61cd86a90&oe=566239B2)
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