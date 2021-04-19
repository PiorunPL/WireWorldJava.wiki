## Projekt II - podsumowanie omówienia zakresu 
Należy zaimplementować w języku Java automat komórkowy "Wireworld". Program ma posiadać 
interfejs graﬁczny zaimplementowany przy użyciu dowolnej otwartej biblioteki.

Projekt ma umożliwiać (w GUI): 

- wczytanie mapy z pliku

- przeprowadzenie zadanej liczby iteracji

- wizualizację stanu mapy w poszczególnych iteracjach 

- zapisywanie bieżącej iteracji do pliku (który może być później wczytany) 

**W tym projekcie należy szczególnie zadbać o obiektową strukturę programu.** Należy 
wykorzystać polimorﬁzm, enkapsulację oraz dziedziczenie. Program powinien posiadać co 
najmniej 5 klas odpowiadających za bardziej zaawansowane struktury w Wireworld, np. bramka 
logiczna AND, bramka logiczna OR, dioda, itd. 

W formacie pliku przechowującego generację należy zawrzeć informacje o tym, czy jest to 
deﬁnicja pojedynczej komórki czy struktury.

Przykład:
```
Diode: 0, 3, Normal 
Diode: 0, 9, Reversed 
ElectronHead: 1, 3 
ElectronHead: 1, 9  
ElectronTail: 0, 3 
ElectronTail: 0, 9 
```

**WireWorld Briana Silvermana** 
Komórka może znajdować się w jednym z czterech stanów:

• Pusta,

• Głowa elektronu,

• Ogon elektrony,

• Przewodnik.

Kolejne generacje budowane są z wykorzystaniem zestawu pięciu zasad:

• Komórka pozostaje Pusta, jeśli była Pusta.

• Komórka staje się Ogonem elektronu, jeśli była Głową elektronu.

• Komórka staje się Przewodnikiem, jeśli była Ogonem elektronu.

• Komórka staje się Głową elektronu tylko wtedy, gdy dokładnie 1 lub 2 sąsiadujące komórki są 
Głowami Elektronu.

• Komórka staje się Przewodnikiem w każdym innym wypadku.

W WireWorld stosuje się sąsiedztwo Moore'a.

Pierwszym etapem projektu jest wykonanie specyﬁkacji implementacyjnej.

Terminy:

**14.04 23:59** - przesłanie linku do repozytorium Github

**22.04 10:15** - specyﬁkacja implementacyjna

**3.06 10:15** - ostatni sprawdzany commit w repozytorium

Dodatkowe informacje:

- projekt ma działać z Java 1.8 lub Java 1.11
