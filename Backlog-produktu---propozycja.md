**Propozycja Arka**

Algorytm szukania trasy (tam coś na grafach chyba trzeba xD)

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

# Propozycja początkowego backlogu:

   Na potrzeby przetestowania podstawowych algorytmów początkowo wystarcza sama mapa dotycząca małego obszaru
   Algorytmy i bazy danych powinny być sprawdzone przed zaimplementowane szczegółowej oprawy graficznej

**1. Bazy Danych**

a) baza adresów:

Propozycja implementacji: każda lokalizacja będzie zawierała 
* współrzędne położenia na naszej mapie
* identyfikacje, to znaczy element który pozwoli algorytmom wygodnie używać wybranego adresu
* informacje o sąsiednich adresach, to znaczy zbiór lokacji które sąsiadują do naszego adresu
* nazwę po której użytkownik będzie mógł skorzystać
 
b) baza dostępnych dróg

Propozycja implementacji: każda droga będzie zawierała informacje o:
* adresie punktu początkowego i końcowego
* odległość pomiędzy punktem początkowym a końcowym
* (opcjonalnie) identyfikator czy droga jest w całości prosta - w takim przypadku odległość obliczy się automatycznie za pomocą współrzędnych punktów początkowych i końcowych

**2. Algorytmy:**

 wyszukiwania trasy:
 - Algorytm znalezienia drogi pomiędzy dwoma adresami
 - Algorytm obliczania długości drogi pomiędzy dwoma adresami
 
opcjonalnie algorytmy sprawdzania poprawności bazy danych:
 - Sprawdzenie, czy nie ma przypadku w którym adres nie posiada żadnej drogi do niego prowadzącego
 - Sprawdzenie, czy każda droga posiada określoną długość
**3. Menu**
 - Podstawowy interfejs graficzny
 - Możliwość wyszukania drogi pomiędzy adresem A i adresem B

 Propozycje innych opcji:
* Funkcje do dodawania adresów i dróg
* Sprawdzenie poprawności obecnej bazy danych
**4. Mapa**
 Podstawowa funkcjonalność:
 - wyświetlenie mapy
 - proste przewijanie mapy (np. strzałkami)
 
Rozszerzenie funkcjonalności:
 - opcja powiększania i zmniejszania widoku
 - wyświetlanie znalezionej trasy

Następnym celem byłoby zaimplementowanie funkcjonalności takich jak algorytmy do wyszukiwania drogi w przypadku większej skali i możliwość automatycznego uzyskania przez użytkownika wiadomości o jego obecnej lokalizacji






