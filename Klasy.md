## Stałe

### Stałe zmienne :)

```c++
const int liczbaPowtorzen = 100;
const float pi = 3.14;
```

Stałej, zadeklarowanej w ten sposób używa się jak zmiennej. Słowo kluczowe *const* mówi, że wartość tej zmiennej nie jest modyfikowana. Próba podstawienia innej wartości zakończy się błędem kompilacji.

### *const* i wartości przekazywane przez zmienną (referencję)

Czasami chcemy przekazać referencję jako argument funkcji nie po to, by modyfikować wartość zmiennej lecz ze względu na wydajność. Kopiowanie wartości zmiennej może być czasochłonne, zwłaszcza, gdy operacja wykonywana jest wielokrotnie (np. milion razy na sekundę). Możemy wtedy użyć słowa kluczowego *const*, by uniemożliwić zmianę wartości przekazywanej zmiennej.

```c++
double Point::distanceTo(Point &p); // metoda może zmienić p, co nie jest pożądane
double Point::distanceTo(const Point &p); // metoda nie może zmienić wartości p
```

Jeżeli chcesz przekazać zmienną (obiekt) przez referencję a nie chcesz zmieniać jej wartości, powinieneś zawsze używać modyfikatora *const*.
