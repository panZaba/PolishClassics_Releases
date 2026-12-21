# PolishClassics_Releases

Publiczne wydania tarcz na zegarki Wear OS: **Polonez** (jest), wkrótce Maluch, Warszawa i Polonez Caro.

To repozytorium zawiera tylko gotowe pliki. Powstają automatycznie w prywatnym repozytorium z kodem
i są tu publikowane jako wydania (*Releases*):

- `polonez-<wersja>.apk` i podgląd `polonez-<wersja>.png`: gotowa tarcza,
- `catalog.json`: lista tarcz z wersjami, sumami kontrolnymi i adresami plików.

Najnowszy katalog zawsze jest pod adresem:

```
https://github.com/<właściciel>/PolishClassics_Releases/releases/latest/download/catalog.json
```

Aplikacja na telefon (w przygotowaniu) czyta ten katalog, prowadzi krok po kroku przez połączenie z zegarkiem
i instaluje wybraną tarczę. Do czasu jej wydania tarczę można zainstalować ręcznie przez ADB (wymaga Wear OS 4 lub nowszego).

## Ważne

- Tarcze są podpisane jednym stałym kluczem. Aktualizacja instaluje się „na wierzch" tylko wtedy, gdy klucz jest ten sam.
- Projekt jest hobbystyczny i niekomercyjny. Nazwy modeli samochodów należą do ich właścicieli i służą wyłącznie
  do opisania wyglądu tarcz.
- Licencja nie została jeszcze wybrana. Do czasu jej dodania wszystkie prawa są zastrzeżone.

Wsparcie projektu („postaw kawę") pojawi się w aplikacji na telefon.
