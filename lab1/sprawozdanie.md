# Laboratorium 1 – Podstawy pracy z agentem AI

- **Repozytorium** — [agents-ml-course-2026](https://github.com/dwiezmije-ux/agents-ml-course-2026.git)
- **Aplikacja** — OpenAI Codex
- **Model** — GPT-6.2 Sol
- **Poziom rozumowania** — średni

## 1. Zlecony wynik, dozwolone zmiany i informacje do odbioru

W pierwszym etapie zleciłam agentowi uruchomienie gotowego skryptu `describe_data.py` na danych `data/exercise.csv`, zapis raportu `results/exercise-summary.json` i uruchomienie dostarczonego testu. W drugim etapie zleciłam zmianę etykiety jednej wiadomości z `ham` na `spam`, sprawdzenie pozostałej zawartości CSV i ponowne wygenerowanie raportu.

Ustaliłam, że agent ma uzyskać moją zgodę przed wykonaniem każdej komendy. Zezwoliłam na zapis raportu i zmianę jednego pola `label` w CSV. Kod skryptu, kod testu i pozostałe dane miały zostać zachowane. Do odbioru poprosiłam o pokazanie poleceń, rzeczywistych wyników terminala, zawartości raportu, wyniku testu oraz porównania liczebności i sum kontrolnych przed zmianą i po niej.

## 2. Jak powstał raport

Wejściem był plik `data/exercise.csv` z wiadomościami z publicznego korpusu Apache SpamAssassin. Katalog roboczy `lab1/project` sprawdziliśmy poleceniem `Get-Location`. Raport utworzyliśmy poniższym poleceniem.

```powershell
python describe_data.py --data data/exercise.csv --out results/exercise-summary.json
```

- **Model AI** dobrał polecenie na podstawie instrukcji projektu, wskazał pliki wejściowy i wyjściowy oraz wyjaśnił zwrócony wynik.
- **Aplikacja Codex** umożliwiła mi zatwierdzenie polecenia. Jej narzędzie terminalowe (`exec_command`) przekazało polecenie do PowerShella i zwróciło tekst z terminala oraz kod zakończenia procesu.
- **Mój komputer z Windows** uruchomił Pythona 3.11.9. Interpreter wykonał skrypt, który odczytał CSV, zliczył etykiety i zapisał raport na dysku.

Podczas sprawdzania środowiska polecenie `py -3 --version` w sesji agenta zakończyło się błędem uruchomienia interpretera. W moim własnym terminalu to polecenie zwróciło Python **3.14.11**. W sesji agenta `python --version` początkowo zwróciło błąd dostępu. Ponowienie poza ograniczeniami sesji zwróciło Python **3.11.9**, a tę wersję potwierdziło później pole `runtime.python_version` w raporcie.

Pierwsze wykonanie skryptu zakończyło się kodem `0`. Terminal wypisał ścieżkę raportu po komunikacie `Report saved` i podał wynik **8 wiadomości, w tym 5 `ham` i 3 `spam`**. Odczytaliśmy plik z tej ścieżki i sprawdziliśmy, że `input_file` wskazuje na `data/exercise.csv` podany w poleceniu, a liczebności w JSON-ie zgadzają się z wynikiem z terminala. Porównaliśmy je też z etykietami ośmiu wpisów przypisanych do `exercise.csv` w `data/manifest.json`. W manifeście było 5 wpisów `ham` i 3 wpisy `spam`. Pole `input_sha256` w pierwszym raporcie miało tę samą wartość co SHA-256 dla `exercise.csv` w manifeście.

Po edycji CSV drugie wykonanie również zakończyło się kodem `0` i zapisało **8 wiadomości, w tym 4 `ham` i 4 `spam`**. Pole `total_messages` oznacza liczbę rekordów CSV, a `label_counts` podaje, ile rekordów miało każdą etykietę. Treść jednej wiadomości może zajmować kilka linii, dlatego skrypt liczy rekordy CSV.

[Końcowy raport `exercise-summary.json`](project/results/exercise-summary.json)

## 3. Wyjaśniony fragment kodu i mały przypadek

Omówiłam z agentem funkcję `describe()` w pliku `project/describe_data.py`, szczególnie instrukcję wykonywaną w pętli po rekordach.

```python
counts[row["label"]] += 1
```

Słownik `counts` zaczyna od dwóch liczników ustawionych na zero. `row["label"]` pobiera etykietę bieżącej wiadomości z CSV i wskazuje, który licznik zwiększyć. Skrypt bierze etykietę z danych, więc słowa obecne w treści wiadomości nie wpływają na zliczanie.

W przykładzie z pięcioma wiadomościami agent pokazał kod bez podawania wyniku. Dla kolejności `ham`, `spam`, `ham`, `spam`, `ham` zapisałam ręcznie stany liczników `(ham, spam)` po każdej iteracji: `(1, 0)`, `(1, 1)`, `(2, 1)`, `(2, 2)` i `(3, 2)`. Przewidziałam więc, że `print(counts)` wypisze **3 `ham` i 2 `spam`**, a agent sprawdził moje obliczenia. Trzecia wiadomość zawierała słowo „spam” w treści, ale miała etykietę `ham`, więc zwiększyła licznik `ham`. To pokazało mi, że o wyborze licznika decyduje pole `label`.

## 4. Uruchomienie gotowego testu

Agent wykonał poniższe polecenie z katalogu `lab1/project`.

```powershell
python -B -m unittest discover -s tests -v
```

Opcja `-B` wyłączyła zapisywanie plików `.pyc` przez interpreter uruchamiający `unittest`. Terminal pokazał `Ran 1 test in 0.262s` i `OK`, a proces zakończył się kodem `0`.

Test `test_cli_writes_expected_counts` uruchomił skrypt na pliku `tests/fixtures/messages.csv` z trzema sztucznymi wiadomościami. Sprawdził pomyślne zakończenie skryptu, zapis i odczyt pliku JSON, ścieżkę wejściową oraz oczekiwane liczebności: **3 wiadomości, w tym 2 `ham` i 1 `spam`**. Raport testowy powstał w katalogu tymczasowym usuwanym po teście. Dodatkowo porównaliśmy odczyty mojego raportu ćwiczeniowego sprzed testu i po nim. Ich treść była identyczna.

## 5. Zmiana etykiety i porównanie wyników

Poprosiłam agenta o zaproponowanie wiadomości, której etykietę można zmienić. Agent wskazał `exercise-001`, której plik źródłowy omawialiśmy wcześniej, i zaproponował zmianę etykiety z `ham` na `spam`. Zaakceptowałam tę propozycję. Agent już przy jej przedstawieniu podał oczekiwane liczebności: **4 `ham` i 4 `spam`**. Zwróciłam uwagę, że chciałam najpierw sama sprawdzić wynik. Przed ponownym uruchomieniem skryptu potwierdziłam, że spodziewam się podanych liczebności.

Do edycji użyliśmy parsera CSV, który odnalazł rekord po `message_id` także przy wielowierszowej treści. Następnie agent zmienił wyłącznie pole `label`. Pierwsza próba kontroli przez `git diff` nie powiodła się, ponieważ PowerShell w sesji agenta nie znalazł polecenia `git`. Agent odtworzył więc poprzednią etykietę wyłącznie w pamięci i policzył SHA-256 tak odtworzonego CSV. Suma zgadzała się z sumą oryginału, co potwierdziło, że poza etykietą `exercise-001` zawartość CSV się nie zmieniła. Na dysku pozostała etykieta `spam`.

Po edycji musiałam ponownie uruchomić skrypt, ponieważ raport JSON zawiera wynik z chwili jego wygenerowania. Sama zmiana CSV nie przelicza zapisanych liczebności ani sumy kontrolnej. Ponowne uruchomienie z tym samym `--out` nadpisało raport wynikiem z aktualnych danych.

| Wartość | Przed zmianą | Po ponownym uruchomieniu |
|---|---:|---:|
| Wszystkie wiadomości | 8 | 8 |
| `ham` | 5 | 4 |
| `spam` | 3 | 4 |

Suma SHA-256 zmieniła się z `95e9049fe9f1283ba65514c7060499d175deaa88cd8c582097ced4cceed6ed07` na `7dc8080df480e67e5361218ae0e75f26c963ede9d72788985b25cedb818b8152`. Poleceniem `Get-FileHash -LiteralPath 'data/exercise.csv' -Algorithm SHA256` sprawdziliśmy, że nowa suma zapisana w raporcie jest zgodna z sumą obliczoną bezpośrednio z aktualnego CSV. Wynik **4 `ham` i 4 `spam`** zgodził się z oczekiwaniem.
