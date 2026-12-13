# Dziennik użycia AI

Zapisuj tu każde istotne pytanie do narzędzia AI (czat, generator kodu, asystent w edytorze). Deklaracja jest obowiązkowa, także wtedy, gdy z AI nie korzystasz: wpisz wtedy wiersz „nie korzystałem” przy danym ćwiczeniu.

Odpowiedź AI nie jest źródłem, dopóki jej nie sprawdzisz. Wpis z wynikiem **błąd** zostaw — nie kasuj go po poprawce. Takie wpisy przydają się na ćwiczeniu 6 i w muzeum błędów.

Data w postaci `RRRR-MM-DD`. W kolumnie „wynik” wpisz `OK` albo `błąd`.

| Data | Ćwiczenie | Narzędzie | Czego zapytałem (prompt) | Skrót odpowiedzi | Jak sprawdziłem | Wynik |
| 13.12.2026 | Ćw1 | gpt-gemini | wykonuje zadanie na github, ma byc w javascript dzialac w przegladarce, zwracac tekst w czudzyslowie tak "1011" a nie jako liczbe, to ma byc po prostu sama funkcja 
    Zwróć tekst z samych znaków 0 i 1, bez przedrostka.
    Przykład: naBity(13) ma zwrócić "1101". Liczba 0 ma zwrócić "0".
    } | function naBity(liczba) {
  return liczba.toString(2);
} | uzylem gemini do sprawdzania gpt, pytajac o logike i by pokazał wynik| poprawny|
| 13.12.2026 | Ćw1 | gpt-gemini | // POZIOM 0.
    // Zwróć tekst z wielkich znaków 0-9 i A-F, bez przedrostka.
    // Przykład: naHex(13) ma zwrócić "D", naHex(255) ma zwrócić "FF". | function naHex(liczba) {
  return liczba.toString(16).toUpperCase();
} | sprawdzilem gpt przy uzyciu gemini | poprawne |
| --- | --- | --- | --- | --- | --- | --- |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-01-01 | 1 | (przykład — usuń ten wiersz) | Zamień liczbę 13 na zapis dwójkowy, samymi znakami 0 i 1 | 1101 | Policzyłem ręcznie: 13 = 8 + 4 + 1, czyli 1101 | OK |
| | | | | | | |

## Czego tu nie wpisuj

- haseł, kluczy API, tokenów, ciasteczek sesji,
- imienia i nazwiska, numeru albumu, adresu, numeru PESEL, prywatnych wiadomości,
- całych zrzutów czatu, jeśli zawierają cokolwiek z listy powyżej — wystarczy skrót.
