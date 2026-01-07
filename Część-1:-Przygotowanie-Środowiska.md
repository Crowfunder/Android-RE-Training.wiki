### Przygotowanie laboratorium

Pobierz obraz maszyny wirtualnej z poniższego linku.
[Remdroid](https://aghedupl-my.sharepoint.com/:u:/g/personal/pawelbarnas_student_agh_edu_pl/IQBUN6lvG5cCRovq-FWBazS-ASMio2kJJtc5XWv2FdVHtXY?e=tDaQ2k)

Otwórz VirtualBox, wybierz File > Import Virtual Device.
Wybierz pobrany plik .ova. Poczekaj, aż importowanie się skończy, a następnie uruchom maszynę wirtualną po jego zakończeniu.

**Uwaga:** Aby maszyna działała poprawnie na systemach Windows, konieczne jest wykonanie dodatkowych kroków.
1. W wierszu poleceń Administratora, uruchomić komendę `bcdedit /set hypervisorlaunchtype off`
2. Pobrać [skrypt DG_Readiness_tool](https://www.microsoft.com/en-us/download/details.aspx?id=53337)
3. Uruchomić pobrany skrypt .ps1 w powershellu Administratora używając: `.\DG_Readiness.ps1 -Disable`
4. Zrestartować komputer, potwierdzić wyłączenie składników bezpieczeństwa.

### Zarządzanie AVD

Po uruchomieniu systemu możesz uruchomić Android Studio, wywołując `android-studio` w terminalu. Android Studio zawiera AVD – Android Virtual Device Manager, który ułatwia tworzenie maszyn wirtualnych z systemem Android. Będziemy z nich korzystać w trakcie tego laboratorium.

> **Android Studio** – Dedykowane środowisko IDE do tworzenia aplikacji na Androida, wydane przez Google, oparte na produktach IntelliJ. Dostarczane w pakiecie z wieloma przydatnymi narzędziami.

Po otwarciu ekranu startowego Android Studio wybierz „More Actions”, a następnie „Virtual Device Manager”. W tym miejscu jedno urządzenie powinno być już utworzone.

Otwórz menu z trzema kropkami, wybierz „Edit”, następnie „Additional Settings”, zmień „Default Boot” z „Quick” na „Cold”. Naciśnij „Finish”. Uruchom urządzenie.

Istnieje możliwość sterowania AVD z poziomu wiersza poleceń, jednak wykracza to poza zakres tego laboratorium.
