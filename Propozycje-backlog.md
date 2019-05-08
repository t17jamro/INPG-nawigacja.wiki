**Propozycja Arka**

Algorytm szukania trasy (tam coś na grafach chyba trzeba xD)
Moglibyśmy zacząć od zrobienia jakiejś mini-nawigacji która na potrzeby przetestowania algorytmu znajdywała by drogę na terenie AGH 
pomiedzy jakimiś głównymi punktami orientacyjnymi
Napewno beda potrzebne jakieś grafiki (ikony naszej obecnej lokalizacji, celu, tło, drogi itd)

Propozycje do backlogu:
1. Logo naszej nawigacji
2. Nazwa
3. Spis jakiś ulic i puntów na agh do tej mini-nawigacji
4. Graficzna mapa na planie grafów
6. Algorytm szukania najszybszej trasy miedzy punktami
5. Ikona lokalizacji obecnej
6. Ikona lokalizacji docelowej
7. Repetetywna grafika drogi

Moglibyśmy powiedzieć że w trakcie tych 2 miesięcy (o ile dobrze pamiętam) zrobimy jakąs mini wersję testową która w konsoli bedzie nas
pytać o cel i nasza lokalizacje i bedzie zwyczajnie wypisywać drogi po których musimy przejść żeby sie tam znaleźć

**Propozycja Kajetana**
1. Podstawowy interfejs graficzny (legenda itd.)
2. Algorytm przystosowujący mapy do programu.

**Propozycja Kamila**    
1. Mapa
 - wyświetlenie mapy (jaki format zapisu)
 - proste przewijanie mapy (np. strzałkami)
2. Algorytmy wyszukiwania trasy
 - baza adresów
 - dostępne drogi
3. Menu
 - miejsce na wpisanie adresu
 - inne opcje
4. Zaawansowana mapa
 - opcja powiększania i zmniejszania widoku
 - wyświetlanie znalezionej trasy

**Propozycja Tomasza** 

Cele najbliższe:
Stworzenie Działającego programu na testowej mapie, z priorytem na działanie algorytmów, i wygodą modyfikacji istniejącej bazy punktów 

Stworzenie próbnej bazy danych:
-Wybranie i wyznaczenie punktów przeznaczonych dla nawigacji na mapie 2D (w tym wykorzystany wybrany obszar)
punkty oznaczałyby lokację i zawierałby: 
pozycje, identyfikacje, sąsiednie punkty oraz nazwę

Proponuje obszar niewielki (np kampus AGH) w celu uniknięcia nadmiaru pracy z wyznaczaniem materiału do testów

-stworzenie funkcjonalności w której baza punktów jest zapisywana osobno
-baza "połączeń między punktami"
Legenda/oprawa graficzna:
-Stworznie grafiki kursora
-Wyświetlanie mapy wraz z punktami wyznaczonej trasy po wyszukiwaniu
Menu:
-Możliwość wyszukiwania trasy od punktu A do B za pomocą nazwy
Funkcje:
-tworzenie punktów 
-podzielenie połączeń punktów na dwie kategorie - standardową i niestandardową. Połączenia standardowe będą liczyć odległość przez wzór na prostą 
podczas gdy niestandardowe będą wpisyały odległość odręcznie. Niezdefiniowane połączenie zostanie potraktowane jako standardowe
-algorytm wyszukania drogi między dwoma dowolnymi punktami i obliczeniem łącznej trasy
-algorytmy do szukania błędów w bazie (np. Punkt bez połączeń, niezdefiniowane połączenie)

Cele dalsze (cel za "kilka miesięcy"):
-Stworzenie funkcjonalności dla większych obszarów - stworzenie algorytmów które nie będą wykorzystywać niepotrzebnych punktów,
w celu optymali programu (np skala mapy na kraju nie musi badać wszystkich punktów pomiędzy miastami)
-Stworzenie programu który potrafi automatycznie interpretować dane graficzne (mapy, zdjęcia satelitarne) w celu stworzenia baz danych
-Problemy techniczne np
serwery, zdjęcia satelitarne lub mapy