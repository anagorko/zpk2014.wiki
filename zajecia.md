# Zajęcia

## <a name="z8"></a> Dziewiąte zajęcia, 7 maja 2015

- Wybór [[tematów projektów|Projekty]]
- Omówienie projektu implementacji na przykładzie tematu "Pong"

### Zadanie domowe

- Przygotowanie na *kartkach* (najchętniej widziane wydruki) projektu implementacji wybranego przez siebie tematu. Projekt implementacji powinien zawierać:

* Szkice ekranów wyświetlanych przez program
* Opis interakcji użytkownika z programem (jakimi klawiszami sterowany jest program, jak wprowadzane są dane jeżeli są potrzebne)
* Schemat blokowy głównej pętli programu. W tym opis stanów programu i przejść między nimi (najlepiej w formie grafu - automatu skończonego)
* Opis struktur danych: klas i ich interfejsy (oczywiście bez implementacji na tym etapie)

## <a name="z8"></a> Ósme zajęcia, 30 kwietnia 2015

- Analiza projektu Galactic Mail

### Zadanie domowe

- Zmodyfikuj program galactic_mail tak, by:
  * przy zakończeniu wyświetlał w oknie, przed jego zamknięciem, komunikat o liczbie przeżytych sekund
  * poprawnie kończył pracę po wciśnięciu przycisku zamykającego okno

## <a name="z7"></a> Siódme zajęcia, 23 kwietnia 2015

### Biblioteka Allegro

- [[Instalacja|https://raw.githubusercontent.com/anagorko/zpk2014/master/z7/allegro_codeblocks.pdf]]

- [[API|http://alleg.sourceforge.net/a5docs/5.0.11/index.html]]

- Podstawy: display, put_pixel i [[allegro primitives|https://github.com/anagorko/zpk2014/blob/master/z7/primitives.cpp]]

- [[Font|https://github.com/anagorko/zpk2014/blob/master/z7/primitives.cpp]]

- [[Bitmap|https://github.com/anagorko/zpk2014/blob/master/z7/load.cpp]]

- [[Event Loop|https://github.com/anagorko/blob/master/zpk2014/z7/bouncer.cpp]]

- [[Keyboard|https://github.com/anagorko/blob/master/zpk2014/z7/keyboard.cpp]]

- [[Mouse|https://github.com/anagorko/blob/master/zpk2014/z7/mouse.cpp]]

- [[Tryb pełnoekranowy|https://github.com/anagorko/zpk2014/z7/fullscreen.cpp]]

### Zadanie domowe

  Uruchom program [[dynablaster|https://github.com/anagorko/zpk2014/blob/master/z7/dynablaster/dynablaster.cpp]] i przeczytaj jego kod źródłowy.

## <a name="z6"></a> Szóste zajęcia, 16 kwietnia 2015

- Struktury danych: stos, kolejka
- Przykład: kalkulator wykonujący obliczenia w odwrotnej notacji polskiej

```c++
/*
 * Obiekty klas implementujących interfejs ElementStosu można
 * przechowywać w niżej określonej strukturze Stos.
 */

class ElementStosu
{
    virtual void output(ostream&) = 0;
    
public:
    virtual ~ElementStosu() = 0;
    
    friend ostream& operator<<(ostream& os, ElementStosu& el);
};

ElementStosu::~ElementStosu() {}

ostream& operator<<(ostream& os, ElementStosu& el)
{
    el.output(os);
    return os;
}

/*
 * Obiekty klasy Stos mogą przechowywać dowolne obiekty implementujące interfejs
 * ElementStosu.
 */
 
class Stos
{
    struct Link
    {
        ElementStosu    *dane;
        Link            *poprzedni;
    };
    
    Link* wierzcholek;
    
public:
    Stos() ;    
    ~Stos();
    void push(ElementStosu* el);
    ElementStosu* pop();
    
    friend ostream& operator<<(ostream&, Stos &);
};

```

Kalkulator

```c++
int main()
{
    Stos s;
    
    while (true) {
        cout << s << endl;
        cout << "> ";
        
        string komenda;
        cin >> komenda;
        
        if (komenda == "q" || komenda == "quit") {
            cout << "Bye" << endl;
            return 0;
        }
        
        if (komenda == "+" || komenda == "*" || komenda == "-" || komenda == "/") {
            Liczba *l2 = static_cast<Liczba*>(s.pop());
            Liczba *l1 = static_cast<Liczba*>(s.pop());
            
            if (l1 == NULL || l2 == NULL) {
                cout << "Brak elementów na stosie." << endl; continue;
            }
            
            Liczba *wynik;
            
            if (komenda == "+") {
                wynik = new Liczba(l1 -> get() + l2 -> get());
            } else if (komenda == "*") {
                wynik = new Liczba(l1 -> get() * l2 -> get());
            } else if (komenda == "-") {
                wynik = new Liczba(l1 -> get() - l2 -> get());
            } else if (komenda == "/") {
                if (l2 -> get() == 0) {
                    cout << "Nie umiem dzielić przez zero." << endl; 

                    wynik = new Liczba();
                } else {
                    wynik = new Liczba(l1 -> get() / l2 -> get());
                }
            }
            
            s.push(wynik);
            
            delete l1;
            delete l2;
            
            continue;
        }
        
        try {
            int l = stoi(komenda);
            
            s.push(new Liczba(l));
        } catch (string ex) {
            cout << "Nieznana komenda: " << komenda << endl;
        }        
    }
}

```

### Zadanie domowe

- Zaimplementuj metody
```c++
    bool empty();
    int size();
```
w klasie Stos.
- Zaimplementuj operację % (reszta z dzielenia) w kalkulatorze
- Zaimplementuj strukturę Kolejka przechowujące dowolne obiekty implementujące interfejs ElementKolejki

## <a name="z5"></a> Piąte zajęcia, 9 kwietnia 2015

- Jeszcze o konstruktorach kopiujących i operatorze podstawienia

```c++
Vect& Vect::operator=(const Vect &w)
{
    dim = w.getDimension();

    if (v == w.v) return *this;

    delete[] v;
    v = new double[dim];

    for (int i = 0; i < getDimension(); i++) {
        setCoordinate(i, w.getCoordinate(i));
    }

    return *this;
}

Vect::Vect(const Vect &w)
{
    dim = w.getDimension();
    v = new double[dim];

    for (int i = 0; i < getDimension(); i++) {
        setCoordinate(i, w.getCoordinate(i));
    }
}
```

- Dziedziczenie
- Interfejsy
- Dziedziczenie wielokrotne
- Polimorfizm

### Zadanie domowe. Termin: 15 kwietnia, 23:59.

Uzupełnij poniższy kod o klasę Circle, implementującą interfejs Figure.

```c++
#include <iostream>
#include <math.h>
using namespace std;

class Figure
{
    virtual ostream& output(ostream&) const = 0;
    
public:
    virtual double area() = 0;
    
    virtual Figure* scale(double) = 0;
    virtual Figure* translate(double, double) = 0;
    virtual Figure* rotate(double) = 0;
    
    friend ostream& operator<<(ostream& os, const Figure& f);
};

ostream& operator<<(ostream& os, const Figure& f)
{
    return f.output(os);
}

class Point : public Figure
{
    double x, y;

    virtual ostream& output(ostream& os) const {
        return os << "(" <<  x << "," << y << ")";
    }
        
public:
    Point() : Point(0.0, 0.0) {
    }
    Point(double _x, double _y) {
        x = _x; y = _y;
    }
    
    virtual double area() {
        return 0;
    }

    virtual Figure* scale(double k) {
        x = k * x;
        y = k * y;
        
        return this;
    };
    
    virtual Figure* translate(double dx, double dy) {
        x = x + dx;
        y = y + dy;

        return this;
    }
    
    virtual Figure* rotate(double alpha) {
        double nx = cos(alpha) * x - sin(alpha) * y;
        double ny = sin(alpha) * x + cos(alpha) * y;
        
        x = nx;
        y = ny;
        
        return this;
    }
    
    double distanceTo(Point p)
    {
        double dx = x - p.x;
        double dy = y - p.y;
        
        return sqrt(dx*dx + dy*dy);
    }
    
    double getX() const { return x; }
    double getY() const { return y; }
};


class Square : public Figure
{
    Point a,b,c,d;
    
    virtual ostream& output(ostream& os) const {
        return os << "[" << a << ";" << b << ";" << c << ";" << d << "]";
    }
        
public:
    Square(Point p, double x) {
        a = b = c = d = p;
        
        b.translate(x,0);
        c.translate(x,x);
        d.translate(0,x);
    }
    
    virtual double area() {
        return a.distanceTo(b) * a.distanceTo(b);
    }
    
    virtual Figure* scale(double k) {
        a.scale(k);
        b.scale(k);
        c.scale(k);
        d.scale(k);        
        
        return this;
    }

    virtual Figure* translate(double dx, double dy) {
        a.translate(dx, dy);
        b.translate(dx, dy);
        c.translate(dx, dy);
        d.translate(dx, dy);

        return this;
    }

    virtual Figure* rotate(double alpha) {
        a.rotate(alpha);
        b.rotate(alpha);
        c.rotate(alpha);
        d.rotate(alpha);
        
        return this;
    }
};

int main(int argc, char ** argv)
{
    Figure* f = new Square(Point(10.0, 20.0), 30.0);
    Figure* g = new Point(-5.0, 15.0);

    cout << *f << " ma pole " << f -> area() << endl;    
    cout << *g << " ma pole " << g -> area() << endl;    
}
```

Przetestuj kod dodając w funkcji main następujące linijki:
```c++
    Figure *h = new Circle(...); // zamiast ... wpisz parametry swojego konstruktora opisujące
                                 // okrąg o środku w punkcie 8.0, 12.0 i promieniu 5.0
    cout << *h << " ma pole " << h -> area() << endl;
```

## <a name="z4"></a> Czwarte zajęcia, 26 marca 2015

- Dalsza część zabawy w klasy - na przykładzie klas Point i Vect.
- Modyfikator *const*
- Operator+= i operator+, implementacja jednego za pomocą drugiego
- Dynamiczna alokacja pamięci - new i delete; zmienne lokalne; sterta i stos
- Konstruktor kopiujący i podstawienie
- Asercje

### Zadanie domowe. Termin: 8 kwietnia, 23:59.

Proszę napisać implementację klasy Vect reprezentującej wektor w przestrzeni n-wymiarowej. Poniżej deklaracja klasy, z wymuszoną dynamiczną alokacją pamięci. Pamiętaj o właściwej implementacji konstruktora kopiującego.

Uwaga: używamy instrukcji ze standardu C++11 języka C++ - kompilacja może wymagać dodatkowej opcji kompilatora (np. -std=c++11).

Plik vect.h:

```c++
#ifndef __VECT_H__
#define __VECT_H__

#include<iostream>
#include<math.h>
using namespace std;

class Vect
{
    int dim;       // wymiar przestrzeni
    double* v;     // tablica współrzędnych

public:
    // Konstruktor domyślnie przyjmuje wymiar = 3
    Vect(int _dim = 3)
    {
        dim = _dim;
        v = new double[_dim];
    }

    // Konstruktor inicjalizujący współrzędne wektora
    Vect (int _dim, initializer_list<double> _v) : Vect(_dim)
    {
        int i = 0;
        for (const double & d: _v) {
            assert(i + 1 < dim);
            v[i++] = d;
        }
    }
    
    // Destruktor
    ~Vect()
    {        
        delete[] v;
    }

    // konstruktor kopiujący
    Vect(const Vect &w);
    
    // Operator podstawienia
    Vect& operator=(const Vect &w);

    // Metoda ustawiająca wartość współrzędnej
    void setCoordinate(int,double);

    // Metoda pobierająca wartość współrzędnej
    double getCoordinate(int) const;

    // Metoda zwracająca wymiar przestrzeni
    int getDimension() const;
    
    friend istream& operator>>(istream&, Vect&);

    // Operatory dodawania i odejmowania od danego wektora
    Vect& operator+=(const Vect& p);
    Vect& operator-=(const Vect& p);
    
    // Metoda obliczająca normę tego wektora
    double norm() const;
    
    // Metoda normalizująca wektor
    void normalize();
};

// Dodawanie i odejmowanie wektorów
Vect operator+(const Vect &p1, const Vect &p2);
Vect operator-(const Vect &p1, const Vect &p2);

// Iloczyn skalarny
double operator*(const Vect &p1, const Vect &p2);

// Mnożenie wektora przez skalar
Vect operator*(const Vect &p, double d);
Vect operator*(double d, const Vect& p);

// Wypisywanie i odczytywanie wektora ze strumieni
ostream& operator<<(ostream &, const Vect);
istream& operator>>(istream &, Vect&);

#endif
```

Definicje metod i operatorów zadeklarowanych w vect.h wpisz w pliku vect.cpp. Testem poprawności implementacji jest wykonanie następującego programu

```c++
#include<iostream>
using namespace std;

#include "vect.h"

int main()
{    
    Vect u(4, { 0, 1, 1, 1 }), v(4, { 1, 0, 1, 1 }), w(4, { 1, 1, 0, 1 } ), z(4, { 1, 1, 1, 0 });
    Vect a(4), b(4), c(4), d(4);
        
    a = u; 
    a.normalize();
    
    b = v - (v * a) * a;
    b.normalize();
    
    c = w - (w * a) * a - (w * b) * b;
    c.normalize();

    d = z - (z * a) * a - (z * b) * b - (z * c) * c;
    d.normalize();
    
    cout << endl << "Układ po ortogonalizacji." << endl << endl;
    
    cout << "a = " << a << endl;    
    cout << "b = " << b << endl;    
    cout << "c = " << c << endl;
    cout << "d = " << d << endl;
    
    return 0;
}
```

Wynikiem działania powinno być

```
Układ po ortogonalizacji.

a = (0,0.57735,0.57735,0.57735)
b = (0.774597,-0.516398,0.258199,0.258199)
c = (0.507093,0.507093,-0.676123,0.169031)
d = (0.377964,0.377964,0.377964,-0.755929)
```

Wskazówka - przykładowa implementacja metody setCoordinate

```c++

void Vect::setCoordinate(int n, double c)
{
    assert(n >= 0 && n < getDimension());
    
    v[n] = c;
}
```

Kilka uwag.

- Klasa niewiele różni się od klasy Point. Trzeba jednak użyć pętli (bo wymiar nie jest z góry znany),
    uwzględnić problemy związane z dynamiczną alokacją tablicy v i używać więcej asercji, bo nie możemy
    np. dodać do siebie wektora z R^3 i wektora z R^4.
- Należy zaimplementować konstruktor kopiujący i operator= tak, by tworzyły kopię tablicy zawierającej współrzędne. Domyślnie generowany kod nie będzie działał prawidłowo. Dlaczego?
- Używaj funkcji assert() by sprawdzać kompatybilość typów (wymiar wektora) i zakresy.
- Operator + zaimplementuj za pomocą operatora +=, podobnie z -.
- Operacje w * d i d * w (w - wektor, d - skalar) to te same operacje. Nie duplikuj kodu.
- Użyj iloczynu skalarnego, by obliczyć normę wektora. Nie duplikuj kodu!
- Normalizując wektor upewnij się, że nie dzielisz przez 0

## <a name="z3"></a> Trzecie zajęcia, 12 marca 2015

- Zabawa w klasy - prezentacja na przykładzie implementacji klasy Point.

### Zadania domowe. Termin: 25 marca 2015, godz 23:59.

- Skopiuj pliki z katalogu zpk2014/z3/ do swojego katalogu w home/

- Zmodyfikuj klasę Point tak, by reprezentowała punkty z przestrzeni trójwymiarowej

- Zmodyfikuj program area.cpp tak, by obliczał pole trójkąta umieszczonego w 3D (wskazówka: skorzystaj ze wzoru Herona)

## <a name="z2"></a> Drugie zajęcia, 5 marca 2015

- Omówienie zadań domowych.

- Omówienie zadań z "gwiazdką" z pracy domowej:
    * [[Stół*|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/sto/]]
    * [[Wielkanoc*|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/wie/]]
    * [[Czy się zatrzyma?*|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/czy/]]

- Omówienie algorytmów do zadań z drugiej pracy domowej.

    * [[Silnia|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/sil/]]:
        układ dwójkowy, zakresy typów całkowitoliczbowych, [[przekroczenie zakresu|https://www.ima.umn.edu/~arnold/disasters/ariane.html]]
    * [[Na przemian|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/nap/]]:
        jednoczesne wypisywanie i czytanie danych, obliczenia na bieżąco
    * [[Pierwszy i ostatni|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/pie/]]:
        [[dlaczego pieniędzy nie reprezentujemy za pomocą typu float?|http://stackoverflow.com/questions/3730019/why-not-use-double-or-float-to-represent-currency/3730040#3730040]], [[błędy zaokrągleń|https://www.ima.umn.edu/~arnold/disasters/patriot.html]], schemat blokowy rozwiązania
    * [[Liczby pierwsze|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/lic/]]:
        liczba złożona ma dzielnik nie większy od jej pierwiastka, jak sprawdzić, że d <= pierwiastek(l)?
    * [[Palindrom|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/pal/]]:
        klasa string i jej metody ([], .length())
    * [[Oceny|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/oce/]]:
        kubełki (przykład - zliczanie samogłosek); litery jako liczby, arytmetyka na literach
    * [[Największy wspólny dzielnik|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/nwd/]]:
        napisz funkcję obliczającą nwd(a,b) i uogólnij wzór nwd(a,b,c) = nwd(nwd(a,b),c).
    * [[Wicemistrz|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/wic/]]:
        napisz funkcję int najwieksza_mniejsza(int t[], int m) 
        obliczającą największą liczbę w tablicy t mniejszą od m.
    * [[Duże liczby|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/duz/]]:
        jak reprezentować relacje "=, <=, >=, >" za pomocą relacji ">"?
        jak zaimplementować relację ">" na napisach reprezentujących liczby?
    * [[Koło|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/kol/]]:
        formatowanie wyjścia (manipulatory setprecision i fixed)
    * [[Ostatnia cyfra|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/ost/]]:
        przepełnianie zakresu, obliczenia modulo 10, jak można wykorzystać cykl w ciągu ostatnich cyfr?
    * [[Dwa markety|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/dwa/]]:
        algorytmy "brute force", schemat blokowy rozwiązania

### Zadania domowe. Termin: 11 marca 2015, godz 23:59.

* Rozwiąż zadania z "gwiazdką" wymienione powyżej. Wynikiem powinny pliki: 

> sto.cpp, wie.cpp, czy.cpp

zamieszczone w katalogu home/\<Twój nick\>/z1/ w repozytorium.

* Przerób lekcje "Pętla for i tablice", "Więcej o pętlach i tablicach", "Funkcje", "Efektywność programów" z kursu [[wstępu do programowania|http://main2.edu.pl/main2/courses/show/6/]].

* Rozwiąż zadania z kursu. Zadania z gwiazdką z nowych lekcji nie są obowiązkowe. Wynikiem powinny pliki: 

> sil.cpp, nap.cpp, pie.cpp, (pap.cpp), lic.cpp, pal.cpp, oce.cpp, (szy.cpp),
> nwd.cpp, wic.cpp, duz.cpp, (wes.cpp), kol.cpp, ost.cpp, dwa.cpp, (tas.cpp)

zamieszczone w katalogu home/\<Twój nick\>/z2/ w repozytorium. (Nazwy plików w nawiasach odpowiadają zadaniom nieobowiązkowym.)

* Swoje rozwiązania przetestuj zgłaszając je w serwisie [[MAIN2|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/submissions/]].

## <a name="z1"></a> Pierwsze zajęcia, 26 lutego 2015

- [[Konfiguracja kont i oprogramowania|konfiguracja]].

- Prezentacja na temat zajęć.

- Omówienie zadań domowych. Pełne rozwiązanie zadania [[początek|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/poc/]] i schematy blokowe pozostałych zadań.

### Zadania domowe. Termin: 4 marca 2015, godz 23:59.

* Przerób lekcje "Pierwszy program w C++", "Wczytywanie, wypisywanie, zmienne", "Instrukcja warunkowa if", "Instrukcja przypisania i typ znakowy char", "Pętla while" z kursu [[wstępu do programowania|http://main2.edu.pl/main2/courses/show/6/]]. 

* Rozwiąż zadania z kursu. Zadania z gwiazdką nie są w tej pracy domowej obowiązkowe. Wynikiem powinny pliki: 

>  nao.cpp, pro.cpp, cza.cpp, max.cpp, cwi.cpp, tro.cpp, (sto.cpp), 
> lan.cpp, kod.cpp, pod.cpp, (wie.cpp), pot.cpp, pom.cpp, lus.cpp, (czy.cpp)  

zamieszczone w katalogu home/\<Twój nick\>/z1/ w repozytorium.

* Swoje rozwiązania przetestuj zgłaszając je w serwisie [[MAIN2|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/submissions/]].