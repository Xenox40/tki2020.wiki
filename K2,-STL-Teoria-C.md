# Kontenery STL #

Warto znać poniższe kontenery, gdyż potrafią znacząco ułatwić nam implementacje wielu rzeczy.

## C++11 ##

Standard C++11 wprowadził wiele przydatnych rzeczy, w tym `auto`. Służy ono do domyślania się przez kompilatora typu zmiennej. Nie należy tego stosować nadmiernie, ale przy skomplikowanych **iteratorach** bywa przydatne. Przykład:

```c++
auto n = 5; // n jest typu int
auto n = 5LL; // typ long long
auto n = 0.5; // typ double
auto n = 0.5f; // typ float
```

## Stos ##

Działa jak stos książek, dokładamy na górę i zdejmujemy z góry. Tzw. FILO - First Input Last Output.

```c++
stack<int> s;
s.push(x); //wrzuć na stos
s.pop(); //zdejmij ze stosu
s.top(); //zwraca ostatni element na stosie
s.size(); //wielkosc
s.empty(); //czy puste - jeśli zwraca true to stos jest pusty
```

## Kolejka ##

Działa jak idalna kolejka w sklepie (niestety nierealne), nowe osoby dochodzą na koniec, wybierane są osoby z przodu. Tzw. FIFO - First Input First Output.

```c++ 
queue<int> q;
q.push(x); //wrzuć na koniec kolejki
q.pop(); //wyrzuć pierwszy element z kolejki
q.front(); //zwraca pierwszy element kolejki
q.size(); //wielkosc
q.empty(); //czy puste - jeśli true, gdy kolejka jest pusta
```

## Vector ##

```c++ 
vector<int> v (wielkosc); //wielkosc jest opcjonalna, gdy się ją poda można korzstać z vectora jak z tablicy
v.push_back(x) //wrzuca na koniec
v.pop_back() //zdejmuje z konca
v.back() //ostatni element
//reszta jak wyżej
```

### Sortowanie vectora ###

```c++
sort(v.begin(), v.end(), cmp); // cmp - tzw. komparator, funkcja zwracająca bool, nie obowiązkowa, jeśli typ vectora ma operator `<`
```

## Kolejka piorytetowa ##

***WIĘKSZY/SILNIEJSZY MA ZAWSZE RACJĘ***

Kolejki priorytetowe nie sortują tak naprawdę elementów, ale zwracają je w kolejności (domyślnie nierosnącej).

```c++
priority_queue<int> q; //kolejka "sortująca" od największej
priority_queue<int, std::vector<int>, std::greater<int> > q; //kolejka "sortujaca" od najmniejszej do najwiekszej
//funkcje jak przy STOSIE, top() zwraca najmniejszy/największy element
``` 
 
## Zbiór ##

Zbiór sortuje od najmniejszej do największej i ma kilka przydatnych funkcji. Należy pamiętać, że elementy zbioru się nie powtarzają - dodając do zbioru dwie 1, w zbiorze znajdziemy tylko 1.

```c++ 
set<int> s;
s.insert(1); s.insert(1); //dodanie dwóch 1
s.size(); //zwróci 1
```
 
### Funkcje seta ###

```c++
s.insert(x) //dodaj do zbioru
(*s.begin()) //zwraca 1 element - bez gwizdki zwraca adres w pamięci
s.erase(s.begin()); //usuwa 1 element - można usunąć dowolny
s.erase(x); //szuka a następnie usuwa wartość 'x' ze zbioru (o ile takowa jest)
s.size() //zwraca ilość elementów
s.empty() //czy puste
```

## Multi zbiór ##
 
Jeśli chcemy mieć zbiór, który przechowuje wiele takich samych wartości to mamy multiset:

```c++
multiset<int> ms;
```

Funkcje jak wyżej z tym, że tu elementy mogą się powtarzać i:

```c++
ms.erase(x); //usunie wszystkie elementy, które mają wartość x
```

## Mapa ##

Mapa pozwala np sortować przez zliczanie duże liczby, albo służy jako słownik (`m[klucz] = wartosc`). 

```c++
map<int, int> m; //mapa
m[x] = y //przypisanie jak w tablicy, mapa sama zwiększa rozmiar o 1 jeśli x to nowy nieznany dotąd klucz
m.size() // wielkosc mapy
m.count(klucz) // zwraca 1 jak klucz jest w mapie, 0 jeśli go nie ma
``` 

Kluczowy w `count(key)` jest fakt iż sprawdzenie wartości `m[key]` skończy się dodaniem nowego elementu do mapy jeśli do tej pory nie istniał co zapewne skończy się przekroczeniem limitu pamięci.

### Iteracja po mapie ###

Niestety nie możemy po prostu się iterować od jakiegoś 0 do n, mapa trzyma tylko te elementy które dodaliśmy do niej.

```c++
for(map<int, int>::iterator it = m.begin();it != m.end();it++)
{
    cout << *it.first << " " << *it.second; //gwiazdka wskazuje, że chodzi nam o wartość a nie adres w pamięci
}

// od c++11, gdzie pojawia się auto na biało 👍 
for(auto I : m)
{
    cout << I.first << " " << I.second << "\n"; //tu nie trzeba gwiazdki :) 
}

```

**First** w tym przypadku oznacza klucz, a **second** oznacza wartość. Przykład:

```c++
m[5] = 1;
```
5 jest kluczem, 1 wartością

### Różne typy ###

Klucze i wartości mogą mieć dowolne typy:

```c++
map<string, int> m;
m["Abc"] = 1;
m["ucze sie"] = 2;
```
 