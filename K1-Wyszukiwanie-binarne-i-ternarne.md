# Wyszukiwanie binarne i ternarne #

## Zarys problemu ##

Mamy daną tablicę o długości 10^6 i chcemy znaleźć szukaną wartość, bądź stwierdzić, że jej nie ma w tablicy - zwróci jej rozmiar. 

## Wyszukiwanie liniowe ##

Oczywistym rozwiązaniem problemu wyszukania czegoś w tablicy jest sprawdzenie wszystkich elementów po kolei:

```c++
bool findIndex(int value) {
    for(int i = 0;i < n;++i) {
        if(a[i] == value)
            return i;
    }
    return n;
}
```

## Podstawowe wyszukiwanie binarne ##

### Idea ###

Wyszukiwanie binarne wykorzystuje technikę ***dziel i zwyciężaj*** do optymalizacji przeszukiwania posortowanych danych.
Gdy szukamy kontaktu w telefonie lub hasła w słowniku to nie przeglądamy po kolei każdego wpisu, ale znając kolejność alfabetu staramy się 'wstrzelić' w szukaną frazę. Spróbujemy na podstawie tej techniki utworzyć nasz algorytm. 

### Losowość? ###

Nasze zadanie sprowadza się do ustalenia kolejności sprawdzania elementów. Przy okazji chcemy wykorzystać fakt, że dane są posortowane, co znaczy, że jeśli nie trafimy na szukaną wartość, to przynajmniej dowiemy się czy mam jej szukać wśród elementów 'mniejszych' czy 'większych'. Jest więc opcja by losować element do sprawdzenia, jak jest za mały to wszystkie mniejsze też możemy odrzucić, analogicznie jak jest za duży. Jeżeli dopisze nam szczęście dostaniemy wynik po kilku próbach. Niestety możemy mieć też pecha i takich strzałów może być równie dużo jak sprawdzanie wszystkiego po kolei.

### Dzielenie na pół ###

Zamiast liczyć na łut szczęścia, skupmy się na pesymistycznym przypadku. Każdy wybór dzieli nam przedział szukany na 2, np:
* tablica `3 5 8 13 21`
* jeśli wybieramy do sprawdzenia *5* to pesymistycznie zostanie nam szukanie w zbiorze `8 13 21`
* jeśli wybierzemy *13* to może nam zostać zbiór `3 5 8`

Wynika stąd, że najlepiej jest wybierać element na *środku* i pozbywać się tym samym co najmniej rozmiar/2 elementów.

---

### Przykładowa implementacja ###

```c++
bool findIndex(int value) {
    int minR = 0, maxR = n-1, res = n;

    while(minR <= maxR) {
        mid = (minR+maxR)/2;
        if(a[mid] == value)
            res = mid;
        if(value <= a[mid]) {
            maxR = mid-1;
        }
        else {
            minR = mid+1;
        }
    }
    return res;
}
```

Przy okazji powyższa implementacja znajduje pierwszy element równy value (jeśli jest ich kilka) - tzw. `lower bound`. Jeśli chcemy znaleźć element pierwszy większy od danego *value* - tzw. `upper bound` to:  

```c++
bool findIndex(int value) {
    int minR = 0, maxR = n-1, res = n-1; // n-1 by przy return zwrócić n w razie braku elementu większego 

    while(minR <= maxR) {
        mid = (minR+maxR)/2;
        if(a[mid] == value)
            res = mid;
        if(value < a[mid]) {
            maxR = mid-1;
        }
        else {
            minR = mid+1;
        }
    }
    return res+1;  // res będzie ostatnim elementem, więc pierwszy większy to res+1
}
```