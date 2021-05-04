# Struct
```
struct
dimensions<
100
100
>
structures<
:nazwaStruktury1:
0 1 0 1 1
0 1 0 1 0
:nazwaStruktury2:
1 0 1 0 1
1 1 1 0 1
>
board<
diode 11 20 u
>
```
- struct - informuje o formacie pliku
- dimensions - informacja o wymiarach mapy, opcjonalna, w przypadku, gdy rozmiar mapy ma być dobrany automatycznie, pole pomiędzy nawiasami "<>" pozostaje puste
- structures - definicje struktur zdefiniowanych przez użytkownika występujących w mapie, nazwa struktury jest wpisana pomiędzy dwa dwukropki (":"), pod nazwą za pomocą liczb z zakresu 0 - 4 definiowany jest wygląd struktury; w przypadku braku zdefiniowanych przez użytkownika struktur pole pomiędzy nawiasami "<>" pozostaje puste
- board - zapis położenia struktur występujących na mapie; pierwsze słowo to nazwa struktury, drugie słowo to liczba całkowita reprezentująca położenie w poziomie lewego górnego rogu struktury, trzecie słowo to położenie lewego górnego rogu w pionie, czwarte słowo to kierunek, w jakim obrócona jest struktura (akceptuje tylko 4 wartości: u, d, r, l), piąte słowo występuje tylko przy strukturze wire i reprezentuje długość kabla, gdy nie występuje, to długość jest przyjmowana na -1
- board