#Menda

Zespół: Kamila Lis, Kinga Staszkiewicz, grupa 3AR
<br> Zajęcia: laboratorium z przedmiotu "Wstęp do robotyki", realizacja 15Z
<br> <br> 
### I Konstrukcja
<p align="justify">    Robot jest niewielki i zbudowany w sposób zwarty. Jego masa skoncentrowana jest w większości na niewielkiej przestrzeni, co zapewnia mu większą zwrotność i mu zwinność. 
<br>Dla zagwarantowania stabilności kostka EV3, która po włożeniu akumulatorów jest najcięższym elementem konstrukcji, jest umocowana bezpośrednio nad kołami. Takie umiejscowienie kostki pozwala dodatkowo na jej szybkie odpięcie i łatwą wymianę baterii. 
<br>Dwa silniki umieszczone są równolegle w stosunku do siebie z tyłu robota. Koła są przez nie napędzane niezależnie. Z powodów konstrukcyjnych serwomechanizmy zostały umieszczone w robocie "tył naprzód". 
<br>Przód konstrukcji opiera się na parze biernych kulek sferycznych umieszczony symetrycznie względem osi symetrii robota. Zastosowane kulki pozwalają na możliwie duże zmniejszenia tarcia (zwłaszcza w porównaniu z płozami, które wykorzystywałyśmy na pierwszym etapie konstrukcji). 
<br>    Do rozpoznawania linii służą przymocowane równolegle na przedzie robota czujniki światła i&nbsp;koloru. Ich położenie względem kół zapewnia kompromis pomiędzy szybką reakcją na ostre kąty a dokładnym śledzeniem linii. Czujniki zostały ustawione równolegle w takiej odległości od siebie, by każdy z nich mógł obserwować zewnętrzną krawędź linii i na tyle nisko, na ile pozwala na to reszta konstrukcji. Rozstawienie czujników zostało wybrane metodą eksperymentalną. Obecne zapewnia optymalny, najlepszy do uzyskania przy zastosowanej przez nas budowie, odczyt z czujników. Czujnik koloru znajduje się po lewej, natomiast czujnik światła po prawej stronie robota. Takie ustawienie zapewnia możliwość płynnego sterowania robotem zarówno podczas jazdy po prostej linii, jak i łatwego do zaimplementowania przejazdu przez skrzyżowanie. 
<br>    Na przedzie robota, równolegle do podłoża, znajduje się także czujnik podczerwieni, który ma za zadanie wykryć na trasie ewentualną przeszkodę w celu rozpoczęcia manewru omijania. Aby zapewnić możliwie dużą skuteczność zauważania przeszkody o dowolnej wysokości, został on umieszczony stosunkowo nisko. </p>
<br>
### II Algorytm
<p align="justify">Robot został zaprogramowany w języku Python. Możliwe było także programowanie w języku C++, jednak z powodu stosunkowo długiego czasu kompilacji programów, a co za tym idzie opóźniania pracy, zdecydowałyśmy się na Pythona. 
<br>    Podstawą algorytmu sterowania jest regulacja PID. Dobrane przez nas eksperymentalnie nastawy regulatora proporcjonalno-całkująco-różniczkującego pozwalają na szybką stabilizację robota podczas jazdy po prostej linii i niewielkich łukach. Po wielu próbach dobrania nastaw, przy których robot pokonywałby całą trasę sterowany jedynie za pomocą regulatora PID, zdecydowałyśmy, iż za pokonywanie zakrętów pod kątem prostym nie będzie odpowiadać bezpośrednio sam regulator, a jego połączenie z dodatkowymi warunkami. W rezultacie prędkość podawana na silnik jest zależna od różnicy korekcji liczonych oddzielnie dla obu czujników dopóki oba czujniki śledzą linię. W przypadku jej zgubienia, robot wykonuje skręt odpowiednio w prawą albo lewą stronę aż do powrotu na trasę. Wybór kierunku skrętu zależy od wartości dodatkowej zmiennej - flagi, która wskazuje na to, którym czujnikiem ostatnio robot przekroczył linię. 
<br> W zastosowanym algorytmie niejako automatycznie rozwiązuje się także problem przejazdu przez skrzyżowanie. Z powodu równoległego ustawienia czujników, podczas przejazdu przez skrzyżowanie, zarówno czujnik światła jak i koloru daje jednocześnie taki sam odczyt. W związku z tym korekcje dla obu czujników są takie same, ich różnica zerowa => robot przejeżdża przez skrzyżowanie na wprost.
<br> Warto także wspomnieć o manewrze omijania przeszkody. W celu uproszczenia konstrukcji zdecydowałyśmy się na nieruchomy czujnik podczerwieni. Nie przeszkadza to jednak w omijaniu przeszkody, gdyż jej maksymalna wielkość została z góry określona, a co za tym idzie można było zastosować stałą sekwencję ruchów w celu jej ominięcia. Kiedy robot wykrywa przeszkodę w niewielkiej odległości od siebie rozpoczyna manewr prostowania - przez krótki czas stosowana jest jedynie regulacja, bez dodatkowych warunków związanych z flagą. Pozwala to na możliwie duże zmniejszenie oscylacji i ustawienie się prostopadle do przedniej ściany przeszkody. Po wykryciu przeszkody w praktycznie zerowej odległości rozpoczyna się stała sekwencja ruchów. Jej zakończenie, a co za tym idzie powrót do sterowania regulatorem z dodatkowymi warunkami następuje po wykryciu przez robota czarnej linii, czyli powrotu na nią po ominięciu przeszkody.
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



### VI Główne niedogodności
<p align="justify">    
* PROBLEM: różne zakresy odczytów czujnika światła i czujnika kolorów
  <br>ROZWIĄZANIE: funkcja normalizująca odczyty do wartości procentowych (0-100) w celu możliwości zastosowania jednych nastaw regulatora
* PROBLEM: najechanie na przeszkodę pod kątem => zgubienie trasy/wjechanie w przeszkodę
  <br>ROZWIĄZANIE: wspomniane w **III** naprostowywanie robota przed wykonaniem manewru omijania przeszkody
* PROBLEM: różne odczyty czujników w zależności od pory dnia i oświetlenia
  <br>ROZWIĄZANIE: wczytywanie aktualnych wartości odczytów dla koloru czarnego i białego przed każdą jazdą
* PROBLEM: trudności w znalezieniu nastaw regulatora PID umożliwiających przejechanie całej trasy (proste, zakręty, łuki)
  <br> ROZWIĄZANIE: nastawy umożliwiające płynne śledzenie linii prostej i łuków oraz zastosowanie dodatkowych warunków umożliwiających ostrzejsze skręty i powrót na linię w przypadku jej zgubienia

### VII Osiągnięte rezultaty
<p align="justify"> Podczas zawodów robot uzyskał najszybsze czasy, jednak jego skuteczność była niestety tylko zadowalająca. Prawdopodobnie wynikało to z tego, iż początkowe odczyty kilka razy pobierała inna osoba niż zazwyczaj, a do sterowania potrzebne były wartości równe dla obu czujników (tj. podczas pobierania odczytu czarnego jednym z czujników tak właściwie pobierana była wartość "prawie" czarnego, co wpływało na korekcję i sterowanie robotem). W wyniku tego robot "wariował" i wyjeżdżał z trasy. Po powrocie do pobierania odczytów przez osobę pierwotnie za to odpowiedzialną robot zaczął zachowywać się prawidłowo, czyli tak jak podczas wielu przeprowadzonych wcześniej testów. 

### VIII Podsumowanie

<p align="justify"> Mamy świadomość tego, że skonstruowany i zaprogramowany przez nas robot nie jest robotem idealnie śledzącym linię. Postawiłyśmy na szybkość, nie dokładność, jednocześnie zapewniając prosty, ale skuteczny algorytm powrotu na trasę w przypadku jej zgubienia. Efekty, które udało nam się osiągnąć, są naszym zdaniem bardzo dobre: robot potrafi przejechać zarówno prostą trasę (bez skrzyżowań, przeszkód), jak i trasę bardziej skomplikowaną (kilka skrzyżowań, przeszkoda, wielokrotne zakręty) w konkurencyjnym czasie. 