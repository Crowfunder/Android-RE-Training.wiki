## Odblokowanie bootloadera

Pierwszą rzeczą, którą musimy zrobić, aby wgrać nowe oprogramowanie lub zrootować fizyczne urządzenie, jest odblokowanie bootloadera urządzenia. W przypadku rootowania maszyny wirtualnej nie ma jednak takiej potrzeby.

> **Odblokowanie bootloadera** – Wyłączenie procedury secure boot, co w praktyce umożliwia uruchamianie niepodpisanego (niezaufanego) kodu podczas startu systemu. Otwiera to drogę do uruchamiania niestandardowego oprogramowania.

### Pobranie najnowszego pliku apk Magisk na komputer hosta

[Instrukcja instalacji Magisk.](https://topjohnwu.github.io/Magisk/install.html)
Poniższa instrukcja prowadzi przez instalację Magisk na różnych urządzeniach. Pobierz plik apk w wersji "stable" z ["Releases" na GitHub](https://github.com/topjohnwu/magisk/releases) i umieść go w katalogu Downloads.

> **Magisk** – Narzędzie ułatwiające rootowanie urządzeń z Androidem. Obsługuje niestandardowe wtyczki modyfikujące zachowanie systemu, a także zarządzanie wersją roota.

Po pełnym uruchomieniu emulatora wywołaj `adb devices` w wierszu poleceń, aby uruchomić demona adb i sprawdzić, czy poprawnie wykrywa on urządzenie wirtualne.

> **adb** – Android Debug Bridge. Narzędzie wiersza poleceń do debugowania i sterowania urządzeniami z Androidem. (https://developer.android.com/tools/adb)

Przejdź do katalogu z pobranym plikiem apk Magisk i zainstaluj go na urządzeniu wirtualnym.

```
$ adb install ~/Download/Magisk-vXX.X.apk
```

Gdzie „Magisk-vXX.X.apk” to nazwa pliku apk.

W oknie urządzenia wirtualnego otwórz Magisk. Jak widać, aplikacja działa, ale patch Magisk nie jest zainstalowany. Widzimy również że nasze urządzenie posiada ramdisk.

> **ramdisk** – mały obraz partycji montowany tylko do odczytu przez jądro podczas uruchamiania systemu. Zawiera /init oraz kilka plików konfiguracyjnych. Jest używany do uruchomienia procesu init, który następnie montuje pozostałe komponenty systemu i wykonuje procedurę inicjalizacji. Ramdisk jest standardowym elementem Linux'a, jednak nie występuje na wszystkich urządzeniach z Androidem. W zależności od tego, czy ramdisk jest obecny, metody rootowania urządzeń różnią się.

### Patchowanie i flashowanie boot.img

Standardowa procedura rootowania w przypadku obecności ramdisku rozpoczyna się od wyodrębnienia pliku `boot.img`.
W większości przypadków możemy po prostu uzyskać obraz `boot` znając wersję naszego systemu i pobierając jego pakiet OTA (over-the-air system update) lub obraz całego systemu, w którym boot.img będzie po prostu obecny jako plik. Alternatywnie możemy wyodrębnić boot.img za pomocą trybu recovery, jednak w naszym przypadku używamy emulatora, więc proces wygląda inaczej.

> **boot.img (Boot Image)** – Obraz zawierający partycję rozruchową Androida. Zawiera jądro systemu oraz ramdisk (jeśli jest obsługiwany) (https://docs.u-boot.org/en/stable/android/boot-image.html)

Android AVD nie udostępnia bezpośredniego sposobu wyodrębnienia boot.img, który Magisk mógłby spatchować. Możemy za to utworzyć sztuczny boot.img z ramdisk.img, aby jak najlepiej zasymulować rootowanie prawdziwego urządzenia.
Użyjemy projektu rootAVD do utworzenia i wgrania boot.img możliwego do spatchowania. Proces ten nie jest potrzebny na prawdziwych urządzeniach, ponieważ wystarczy uzyskać boot.img urządzenia, spatchować go Magiskiem, a następnie zflashować. rootAVD wykona te zadania za nas. Repozytorium powinno zostać sklonowane do katalogu domowego (~); jeśli nie jest, sklonuj je w następujący sposób.

```
$ git clone https://gitlab.com/newbit/rootAVD
```

Wejdź do katalogu projektu.

```
$ cd rootAVD
```

Uruchom skrypt patchujący w trybie „FAKEBOOTIMG”. Utworzy on "fałszywy" boot.img na naszym urządzeniu wirtualnym, który będziemy mogli spatchować za pomocą Magiska.

```
$ ./rootAVD.sh system-images/android-36.1/google_apis_playstore/x86_64/ramdisk.img FAKEBOOTIMG
```

Obserwuj komunikaty w terminalu – może zostać wyświetlona prośba o wybór wersji Magisk. Wybierz "stable".
Następnie powinieneś zobaczyć otwartą aplikację Magisk. Postępuj zgodnie z instrukcjami, klikając "Install", a następnie "Select and Patch File". Wybierz 
"fakeboot.img" z katalogu `Downloads`.
Po zakończeniu patchowania wróć do okna terminala i naciśnij Enter, aby potwierdzić zakończenie procesu.

Normalnie w tym momencie uzyskalibyśmy spatchowany plik "boot.img", który następnie zflashowalibyśmy w trybie "fastboot", jednak skrypt wykonał to za nas w inny sposób, ponieważ emulator nie obsługuje trybu fastboot.

> **fastboot** – Narzędzie umożliwiające dostęp do trybu bootloadera Androida. Tryb bootloadera jest jednym z trzech podstawowych trybów uruchamiania Androida: System, Recovery oraz Bootloader. Tryb Fastboot/Bootloader jest używany do wgrywania obrazów systemu operacyjnego i recovery, a także do innych niskopoziomowych zadań.

Uruchom emulator w trybie "cold boot" (-no-snapshot-mode). Jeśli poprawnie skonfigurowałeś urządzenie wcześniej, powinno to być ustawienie domyślne. Otwórz Magisk – powinieneś zobaczyć, że został poprawnie zainstalowany, wyświetlając swoją wersję oraz „Zygisk: yes”.

Aby upewnić się, że narzędzie działa poprawnie, wykonaj następujące polecenia:

```
$ adb shell
$ su
```

Powinieneś zobaczyć alert w oknie urządzenia wirtualnego, w którym możesz wybrać, na jak długo aplikacja ma otrzymać uprawnienia roota, a także zdecydować, czy je przyznać. Zgódź się i wróć do okna terminala.
Powłoka adb powinna teraz wyświetlać `#` zamiast `$`.
Urządzenie jest teraz zrootowane.

### Moduły Magisk

Po zrootowaniu możesz napotkać pewne problemy lub chcieć dodatkowo zpersonalizować swoje urządzenie. Przykładowo, jednym z większych problemów są aplikacje bankowe, które odmawiają działania na zrootowanych urządzeniach. Jednym ze sposobów rozwiązania tego problemu jest użycie ustawień Magiska "Hide Magisk App" oraz "Configure DenyList" dla konkretnych aplikacji, jednak czasami nie jest to wystarczające.

Zainstalujemy teraz moduł Play Integrity Fix, który pomaga ominąć większość mechanizmów sprawdzania roota przez aplikacje.

Pobierz plik "PlayIntegrityFix_vX.X.zip" z poniższych wydań: [https://github.com/KOWX712/PlayIntegrityFix/releases/](https://github.com/KOWX712/PlayIntegrityFix/releases/) i zapisz go w katalogu Downloads na swoim komputerze.
Prześlij go do urządzenia wirtualnego za pomocą polecenia:

```
$ adb push PlayIntegrityFix_vX.X.zip /sdcard/Download
```

Następnie w oknie urządzenia wirtualnego otwórz kartę "Modules" w Magisk, po czym wybierz "Install from Storage". Wskaż archiwum Play Integrity Fix i potwierdź instalację. Następnie, normalnie należałoby ponownie uruchomić urządzenie, jednak w tym przypadku nie jest to konieczne.

Istnieje wiele sposobów wykorzystania roota – zachęcamy do zapoznania się z projektami takimi jak LSPosed Framework czy Riru. W ramach tego laboratorium umożliwia nam to korzystanie z narzędzia Frida.
