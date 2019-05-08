
# Propozycja początkowego backlogu:
***
   Na potrzeby przetestowania podstawowych algorytmów początkowo skorzystamy z mapy dotyczącego małego obszaru,
   algorytmy i bazy danych powinny być sprawdzone w konsoli przed zaimplementowaniem szczegółowej oprawy graficznej
***
**1. Bazy Danych**
 
Zdobycie spisu na podstawie którego utworzymy:

a) baze adresów:

Propozycja implementacji: każda lokalizacja będzie zawierała 
* współrzędne położenia na naszej mapie
* identyfikacje, to znaczy element który pozwoli algorytmom wygodnie używać wybranego adresu
* informacje o sąsiednich adresach, to znaczy zbiór lokacji które sąsiadują do naszego adresu
* nazwę po której użytkownik będzie mógł skorzystać
 
b) baze dostępnych dróg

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
 - Logo produktu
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
1. Ikona lokalizacji obecnej
2. Ikona lokalizacji docelowej
3. Repetetywna grafika drogi

***
Następnym celem będzie zaimplementowanie funkcjonalności takich jak:
 * algorytmy do wyszukiwania drogi w przypadku większej mapy posiadającej większe ilości punktów
 * możliwość automatycznego tworzenia lub aktualizacji baz danych na podstawie dostępnych map lub zdjęc satelitarnych
 * możliwość automatycznego uzyskania przez użytkownika wiadomości o jego obecnej lokalizacji
***