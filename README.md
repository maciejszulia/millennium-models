# Minimalne modele 7 problemów milenijnych

**OSTRZEŻENIE:** Nie cytuj żadnej propozycji z repozytorium `millennium-models` jako dowodu. Każda propozycja dla problemu otwartego ma brakujący krok, którego dowodu autor nie zna.

## Streszczenie

Repozytorium sprowadza 7 problemów milenijnych do 3 modeli. W modelu teza ma dowód z co najwyżej 4 wierszy albo sprawdzian liczbowy. Repozytorium nie zawiera dowodu żadnego problemu otwartego: każda propozycja kończy się nazwanym brakującym krokiem. Algorytm 2 wątków szuka na przemian dowodu i kontrprzykładu. Wątek kontrprzykładów istnieje dla hipotezy Riemanna i nie znalazł naruszenia dla $n$ od 2 do 1 000 000 włącznie. Sprawdzian 15 liczy formę Weila, do której wchodzi tylko liczba pierwsza 2: na 20 funkcjach bazowych forma jest dodatnia. Sprawdzian 16 pokazuje metodę Stepanova: zera wysokiego rzędu ograniczają liczbę punktów krzywej bez geometrii. 4 symulacje i 24 rysunki pokazują modele w 2 wymiarach i w 3 wymiarach. System Lean 4 sprawdza 16 twierdzeń o rdzeniach dowodów. Program GNU Octave powtarza 3 obliczenia w języku MATLAB.

12 dowodów zawiera sekcja „Najkrótsze dowody” w pliku [REPORT.md](REPORT.md). Każdy dowód ma co najwyżej 4 wiersze. Żaden dowód nie dotyczy problemu otwartego.

Autor: Maciej Szulia, maciej.szulia@gmail.com

## Pliki

| Plik | Zawartość |
|---|---|
| [REPORT.md](REPORT.md) | Raport: streszczenie, 12 dowodów, 3 modele, 7 propozycji, propozycje i ponumerowane etapy uzupełnienia brakujących kroków, algorytm, 16 sprawdzianów, uproszczenia, zastosowania, problematyka, dyskusja, bibliografia. |
| [references-check.md](references-check.md) | Wynik sprawdzenia 40 odsyłaczy z 2026-11-13: dane pozycji, DOI, stan potwierdzenia każdego twierdzenia. |
| [models_check.py](models_check.py) | 16 sprawdzianów. Jeżeli co najmniej 1 sprawdzian daje liczby niezgodne z twierdzeniem albo z raportem, to skrypt kończy pracę błędem. |
| [simulations.py](simulations.py) | 4 symulacje: przepływ skracający krzywą, wirowość w 2 wymiarach, orbity w potencjale $x^2y^2$, przeszukiwanie formuł 3-SAT. |
| [figures.py](figures.py) | Skrypt, który rysuje 16 rysunków PNG w bibliotekach matplotlib i seaborn. |
| [animations.py](animations.py) | Skrypt, który rysuje 3 animacje GIF i 1 rysunek PNG w bibliotece matplotlib. |
| [interactive.py](interactive.py) | Skrypt, który buduje stronę z 16 rysunkami interaktywnymi w bibliotece plotly. |
| [docs/index.html](docs/index.html) | Strona z 16 rysunkami interaktywnymi. |
| [lean/MillenniumModels/Proofs.lean](lean/MillenniumModels/Proofs.lean) | 16 twierdzeń, które sprawdza system Lean 4 z biblioteką Mathlib. |
| [lean/Figure.lean](lean/Figure.lean) | Program w języku Lean 4, który liczy punkty krzywej i rysuje 1 rysunek SVG. |
| [matlab](matlab) | 3 symulacje w języku MATLAB i skrypt `run_all.m`. Program GNU Octave 11.3.0 uruchamia każdy plik. |
| [figures](figures) | 20 rysunków PNG, 3 animacje GIF i 1 rysunek SVG. |
| [notes/navier-stokes](notes/navier-stokes) | Notatka o zastosowaniach równań Naviera–Stokesa: tekst LaTeX i PDF, stan informacji z 2026-10-01. |
| [LICENSE](LICENSE) | Licencja MIT. |

## 3 modele i 1 algorytm

| Element | Opis | Problemy |
|---|---|---|
| Model 1 | Powierzchnia $E \times E$ z 4 krzywymi i z liczbą przecięć krzywych. | Riemann, Birch i Swinnerton-Dyer (BSD), Hodge |
| Model 2 | 1 liczba na każdą skalę długości. Model pyta, w którą stronę liczba zmienia się, gdy skala maleje. | Poincaré, Yang–Mills, Navier–Stokes |
| Model 3 | Liczba zapytań algorytmu i liczba bramek obwodu. | P a NP |
| Algorytm 2 wątków | Pętla, która na przemian sprawdza teksty jako dowody i kandydatów na kontrprzykład. | każdy z 7 problemów |

## Rysunki interaktywne

Strona [maciejszulia.github.io/millennium-models](https://maciejszulia.github.io/millennium-models/) zawiera 16 rysunków interaktywnych. 5 rysunków w 3 wymiarach obraca się myszą, a 2 rysunki mają suwak czasu. Stronę buduje plik `docs/index.html`. Rysunki 3 wymiarów wymagają przeglądarki z WebGL.

Strona pobiera biblioteki plotly.js i MathJax z sieci.

## Rysunki

Tytuł każdego rysunku podaje wniosek. Podtytuł podaje, co rysunek przedstawia. Stopka podaje źródło liczb.

### 1. Hipoteza Riemanna

Brakujący krok: odpowiednik powierzchni $E \times E$ z formą przecięcia dla pierścienia liczb całkowitych.

![Lewy panel: punkty krzywej y² + y = x³ − x nad ciałem o 97 elementach. Prawy panel: pary (p, a) dla krzywych eliptycznych leżą wewnątrz paraboli a² = 4p.](figures/riemann-hasse-bound.png)

![Powierzchnia modułu funkcji dzeta nad pasem krytycznym: 6 zer leży na prostej σ = 1/2.](figures/riemann-zeta-surface.png)

Druga droga do nierówności $a^2 \le 4p$: metoda Stepanova. Wielomian $F$ ma zero rzędu co najmniej $K$ w każdym punkcie zbioru $S$, więc $K \lvert S \rvert \le \deg F$.

![Rząd zera wielomianu Stepanova F w każdym punkcie x ciała o 101 elementach. Każdy z 49 punktów zbioru S ma zero rzędu co najmniej 8, punkty poza zbiorem S mają zero rzędu 0 albo 1.](figures/riemann-stepanov-multiplicity.png)

Etap 3 brakującego kroku: forma Weila jest nieujemna, gdy do formy wchodzi tylko liczba 2. Sprawdzian 15 nie zastępuje dowodu, bo obejmuje tylko 20 funkcji bazowych. Dowód komputerowy etapu 3 podaje preprint X. Zhu z 2026 r. ([arXiv:2608.24827](https://arxiv.org/abs/2608.24827)).

![Najmniejsza wartość własna formy Weila w zależności od długości nośnika L, w skali logarytmicznej, dla 12 i 20 funkcji bazowych. Wartość spada z 3,22 × 10⁻³ dla L = ln 2 do 4,97 × 10⁻⁷ dla L = ln 3 i do wartości mniejszej niż 10⁻¹² po wejściu liczby 5.](figures/riemann-weil-positivity.png)

### 2. Hipoteza Bircha i Swinnertona-Dyera

Brakujący krok: skończoność grupy Tate'a–Szafarewicza dla krzywych o randze co najmniej 2.

![Suma ln(N_p/p) dla 4 krzywych o rangach 0, 1, 2, 3 na skali ln ln X. Nachylenie linii rośnie z rangą.](figures/bsd-product-slopes.png)

![Histogram wartości a/(2√p) krzywej 37a1 i gęstość rozkładu półokręgu.](figures/bsd-sato-tate.png)

### 3. Hipoteza Hodge'a

Brakujący krok: konstrukcja podrozmaitości dla klasy typu $(k,k)$ przy $k \ge 2$.

![Lewy panel: krata kwadratowa pokrywa się z obrazem kraty po obrocie o 90°. Prawy panel: krata prostokątna i obraz kraty po obrocie mają wspólny tylko punkt 0.](figures/hodge-lattice-rotation.png)

![Torus z 4 krzywymi: H, V, przekątna D i wykres G odwzorowania x → 3x. Krzywe D i G przecinają się w 2 punktach.](figures/model-1-torus-curves.png)

### 4. Teoria Yanga–Millsa i luka masowa

Brakujący krok: dolne ograniczenie odstępu $E_1 - E_0$, które pozostaje dodatnie w nieskończonej objętości.

![Lewy panel: 1/g² maleje liniowo do 0 na długości ℓ*. Środkowy panel: gęstość stanu podstawowego skupiona w środku i kontur potencjału z 4 otwartymi dolinami. Prawy panel: 3 poziomy energii, granica dolna i odstęp E₁ − E₀.](figures/yang-mills-coupling-and-gap.png)

![Powierzchnia potencjału x²y² w 3 wymiarach: 4 ramiona dolin i kontur poziomu podstawowego. Dno dolin ma wartość potencjału 0.](figures/yang-mills-potential-3d.png)

![Animacja: orbita klasyczna wchodzi w doliny potencjału, a gęstość kwantowa zostaje w środku.](figures/yang-mills-classical-orbit.gif)

### 5. Równania Naviera–Stokesa

Brakujący krok dla ruchu bez siły zewnętrznej: kres górny ułamka $\theta$ dla prawdziwego równania.

![Lewy panel, 3 wymiary: liczba Reynoldsa rośnie dla θ = 0,70, jest stała dla θ = 0,50 i maleje dla θ = 0,35. Prawy panel, 2 wymiary: liczba Reynoldsa maleje dla każdej z 3 wartości θ.](figures/navier-stokes-reynolds-cascade.png)

![Animacja: pole wirowości w 2 wymiarach wygładza się, a enstrofia i największa wirowość maleją.](figures/navier-stokes-vorticity-2d.gif)

### 6. Problem P a NP

Brakujący krok: dolne ograniczenie liczby bramek dla funkcji z klasy NP, które przewyższa każdy wielomian zmiennej $n$.

![Lewy panel: funkcja OR wymaga n zapytań, a certyfikat odpowiedzi 1 ma 1 bit. Prawy panel: ograniczenie ze zliczania rośnie wykładniczo, a ograniczenie dla funkcji podanej wzorem rośnie liniowo.](figures/p-vs-np-queries-and-gates.png)

![Sześcian 8 wejść o 3 bitach: 1 bit równy 1 ustala wartość OR na całej ścianie, a wartość 0 wymaga 3 zapytań.](figures/p-vs-np-cube.png)

![Mediana liczby węzłów przeszukiwania dla losowych formuł 3-SAT leży na prostej w skali logarytmicznej.](figures/p-vs-np-sat-search.png)

### 7. Hipoteza Poincarégo

Dowód istnieje (Perelman 2002, 2003a, 2003b). Model 2 odtwarza szkielet dowodu na okrągłej sferze.

![Lewy panel: przekrój sfery w 4 chwilach, coraz mniejsze okręgi. Prawy panel: r² maleje liniowo do 0 w chwili T.](figures/poincare-sphere-shrinks.png)

![Animacja: krzywa o 3 płatach kurczy się do okręgu, a pole z symulacji leży na prostej teoretycznej.](figures/poincare-curve-shortening.gif)

### 8. Algorytm 2 wątków

Algorytm kończy pracę, gdy istnieje dowód, obalenie albo kontrprzykład. Żaden algorytm nie rozpoznaje przypadku, w którym teoria nie rozstrzyga tezy.

![Schemat algorytmu 2 wątków: start, wątek dowodów, 2 pytania o dowód, wątek kontrprzykładów, pytanie o kandydata, 2 wyniki i pętla ze zwiększeniem k o 1.](figures/algorithm-two-threads.png)

### 9. Wątek kontrprzykładów dla hipotezy Riemanna

Hipoteza Riemanna jest równoważna 1 nierówności dla liczb naturalnych (Lagarias 2002). Sprawdzian 8 nie znalazł naruszenia nierówności.

![Największy iloraz w 59 przedziałach liczby n zostaje pod granicą 1. Mediana ilorazu maleje od 0,9 do 0,3. Największy iloraz 0,9886 daje liczba n = 12.](figures/riemann-counterexample-thread.png)

### 10. Rysunki z programu GNU Octave i z języka Lean

Program GNU Octave odtwarza liczby sprawdzianów 5, 9 i 10. Program w języku Lean 4 liczy ślady krzywej dla 45 liczb pierwszych.

![Powierzchnia gęstości stanu podstawowego hamiltonianu z potencjałem x²y²: gęstość skupia się w środku. Rysunek z programu GNU Octave.](figures/octave-x2y2-ground-state.png)

![Lewy panel: krzywa w 5 chwilach staje się okręgiem. Prawy panel: pole z symulacji leży na prostej teoretycznej. Rysunek z programu GNU Octave.](figures/octave-curve-shortening.png)

![Pole wirowości w chwili 0 i w chwili 8 oraz enstrofia, która maleje z 2,206 do 1,147. Skala barw obejmuje wartości od −6 do 6. Rysunek z programu GNU Octave.](figures/octave-vorticity-2d.png)

![Punkty (p, a) dla 45 liczb pierwszych p < 200 leżą wewnątrz paraboli a² = 4p. Rysunek z programu w języku Lean 4.](figures/lean-hasse-bound.svg)

## Jak powtórzyć obliczenia

Wykonaj każdy krok w tej kolejności:

1. Utwórz środowisko: `python3 -m venv .venv`.
2. Zainstaluj biblioteki: `.venv/bin/pip install -r requirements.txt`.
3. Uruchom sprawdziany: `.venv/bin/python models_check.py`. Wynik: skrypt wypisuje wiersz `all checks passed`.
4. Narysuj rysunki: `.venv/bin/python figures.py`. Wynik: katalog `figures` zawiera 16 plików PNG z tego skryptu.
5. Narysuj animacje: `.venv/bin/python animations.py`. Wynik: katalog `figures` zawiera 3 pliki GIF i 1 plik PNG z tego skryptu.
6. Zbuduj stronę interaktywną: `.venv/bin/python interactive.py`. Wynik: plik `docs/index.html`.
7. Sprawdź dowody w Lean. W katalogu `lean` wykonaj `lake exe cache get`, a potem `lake build`. Wynik: wiersz `Build completed successfully`.
8. Narysuj rysunek z Lean. W katalogu `lean` wykonaj `lake exe figure > ../figures/lean-hasse-bound.svg`.
9. Uruchom symulacje w GNU Octave: `docker run --rm -v "$PWD":/work -w /work gnuoctave/octave:11.3.0 octave-cli matlab/run_all.m`. Wynik: wiersz `all octave checks passed`.

Czasy pracy 4 skryptów: `models_check.py` 26 s i `figures.py` 46 s (pomiar: 1 przebieg z 2026-11-20); `animations.py` 66 s i `interactive.py` 24 s (pomiar: 1 przebieg z 2026-11-13). Każdy pomiar: laptop autora z 8 wątkami procesora.

## Problematyka

- Sprawdzian obejmuje skończoną liczbę przypadków. Sprawdzian nie jest dowodem. Symulacja przybliża ruch z błędem kroku czasu.
- Autor nie udowodnił żadnego brakującego kroku.
- Twierdzenie w Lean obejmuje rdzeń dowodu. Lean nie sprawdza założeń z geometrii i z analizy.
- Autor nie uruchomił plików z katalogu `matlab` w programie MATLAB.
- Sprawdzenie odsyłaczy z 2026-11-13 objęło tekst 4 prac i abstrakty 5 prac. 26 twierdzeń ma potwierdzenie tylko w źródle wtórnym, a 4 twierdzenia nie mają potwierdzenia.
- Pełną listę zawiera sekcja „Problematyka” w pliku [REPORT.md](REPORT.md).

## Documentation

- [Dokumentacja architektury (arc42, diagramy Mermaid, ADR)](docs/architecture/README.md)
