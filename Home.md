Welcome to the Android-RE-Training wiki!
🛡️ FridaLab Wiki: Challenge 1 (Manual Injection)
📋 Opis zadania
podpowiedz zadanie można zrealizować na obrazie systemu z poprzednich zadań po odblokowania root. Jeśli jednak ktoś chciałby zrealizować to w innej kolejności bądz nie poradził sobie z poprzednimi zadaniami to może skorzystać z specjalnego obrazu przygotowanego do tego zadania.

Cel: Zmienić wartość zmiennej statycznej chall01 w klasie uk.rossmarks.fridalab.challenge_01 na wartość 1.
Metoda: Użycie interaktywnej konsoli Frida (REPL) do wykonania kodu JavaScript bezpośrednio w pamięci RAM aplikacji.
🛠️ Krok 1: Przygotowanie środowiska (Sanity Check)

Zanim zaczniesz wstrzykiwać kod, musisz upewnić się, że masz pełny dostęp do systemu operacyjnego Android.

    Uzyskaj uprawnienia roota:
    code Bash

    
adb root

  

Wyłącz moduł bezpieczeństwa SELinux:
Jest to krytyczne na nowszych Androidach. Bez tego Frida nie "widzi" procesów Javy.
code Bash

    
adb shell "setenforce 0"

  

Uruchom serwer Fridy:
code Bash

        
    adb shell "/data/local/tmp/frida-server &"

      

🚀 Krok 2: Połączenie z aplikacją

Uruchom aplikację FridaLab na emulatorze ręcznie, a następnie podepnij się do niej z terminala Linux:
code Bash

    
frida -U -n uk.rossmarks.fridalab (jesli nie zadziała frida-ps -Ua i numer procesu po -p zamiast identyfikatora)

  

    -U: Połącz z urządzeniem USB/Emulatorem.

    -n: Podepnij się pod nazwę pakietu (Name).

💉 Krok 3: Wstrzykiwanie kodu (Direct Console)

Gdy zobaczysz znak zachęty [Android Emulator 5554::uk.rossmarks.fridalab]->, oznacza to, że jesteś wewnątrz procesu.

    Sprawdź dostępność Javy:
    Wpisz w konsoli Fridy i naciśnij Enter:
    code JavaScript

    
Java.available

  

Powinieneś otrzymać: true.

Wykonaj "Hooking" (Zmiana wartości):
Skopiuj i wklej całą poniższą linię do konsoli Fridy:
code JavaScript

        
    Java.perform(function() { var c = Java.use("uk.rossmarks.fridalab.challenge_01"); c.chall01.value = 1; console.log("HACKED!"); });

      

✅ Krok 4: Weryfikacja

    W konsoli Fridy powinien pojawić się napis: HACKED!.

    Spójrz na emulator. Kliknij przycisk CHECK.

    Pierwsza linijka tekstu powinna zmienić kolor na ZIELONY.


___________________________________________________________________________________________________________________________________________________________









🔍 Challenge 2 : Hidden Secret (Static Analysis - JADX)
📋 Opis zadania

Cel: Odnaleźć "tajne hasło" (hardcoded password) ukryte w kodzie źródłowym aplikacji Android.
Metoda: Użycie dekompilatora JADX-GUI do odtworzenia kodu Java z pliku binarnego APK i przeprowadzenie analizy statycznej.
🛠️ Krok 1: Przygotowanie narzędzi

Zanim zaczniesz analizę, musisz uruchomić dekompilator i wczytać plik "ofiary".

    Uruchom JADX-GUI:
    Otwórz terminal w swojej maszynie VM i przejdź do folderu z binariami:
    code Bash

    
cd ~/Downloads/jadx/bin
./jadx-gui

  

Wczytaj plik APK:
W oknie JADX kliknij File -> Open file i wybierz swój plik:
code Text

        
    app-debug.apk

      

    Zaczekaj na dekompilację:
    Spójrz na pasek postępu w prawym dolnym rogu. Gdy zniknie, kod jest gotowy do czytania.

🚀 Krok 2: Nawigacja po strukturze projektu

Musisz odnaleźć kod napisany przez programistę, ignorując biblioteki systemowe.

    Rozwiń drzewo plików:
    W panelu po lewej stronie rozwiń folder:
    Source code

    Zlokalizuj główną aktywność:
    Szukaj folderu o nazwie Twojej paczki (np. com.example.reverse_exercise).
    Otwórz plik:
    code Text

        
    MainActivity

      

🔍 Krok 3: Analiza kodu (Inżynieria wsteczna)

Twoim zadaniem jest znalezienie logicznego sprawdzenia hasła wewnątrz klasy MainActivity.

    Znajdź obsługę przycisku:
    Szukaj metody onCreate oraz przypiętego do przycisku słuchacza:
    btnCheck.setOnClickListener(...)

    Zidentyfikuj instrukcję warunkową:
    Szukaj porównania tekstowego. W dekompilowanym kodzie Java będzie to wyglądać mniej więcej tak:
    code Java

        
    if (input.equals("TWOJE_TAJNE_HASLO")) {
        // Kod wykonany po podaniu dobrego hasła
    }

      

    Zanotuj odnaleziony ciąg znaków (Flagę).

✅ Krok 4: Weryfikacja

    Uruchom aplikację:
    Włącz emulator w Android Studio i zainstaluj na nim plik app-debug.apk.

    Przetestuj hasło:
    Wpisz w pole tekstowe hasło, które znalazłeś w JADX.

    Sukces:
    Jeśli po kliknięciu przycisku zobaczysz komunikat "Hasło poprawne!" (Toast), zadanie zostało wykonane pomyślnie.

💡 Podpowiedzi (Gdy utkniesz)

    Globalne wyszukiwanie: Jeśli nie możesz znaleźć pliku, naciśnij Ctrl + Shift + F i wpisz tekst, który widzisz na przycisku w aplikacji (np. "Sprawdź").


    Zaciemnianie: Jeśli widzisz nazwy takie jak a, b, c zamiast MainActivity, oznacza to, że aplikacja używa ProGuarda (zaciemniania kodu). Szukaj wtedy po napisach (strings).