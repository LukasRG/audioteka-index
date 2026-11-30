# Audioteka index

Publiczny indeks katalogu [Audioteki](https://audioteka.com/pl/): tytuł, autor, okładka, cena, ocena Audioteki, Klub i kategorie. Plik: [`data/audioteka-index.json`](data/audioteka-index.json), jedna książka na linię.

- Źródło: strony `/pl/katalog/<kategoria>/`, które robots.txt Audioteki dopuszcza. Robot pobiera 1 stronę na 1,5 s, raz w tygodniu.
- Brak danych z Lubimy Czytać i innych serwisów.
- Niezależny projekt hobbystyczny, niepowiązany z Audioteką.

Format: `{"v":1,"at":"<ISO>","cats":[...],"books":[[slug, tytuł, autor, okładka, ocenaAtk, cena, klub, [indeksy kategorii]], ...]}`.
Okładka to ścieżka po `https://atkcdn.audioteka.com/`, slug to część po `/pl/audiobook/`.
