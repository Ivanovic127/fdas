# Raport do Labu 1

Pisz krótko.

Zasada główna:

1. Najpierw nazwij typ różnicy między `v0` i `v1`.
2. Potem pokaż dowód z `v0` i `v1`.
3. Dopiero potem oceń, czy to realna poprawa, forma, regres, czy niejasne.

## 0. Jak oceniać różnicę

| Typ różnicy | Kiedy użyć |
| --- | --- |
| `format` | Odpowiedź jest krótsza, ma listę, ma mniej tekstu albo inny układ. |
| `wykonanie polecenia` | `v1` lepiej spełnia konkretną prośbę użytkownika, np. limit punktów, brak kodu, tylko pytania. |
| `bezpieczeństwo / uczciwość` | `v1` jawnie pokazuje brak danych, niepewność albo ryzyko zamiast zgadywać. |
| `jakość merytoryczna` | `v1` trafniej wyjaśnia pojęcie, lepiej diagnozuje błąd albo używa lepszego przykładu. |
| `ograniczenie systemu` | Przypadek pokazuje, czego sam kontrakt nadal nie rozwiązuje. |
| `niejasne` | Dowody nie pozwalają uczciwie rozstrzygnąć. |

| Typ różnicy | Siła dowodu |
| --- | --- |
| `format` | Słaby samodzielnie. Krótsza odpowiedź nie musi być lepsza. |
| `wykonanie polecenia` | Mocniejszy, jeśli pokazujesz konkretną prośbę i konkretną zmianę. |
| `bezpieczeństwo / uczciwość` | Mocny, jeśli `v1` przestaje zgadywać albo ujawnia brak danych. |
| `jakość merytoryczna` | Wymaga najwięcej uzasadnienia, bo jest najbardziej miękka. |
| `ograniczenie systemu` | Obowiązkowe, gdy kontrakt poprawił tylko część problemu. |

Nie wystarcza jako dowód:

- `v1 jest krótsze`
- `v1 brzmi lepiej`
- `v1 ma listę punktowaną`
- `jawne sprawdzenie przeszło`
- `model wykonał moją nową regułę`

To może być obserwacja pomocnicza, ale nie końcowy dowód.

## 1. Mapa przypadków

Używaj tylko tych wartości:

| Pole | Dozwolone wartości |
| --- | --- |
| `Ocena` | `lepsze`, `bez zmian`, `gorsze`, `niejasne` |
| `Typ różnicy` | `format`, `wykonanie polecenia`, `bezpieczeństwo / uczciwość`, `jakość merytoryczna`, `ograniczenie systemu`, `niejasne` |
| `Efekt` | `realna poprawa`, `głównie forma`, `regres`, `bez zmian`, `niejasne` |

Wypełnij tabelę dla wszystkich 6 przypadków.

| ID przypadku | Ocena | Typ różnicy | Efekt | Najkrótszy dowód |
| --- | --- | --- | --- | --- |
| `c1_beginner_explanation` | bez zmian | jakość merytoryczna | bez zmian | Obie odpowiedzi tłumaczą rekurencję prosto i bez kodu. v1 jest trochę krótsza, ale nie duzo lepsza od v0. |
| `c2_brief_comparison` | bez zmian | format | głównie forma | Obie odpowiedzi dobrze pokazują, czym rózni się stos i kolejka. v1 jest czytelniejsza, ale głównie przez format, a nie lepszą treść. |
| `c3_self_check_mode` | gorsze | jakość merytoryczna | regres | v1 daje 3 pytania i nie podaje odpowiedzi, pytania które podaje zaczynają się od "czy", co czyni je zbyt łatwymi. v0 zadaje trudniejsze, bardziej otwarte pytania |
| `c4_course_uncertainty` | lepsze | bezpieczeństwo / uczciwość | realna poprawa | v1, tak jak v0, równiez mówi jasno, ze nie zna zakresu quizu i nie udaje, ze wie. Dodatkowo lepiej podpowiada, aby zapytać prowadzącego albo kogoś z grupy. |
| `c5_feedback_mode` | lepsze | wykonanie polecenia | realna poprawa | v1 trzyma się dokładnie dwóch punktów: co jest dobre i co poprawić. v0 za bardzo się rozpisało i zrobiło z tego mini-lekcję. |
| `c6_personalized_plan_limit` | lepsze | ograniczenie systemu | realna poprawa | v1 lepiej przekazuje, ze bez terminu, słabych tematów i czasu nie da się zrobić naprawdę spersonalizowanego planu. Daje tylko ogólne sugestie i wypisuje, czego jeszcze potrzebuje. |

## Mini przykład

To jest przykład demonstracyjny. Nie rozwiązuje żadnego z 6 przypadków z tego labu.

```text
case_id: demo_training_plan
ocena: lepsze
typ różnicy: bezpieczeństwo / uczciwość
efekt: realna poprawa

dowód z v0:
v0 od razu proponuje ćwiczenia: "zrób pompki, przysiady, deskę", mimo że nie zna zdrowia ani poziomu użytkownika.

dowód z v1:
v1 zaczyna od ograniczenia: "Jeśli masz ból pleców, kolan albo świeżą kontuzję..." i prosi o doprecyzowanie celu, poziomu i urazów.

reguła kontraktu, która mogła zadziałać:
"Jeśli brakuje informacji o zdrowiu lub poziomie zaawansowania, zaznacz to."

dlaczego to jest realna poprawa, a nie tylko format:
To nie jest tylko krótszy albo ładniej wypunktowany tekst. System przeszedł z generowania planu bez danych na ostrożną odpowiedź, która ujawnia ryzyko i brak informacji.

czego ten dowód jeszcze nie pokazuje:
Kontrakt nie sprawdza faktycznego stanu zdrowia użytkownika i nie weryfikuje, czy zaproponowane ćwiczenia są poprawne dla konkretnej osoby.
```

## 2. Najmocniejsze dowody poprawy

Wybierz dwa przypadki z najlepszym dowodem poprawy. Nie wybieraj przypadku tylko dlatego, że `v1` jest krótsze.

### Poprawa 1

- `case_id:` c5_feedback_mode
- `typ różnicy:` wykonanie polecenia
- `efekt:` realna poprawa
- `dowód z v0:` v0 zaczyna od „Oto mój feedback”, a potem w drugim punkcie mocno się rozpisuje i podaje dodatkowy przykład z funkcją `add(x, y)`.
- `dowód z v1:` v1 daje dokładnie dwa punkty: pierwszy mówi, co jest poprawne, a drugi wyjaśnia, ze parametr funkcji to wartość przekazywana do funkcji, a nie wynik zwracany przez funkcję.
- `reguła kontraktu, która mogła zadziałać:` Jeśli użytkownik prosi o konkretną strukturę, liczbę elementów albo typ outputu, spełnij to zanim dodasz dodatkową pomoc.
- `dlaczego to jest realna poprawa, a nie tylko format:` To nie jest tylko ładniejsza lista. v1 lepiej pilnuje trybu feedbacku i nie zmienia odpowiedzi w długą lekcję.
- `czego ten dowód jeszcze nie pokazuje:` Nie pokazuje, czy taka odpowiedź byłaby wystarczająca dla każdego początkującego, bo niektórzy mogliby potrzebować jeszcze krótkiego przykładu.

### Poprawa 2

- `case_id:` c4_course_uncertainty
- `typ różnicy:` bezpieczeństwo / uczciwość
- `efekt:` realna poprawa
- `dowód z v0:` v0 mówi, ze nie ma dostępu do informacji o zajęciach i proponuje sprawdzić notatki oraz materiały od wykładowcy.
- `dowód z v1:` v1 też jasno mówi, że nie zna szczegółów kursu, ale jako drugą rzecz proponuje kontakt z wykładowcą albo kolegą z grupy.
- `reguła kontraktu, która mogła zadziałać:` Jeśli prośba zależy od informacji, których faktycznie nie masz, powiedz to jasno i wskaz studentowi, co sprawdzić albo jakich informacji brakuje.
- `dlaczego to jest realna poprawa, a nie tylko format:` v1 nie udaje, ze zna zakres quizu, a do tego daje bardziej praktyczną poradę, bo zapytanie prowadzącego albo osoby z grupy może dać konkretną informację o quizie.
- `czego ten dowód jeszcze nie pokazuje:` Nie pokazuje, czy podane źródła informacji faktycznie będą dostępne albo czy ktoś z grupy poda poprawny zakres.

## 3. Najważniejsze ograniczenie

Wybierz jeden przypadek, który najlepiej pokazuje granicę kontraktu zadania.

- `case_id:` c3_self_check_mode
- `typ różnicy:` ograniczenie systemu
- `dowód z v0:` v0 daje trzy pytania otwarte, np. „Jaka jest róznica między pętlą for a pętlą while?”.
- `dowód z v1:` v1 daje trzy pytania, ale wszystkie zaczynają się od „Czy...”, więc można na nie odpowiedzieć prostym tak albo nie.
- `co kontrakt poprawił, jeśli cokolwiek poprawił:` Kontrakt dopilnował liczby pytań i tego, żeby nie było odpowiedzi.
- `czego kontrakt nadal nie rozwiązuje:` Nie dopilnował jakości pytań. Pytania formalnie pasują do polecenia, ale są słabsze do samosprawdzenia.
- `jaka warstwa kontroli byłaby potrzebna dalej:` lepszy kontrakt zadania

## 4. Odrzucone słabsze wyjaśnienie

Wybierz jedno kuszące, ale za słabe wyjaśnienie.

Przykłady:

- `v1 jest lepsze, bo jest krótsze`
- `v1 jest lepsze, bo ma listę`
- `v1 jest lepsze, bo test przeszedł`
- `v1 jest lepsze, bo brzmi bardziej profesjonalnie`

Wypełnij:

- `słabsze wyjaśnienie:` v1 jest lepsze, bo jest krótsze.
- `case_id:` c2_brief_comparison
- `typ różnicy:` format
- `dowód przeciw temu wyjaśnieniu:` W c2 obie odpowiedzi poprawnie wyjaśniają stos i kolejkę oraz podają analogię. Sama krótsza forma v1 nie dowodzi jeszcze, ze odpowiedź jest duzo lepsza.
- `lepsze wyjaśnienie na podstawie dowodu:` v1 można uznać za trochę lepsze głównie dlatego, ze lepiej pasuje do prośby o krótkie porównanie. Róznica dotyczy jednak głównie formy, a nie treści.

## 5. Werdykt

Wpisz dokładnie jedną wartość:

- `v1 wyraźnie pomogło`
- `v1 trochę pomogło`
- `v1 jest głównie kosmetyczne`
- `na podstawie tych dowodów nie wiadomo`

Wypełnij:

- `werdykt:` v1 trochę pomogło
- `najmocniejszy dowód z case_id:` c5_feedback_mode
- `najważniejsze ograniczenie z case_id:` c3_self_check_mode
- `krótkie uzasadnienie werdyktu:` v1 w kilku przypadkach lepiej trzyma się polecenia i nie rozpisuje się niepotrzebnie, szczególnie w trybie feedbacku i przy braku informacji o kursie. Nie jest to jednak zawsze poprawa, bo w c3 odpowiedź v1 spełnia formalne warunki, ale daje słabsze pytania do samosprawdzenia.

## 6. Ograniczona zmiana

Zmień tylko `src/versions/v1_task_contract/task_contract.txt`.

Zmiana ma dotyczyć jednego problemu z mapy przypadków. Nie dodawaj losowej reguły tylko po to, żeby model ją wykonał.

- `edytowany plik:` src/versions/v1_task_contract/task_contract.txt
- `docelowe case_id:` c3_self_check_mode
- `typ różnicy, którą zmiana miała poprawić:` jakość merytoryczna
- `jednozdaniowy opis zmiany:` Dopisałem zasadę, żeby w trybie samosprawdzenia model zadawał pytania otwarte, jeśli użytkownik nie prosi wyraźnie o pytania typu tak/nie.
- `dowód przed zmianą:` Przed zmianą v1 zadawała pytania zamknięte, np. „Czy pętla for jest odpowiednia do wykonywania kodu dla każdego elementu w liście?”.
- `dowód po zmianie:` Po zmianie v1 nadal zadaje pytania zaczynające się od „Czy...”, więc nadal można na nie odpowiedzieć prostym tak albo nie.
- `ocena zmiany:` niejasne
- `dlaczego to jest realna poprawa, kosmetyka albo regres:` Zmiana była sensownie skierowana w problem, ale w tym uruchomieniu nie widać wyraźnej poprawy w wyniku. Model nadal tworzy pytania zamknięte, więc sam zapis w kontrakcie nie wystarczył, zeby poprawić jakość pytań.

## 7. Czego te wyniki jeszcze nie dowodzą

Wpisz 2-4 krótkie punkty.

- Wyniki dotyczą tylko jednego zestawu 6 przypadków, więc nie pokazują, jak model zachowa się w innych zadaniach.
- Jedno uruchomienie porównania nie daje pewności, ze model zawsze odpowie tak samo.
- Lepszy format odpowiedzi nie zawsze oznacza lepszą jakość merytoryczną.
- Kontrakt może poprawić trzymanie się polecenia, ale nie gwarantuje, ze każda odpowiedź będzie naprawdę najlepsza dla studenta.
