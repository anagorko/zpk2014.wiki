# Programowanie imperatywne

W zakresie kursu [[wstępu do programowania|http://main2.edu.pl/main2/courses/show/6/]] z serwisu [[MAIN2|http://main2.edu.pl]].

# Programowanie obiektowe

## Klasy

Obiekt łączy sobie *stan* i *zachowanie*, czyli *dane* i *kod*. Klasa to sztanca, za pomocą której formowane są obiekty. Każda klasa definiuje nowy typ w programie.

Każda klasa składa się ze składowych (members). Składowymi są albo dane (zmienne), albo metody (funkcje).

Dane przechowują stan klasy; metody pozwalają ten stan modyfikować (określają zachowanie klasy).

Można tworzyć wiele obiektów z danej klasy. Każdy ma swój zestaw zmiennych (danych - stan).

Wywoływanie metod obiektu zmienia stan wyłącznie tego obiektu, nie zmieniając innych obiektów z danej klasy (choć są od tego wyjątki).

Pojedyncze obiekty nazywamy instancjami danej klasy. Klasa nie jest obiektem.

Przykład deklaracji własnej klasy Point, która definiuje nowy typ w programie.

```c++
class Point
{
};

int main()
{
    Point p;
}
```

Oczywiście obiekty tak zadeklarowanej klasy Point są puste i nie można nic sensownego z nimi zrobić. Ale powyższy kod się skompiluje.

Chcąc, by obiekty klasy Point reprezentowały punkty na płaszczyźnie musimy zdecydować się, w jakiej formie reprezentować punkty. Niech będzie to para współrzędnych x i y:

```c++
class Point
{
    double x,y;
};
```

W ten sposób w klasie Point zadeklarowaliśmy dwie składowe reprezentujące jej stan. By ten stan odczytać i modyfikować tworzymy metody dostępowe i ustawiające.

```c++
class Point
{
    double x,y;

public:
    double getX();
    double getY();
    void setX(double);
    void setY(double);
};
```

### Konstruktory

```c++
class Klasa {
public:
    Klasa(); // Konstruktor domyślny

    Klasa(int a, float b = 1.5f); // Konstruktor dwuparametrowy, 
                                  // z przypisaną wartością domyślną dla b

    Klasa(int a, float b, float c) : Klasa(a, b) {
    } // Konstruktor wywołujący inny konstruktor

    Klasa(const Klasa&); // Konstruktor kopiujący

};

Klasa k(1,3.5);
```

### Destruktor

Nie pobiera argumentów i nie zwraca wartości. Musi zwolnić całą alokowaną pamięć.

```c++
~Klasa();
```

## Referencje

## Operatory

```c++
// Operator podstawienia
Klasa& Klasa::operator=(const Klasa&);

// Operator dodania w miejscu +=
Klasa& Klasa::operator+=(const Klasa& k);

// Operator dodawania +
Klasa operator+(const Klasa &k1, const Klasa &k2);
Klasa operator+(Klasa k1, const Klasa &k2); // można i tak
```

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

Modyfikator *const* jest uznawany jako część typu i następujące dwie instrukcje deklarują różne metody klasy Point. W szczególności deklarując metodę (w pliku .h) i definiując ją (w pliku .cpp) sygnatury metod nie mogą się różnić - w obu trzeba powtórzyć słowo *const*.

### *const*, metody i ich skutki uboczne

Można użyć operatora *const*, by zadeklarować, że metoda nie zmienia obiektu. W następującej definicji metody distanceTo

```c++
double Point::distanceTo(const Point &p)
{
    double dx = getX() - p.getX();
    double dy = getY() - p.getY();
    double dz = getZ() - p.getZ();

    return sqrt(dx * dx + dy * dy + dz * dz);
}
```

jest problem: wywołujemy metodę getX() na obiekcie p, która być może obiekt ten modyfikuje. Za pomocą słowa kluczowego *const* możemy zadeklarować, że metoda nie modyfikuje obiektu i tylko takie metody można wywołać na obiektach zadeklarowanych jako *const*.

```c++
double Point::getX() const;
```

W takim przypadku słowo kluczowe const dopisujemy na końcu, po nawiasie zamykającym listę argumentów.

### *const* i zwracana wartość

Ostatnim miejscem, w którym możemy użyć modyfikatora *const* jest zwracana wartość:

```c++
const Point originPoint();
```

Obiekt zwrócony przez funkcję originPoint() nie może być modyfikowany.

### *constexpr*

## Alokacja zmiennych - stos i sterta

```c++
Klasa* k = new Klasa();
delete k;

double *t = new double[100];
delete[] t;

int i = 3;
{
  int i = 7;
  {
    int i = 13;
    cout << i << endl;
  }
}
cout << i << endl;

```

### Konstruktor kopiujący

### Konstruktor podstawienia

## Dziedziczenie (inheritance)

```c++
#include <iostream>
using namespace std;

class A
{
protected:
    string name;

public:    
    A() {
        name = "A"; 
    }
    
    void hello() {
        cout << "My name is " << name << "." << endl;
    };
};

class B : public A
{
public:
    B() {
        name = "B";
    }
    
    void hello() {
        cout << "Hi! "; A::hello();
    }    
};

int main()
{
    A a; B b;
    
    a.hello();
    b.hello();
}
```

Dziedziczenie pozwala uniknąć duplikacji kodu, nie jest to jednak główna racja istnienia tego mechanizmu.

## Interfejsy (abstrakcyjne klasy bazowe)

Zaprojektujemy klasy, których obiekty reprezentować będą figury geometryczne dobrze znane ze szkoły - koła, okręgi, trójkąty, czworokąty, prostokąty, kwadraty, deltoidy i inne.

Naszym życzeniem jest, by figury te można było skalować, przesuwać i obracać, obliczać ich pole a w przyszłości - rysować na ekranie.

Nasze życzenia spełni klasa, której interfejs wygląda w następujący sposób.

```c++
class Figure
{
public:
    double area();
    
    void scale(double);
    void translate(double, double);
    void rotate(double);
};
```

Krótki namysł pokazuje problem, w jaki sposób reprezentować tak różne figury jak okrąg czy deltoid. Przychodzi nam tu z pomocą mechanizm dziedziczenia. Pozwala on nam wychwycić cechy wspólne różnych klas (ale mających cechy wspólne) w jednej klasie nadrzędnej, nazywanej interfejsem. Z zasady interfejs powinien być klasą abstrakcyjną, w której nie implementuje się żadnych metod. Wymaga to dodania kilku ozdobników do powyższego kodu.

class Figure
{
public:
    virtual double area() = 0;
    
    virtual Figure* scale(double) = 0;
    virtual Figure* translate(double, double) = 0;
    virtual Figure* rotate(double) = 0;
};

Zmieniliśmy jednocześnie typ zwracany przez metody modyfikujące z void na Figure*, by można było metody te wywoływać łańcuchowo. Dlaczego z * (czyli z użyciem wskaźnika)? Wyjaśni to następne pojęcie - polimorfizmu.

Na razie zobaczmy, jak deklarować różne klasy implementujące ten interfejs:

```c++
class Point : public Figure
{
    double x, y;
        
public:
    Point(double _x, double _y) {
        x = _x; y = _y;
    }

    Point() : Point(0.0, 0.0) {
    }
    
    virtual double area();
    virtual Figure* scale(double k);
    virtual Figure* translate(double dx, double dy);
    virtual Figure* rotate(double alpha);
    
    double distanceTo(Point p)
    {
        double dx = x - p.x;
        double dy = y - p.y;
        
        return sqrt(dx*dx + dy*dy);
    }
    
    double getX() const { return x; }
    double getY() const { return y; }
};

class Square : public Figure, public Shape
{
    Point a,b,c,d;
        
public:
    Square(Point p, double x) {
        a = b = c = d = p;
        
        b.translate(x,0);
        c.translate(x,x);
        d.translate(0,x);
    }
    
    virtual double area();
    virtual Figure* scale(double k);
    virtual Figure* translate(double dx, double dy);
    virtual Figure* rotate(double alpha);
};

```

Implementacje metod area, scale, translate, rotate zostały tu pominięte, można je znaleźć w repozytorium. Jak użyć takiego kodu?

```c++
int main()
{
    Point f(1.0, 2.0);
    Square g(f, 20.0);
    
    f.translate(5.0, 5.0);
    g.scale(0.5);
    
    cout << f << " pole: " << f.area() << endl;
    cout << g << " pole: " << g.area() << endl;
}
```

Powyższy kod zakłada, że dla klas Point i Square został zaimplementowany operator<<.

## Polimorfizm



## Źródła

* B. Stroustrup, Programming Principles and Practice Using C++
* D. Pinkston, [[Introduction to C++|http://courses.cms.caltech.edu/cs11/material/cpp/donnie/]].