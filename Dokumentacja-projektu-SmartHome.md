
## Opis techniczny
SmartHome jest prototypem systemu zarządzania urządzeniami smart, łączący warstwę frontendową, w postaci interfejsu użytkownika, z backendem, który symuluje rzeczywiste środowisko. System został zaprojektowany w sposób mający umożliwić jak najprostszą migracje na prawdziwe urządzenia, poprzez m.in. symulowanie sieci LAN po której urządzenia się komunikują, co umożliwia wykorzystanie różnych języków programowania przy tworzeniu nowego backendu lub frontendu.

## Instalacja / uruchamianie
_Aplikacja wymaga zainstalowanej Javy (testowana wersja 23)_<br><br>
Po pobraniu kodu źródłowego należy skompilować i uruchomić klasę główną (`src/SmartHomeLauncher.java`), albo za pomocą programu GNU Make (`make`), ręcznie za pomocą `javac` i `java` lub za pomocą innego środowiska np. IntelliJ.

> ### GNU Make
> Będąc w folderze głównym projektu (gdzie znajduje się plik `Makefile`) należy wykonać poniższe komendy:
> ```
> make
> ```
> ### Ręcznie
> Będąc w folderze `src/` (gdzie znajduje się plik `SmartHomeLauncher.java`) należy wykonać poniższe komendy:
> ```
> javac --enable-preview --source 23 -d ../out/ SmartHomeLauncher.java
> cd ../out
> java --enable-preview SmartHomeLauncher
> cd ../src
> ```
> ### IntelliJ
> Po otwarciu projektu w IDE, należy wybrać plik `src/SmartHomeLauncher.java` i uruchomić go.

## Instrukcja użytkowania
Po uruchomieniu, pokażą się dwa okna: `Symulacja (Admin Environment)` i `Smart Home App`
> ### Symulacja (Admin Environment)
> UI symulacji, służy do tworzenia, modyfikowania i usuwania wirtualnych urządzeń.
> #### Elementy interfejsu
> **1. Lista urządzeń** (domyślnie pusta). Po dodaniu urządzeń, można tutaj wybrać i modyfikować / konfigurować każde z nich.<br>
> **2. Panel konfiguracji.** Tutaj pokażą się opcje konfiguracji po dodaniu urządzenia.<br>
> **3. Panel dodawania urządzeń.** Tutaj można zdefiniować i stworzyć nowe urządzenia.<br>
>> _Kiedy przełącznik `Łączenie automatyczne` jest włączony, urządzenie będzie samodzielnie próbowało się połączyć z systemem_<br>

> **4. Przełącznik dostępu do sieci.** Wyłączając dostęp do sieci można zasymulować brak połączenia, np. kiedy użytkownik jest poza domem.<br><br>
> <img width="484" height="692" alt="Symulacja" src="https://github.com/user-attachments/assets/a9ff062c-1f79-4725-a64b-f2a9bae384dd" />

> ### Smart Home App
> Docelowy UI użytkownika, może być wykorzystany w prawdziwym środowisku.
> #### Elementy interfejsu
> **Panel urządzeń.** Urządzenia dostępne w systemie będą się tutaj wyświetlać jako bloki, które można przeciągać i układać w dowolny sposób.<br>

>> Po podwójnym kliknięciu pojawi się okno konfiguracji.<br>
>> Po przytrzymaniu klawisza Shift i przeciągnięciu od jednego urządzenia do drugiego, pokaże się panel tworzenia logiki (połączenia).<br>
> <img width="435" height="693" alt="image" src="https://github.com/user-attachments/assets/d5261007-ea4a-4181-8567-22de01f46570" />
