# Wzrost gospodarczy i handel

Interaktywna aplikacja edukacyjna do MSG, wykład 8.

Opracowanie: **dr Aleksandra Nacewska-Twardowska**, Katedra Biznesu i Handlu Międzynarodowego, Wydział Ekonomiczno-Socjologiczny Uniwersytetu Łódzkiego.

## Uruchomienie

Otwórz plik **index.html** dwukrotnym kliknięciem. Aplikacja mieści się w jednym pliku; nie wymaga instalacji, serwera, konta ani połączenia z internetem.

## Zawartość

- Wprowadzenie: 10 etapów z pytaniami. KMP, osiągalność, koszt alternatywny, produkcja i konsumpcja, handel, relacja cen, krzywe obojętności, wzrost i kraj mały/duży.
- Przypadki z wykładu: 7 zestawów. Przewidywanie przed pokazaniem skutku, odczyt punktów, handel, relacja wymienna i dobrobyt.
- Ćwiczenia: 6 zestawów po 16 pytań, wyłącznie kraj mały. Po dwa zestawy dla wzrostu zrównoważonego, ukierunkowanego na eksport i ukierunkowanego na import. Pierwszy z podpowiedziami i danymi z wykładu, drugi z nowymi liczbami i bez podpowiedzi przed odpowiedzią.
- Wynik każdego zestawu, przegląd odpowiedzi i powtórka tylko błędów. Wynik liczy pierwszą zatwierdzoną odpowiedź. Powtórka ma osobny wynik.

Samochody i odzież w przykładach 1–6. Surowiec i dobra przemysłowe wyłącznie we wzroście zubażającym. Modele zgodne z grafikami w folderze Grafiki_nowe_wersja_druga.

## Publikacja na GitHub Pages

1. Utwórz nowe repozytorium, np. **wzrost-gospodarczy-i-handel**. Dla bezpłatnej publikacji z GitHub Free wybierz repozytorium publiczne.
2. Wgraj do katalogu głównego repozytorium **index.html**, opcjonalnie także ten README i plik .nojekyll. Zatwierdź pliki.
3. W repozytorium wybierz **Settings → Pages**.
4. W sekcji **Build and deployment**, jako **Source** wybierz **Deploy from a branch**.
5. Wybierz gałąź zawierającą pliki (zwykle **main**) i katalog **/ (root)**, następnie **Save**.
6. Po zakończeniu publikacji otwórz adres wskazany w ustawieniach Pages. Zwykle ma postać https://NAZWA-UZYTKOWNIKA.github.io/NAZWA-REPOZYTORIUM/.

Nie wgrywaj samego ZIP-a ani folderu nadrzędnego zamiast pliku index.html w katalogu głównym. Nie są potrzebne npm, kompilacja ani zewnętrzne biblioteki. Utworzenie plików lokalnych nie publikuje strony automatycznie.

Dokumentacja: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Dane i założenia

Wartości są hipotetyczne. KMP: (x/a)^2 + (y/b)^2 = 1. Preferencje: U=x^alpha*y^(1-alpha). Produkcja maksymalizuje wartość przy cenie względnej p; konsumpcja maksymalizuje użyteczność przy dochodzie z produkcji. Bilans handlu: p × eksport = import. Preferencje są niezmienne wewnątrz danego przykładu.

W przypadku kraju dużego cena równoważy krajową podaż eksportową i zagraniczny popyt E_zag(p)=E0*p^(-epsilon). Epsilon=1,5 w zwykłych przykładach i 0,15 w przykładzie wzrostu zubażającego. To osobne scenariusze, nie kolejne etapy tej samej gospodarki.

Ćwiczenia samodzielne mają wyjściowo P0=(110;110), K0=(55;165), p=1. Po wzroście: P1=(132;132), K1=(66;198) dla wzrostu zrównoważonego; P1=(135;105), K1=(60;180) dla wzrostu ukierunkowanego na eksport; P1=(105;135), K1=(60;180) dla wzrostu ukierunkowanego na import. Odpowiedzi są całkowite lub z połówkami.

## Obsługa i dostępność

Odpowiedzi można wybierać myszą, dotykiem albo klawiaturą. Wszystkie klikalne elementy wykresu mają odpowiedniki w przyciskach. Na telefonie przycisk „Powiększ wykres” pozwala odczytywać szczegóły przez przesuwanie powiększonego rysunku. Liczby wpisuj bez jednostek, z przecinkiem lub kropką. Aplikacja odrzuca puste i nieliczbowe odpowiedzi.

Menu pozwala wrócić do rozpoczętego zestawu. Odświeżenie lub zamknięcie karty usuwa wyniki. Aplikacja nie wysyła danych o odpowiedziach, nie używa analityki i nie wymaga konta. Nie jest systemem zbierania ocen prowadzącej. W przypadku publikacji na GitHub Pages zwykłe żądanie strony obsługuje GitHub.
