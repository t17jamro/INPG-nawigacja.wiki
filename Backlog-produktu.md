
# Propozycja początkowego backlogu:

   Na potrzeby przetestowania podstawowych algorytmów początkowo wystarcza sama mapa dotycząca małego obszaru
   algorytmy i bazy danych powinny być sprawdzone przed zaimplementowaniem szczegółowej oprawy graficznej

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






