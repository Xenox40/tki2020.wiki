# Teoria C++ do pierwszych zajęć #

## Notacja naukowa ##

Notacja naukowa to zapis a***e***b, co oznacza `a * 10^b`.

```c++
int x = 1e6 // x = 1000 000
int x = 3e4 // x = 30 000
```

Należy pamiętać, że notacja naukowa to typ **double**. Nie należy robić czegoś takiego:
```c++
int a[1e6] //Błąd - rozmiar tablicy nie może być typu double
```

---

## Przesunięcia bitowe ##

* `<<` - przesunięcie bitowe w lewo, dodaje zera na koniec liczby w postaci dwójkowej `x << 1 = 2*x`
* `>>` - przesunięcie bitowe w prawo, kasuje ostatnie liczby zapisu bitowego `x >> 1 = x/2`


```c++
int x = 1<<4 // x = 16 = 2^4
int x = 1<<10 // x = 1024 = 2^10
```

---

## 'Magiczna' biblioteczka

```c++
#include <bits/stdc++.h>
``` 
Dodaje praktycznie wszystkie potrzebne wam do zadań biblioteki. Zabiera to jednak pamięć, więc jakby wam kiedyś wyskakiwały limity pamięci to usunięcie tego jest jakimś sposobem optymalizacji.

---

## Sortowanie ##

### Sortowanie klasycznych tablic ###

Gdy chcemy posortować coś niemalejąco możemy skorzystać z funkcji `std::sort` z biblioteki `algorithm`:

```c++
sort(tab, tab+n); //sortuje tablice wielkości n
sort(vec.begin(), vec.end()); // sortuje wektor
```

Gdy chcemy posortować tablice intów nierosnąco:
```c++
sort(tab, tab+n, greater<int>());
```

Słowo kluczowe `greater` będzie naszym komparatorem (czymś co porównuje) i będzie decydować czy coś ma być wcześniej czy dalej w posortowanej tablicy. Możemy też tworzyć własne komparatory. Odpowiednikiem `greater` byłoby:
```c++
bool cmp(const int &a, const int &b)
{
    return a > b;
}

sort(tab, tab+n, cmp);
```

### Sortowanie wektora struktur ###

Nasz komparator musi zdecydować co jest wcześniej dla dowolnego zestawu danych. Powinien zwracać:
* `true` jeśli podane elementy są już w dobrej kolejności
* `false` jeśli należy odwrócić kolejność elementów

```c++
struct Event {
    int type;
    int pos;
    int id;
};
 
vector<Event> events;

// Sortujemy najpierw po pozycji eventu, jesli jest taka sama to po typie eventu, ostatecznie po id
bool cmp(const Event &e1, const Event &e2) {
    if(e1.pos == e2.pos){
        if(e1.type == e2.type) {
            return e1.id < e2.id;
        }
        return e1.type < e2.type;
    }
    return e1.pos < e2.pos;
}
 
sort(events.begin(), events.end(), cmp);
```

