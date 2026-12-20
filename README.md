# Win trick

# WinTrick 3.1

[English](#english) | [Srpski](#srpski)

---

<a id="english"></a>

## English

Ultra-fast, lightweight, and 100% transparent Windows optimizer written in pure C++ (Win32 API).

![WinTrick 3.1 main window showing the list of safe optimization tweaks and three rows of buttons with keyboard shortcuts](!Slike/WinTrick_GlavniProzor.png)

### 🎯 Key Features

- **Pure Win32 / C++:** Zero dependencies on .NET, Electron, Python, or heavy frameworks. The executable is only ~300 KB and launches instantaneously.
- **Full Accessibility:** Specially designed for complete keyboard control and screen readers (NVDA, JAWS, Narrator).
- **100% Safe Registry Cleaning:** Thoroughly scans and removes only verified obsolete entries (App Paths of uninstalled programs, orphaned Run/RunOnce startup entries, leftover MuiCache items, orphaned Windows Firewall rules, missing shared DLL references, leftover Uninstall keys, abandoned registered applications, and dead context menu entries / COM handlers).
- **Multilingual Dynamic Backup:**
  1. Factory tweaks backup (`WinTrick_FactoryBackup.reg` / `WinTrick_FactoryState.dat`) — created automatically on first apply.
  2. Current tweaks backup (`WinTrick_CurrentBackup.reg` / `WinTrick_CurrentState.dat`) — updated before every new apply.
  3. Registry safety backup (`WinTrick_RegistryBeforeClean.reg` / `WinTrick_RegistryBeforeClean.dat`) — automatically saves every entry before deletion.
  - All backup files are named according to the active language, with a smart fallback mechanism that automatically recognizes previous backups in any language.
- **One-Click Restore for Settings & Registry:**
  - `Restore Defaults` (`CTRL+SHIFT+Z`) — restores tweaks to the factory or previous state.
  - `Restore Registry` (`CTRL+SHIFT+V`) — restores the registry to the state before the last cleaning.
- **Detailed Reports & UTF-8 Saving:** Separate, detailed reports for applied tweaks and registry cleaning, with saving to clean UTF-8 `.txt` files with BOM (`CTRL+S`).

### ⌨️ Keyboard Navigation & Shortcuts

- **Default Focus:** As soon as the program opens, focus is placed **immediately on the tweaks list**.
- **Up / Down Arrows:** Navigate through the tweaks list.
- **Space:** Check / uncheck the selected tweak.
- **Tab / Shift+Tab:** Logical tab order across all controls:
  1. Tweaks list
  2. `Select All`
  3. `Clear Selection`
  4. `Apply Tweaks` (`CTRL+P`)
  5. `Clean Registry` (`CTRL+SHIFT+C`)
  6. `Restore Defaults` (`CTRL+SHIFT+Z`)
  7. `Restore Registry` (`CTRL+SHIFT+V`)
  8. `Action Report`
  9. `Save Report` (`CTRL+S`)
  10. `Language` (`CTRL+SHIFT+L`)
  11. `Help` (`F1`)
  12. `Exit` (`CTRL+SHIFT+X` or `Escape`)

#### 🌟 All Shortcuts:
- **`CTRL+P`** — Apply all selected tweaks.
- **`CTRL+SHIFT+C`** — Run safe registry cleaning for obsolete and orphaned keys.
- **`CTRL+SHIFT+Z`** — Restore tweaks to the factory or previous state.
- **`CTRL+SHIFT+V`** — Restore the registry to the state before the last cleaning.
- **`CTRL+S`** — Save the current report in clean UTF-8 `.txt` format with BOM.
- **`CTRL+SHIFT+L`** — Choose the interface language (Srpski latinica, Hrvatski, English, Deutsch, Polski).
- **`F1`** — Opens the Help window with a detailed explanation of every tweak and option in the selected language.
- **`Escape`** — Closes the Help, Report, or Language dialog and returns to the main window (in the main window, exits the program).
- **`CTRL+SHIFT+X`** — Completely exits the program.
- **`CTRL+A` / `CTRL+C`** — Enabled in the Help and Report windows for quick text selection and copying.

### 🌐 Multilingual Support (i18n)

The program automatically detects the Windows system language on startup:
- Polish system -> **Polski**
- Serbian system -> **Srpski (latinica)**
- Croatian system -> **Hrvatski**
- German system -> **Deutsch**
- English or any other language -> **English**

You can change the language at any time by pressing **`CTRL+SHIFT+L`** or clicking the `Language` button. The selection is automatically saved in `WinTrick.ini`.

### 🛡️ About Registry Defragmentation

Registry hive defragmentation / compaction is **intentionally not included** for the following technical and safety reasons:
1. On modern **SSDs**, file fragmentation has no impact on read speed because seek time on flash memory is virtually zero (~0.05 ms). Due to Wear Leveling, physical defragmentation is unnecessary and only causes extra write wear on SSD cells.
2. On **Windows 10 and Windows 11**, the Windows Kernel Configuration Manager dynamically manages memory-mapped registry hives. Attempting to lock or perform "offline defragmentation" during boot carries a real risk of corrupting registry hives (`BAD_SYSTEM_CONFIG_INFO` BSOD errors).
3. Instead of risking hive corruption, **WinTrick 3.1** performs **100% safe cleanup of dead references** with automatic backups and instant one-click rollback (`CTRL+SHIFT+V`).

---

<a id="srpski"></a>

## Srpski

Ultra-brz, lagan i 100% transparentan optimizator Windows operativnog sistema napisan u čistom C++ (Win32 API).

![Glavni prozor programa WinTrick 3.1 sa listom bezbednih trikova za optimizaciju i tri reda dugmadi sa prečicama na tastaturi](!Slike/WinTrick_GlavniProzor.png)

### 🎯 Glavne karakteristike

- **Čist Win32 / C++:** Nema zavisnosti od .NET-a, Electron-a, Python-a ili teških radnih okvira. Izvršni fajl zauzima svega ~300 KB i startuje se trenutno.
- **Potpuna pristupačnost (Accessibility):** Specijalno prilagođen za upravljanje preko tastature i čitače ekrana (NVDA, JAWS, Narrator).
- **100% bezbedno čišćenje registra:** Detaljno skenira i uklanja isključivo provereno zastarele unose (App Paths obrisanih programa, napuštene unose u Run/RunOnce, MuiCache zaostavštine, napuštena pravila Windows Firewall-a, nepostojeće deljene DLL biblioteke, zaostale Uninstall ključeve, napuštene registrovane aplikacije i mrtve stavke/COM rukovaoce kontekstnog menija).
- **Višejezični dinamički backup:**
  1. Fabrički backup trikova (`WinTrick_FabrickiBackup.reg` / `WinTrick_FabrickiStanje.dat`) — kreira se automatski pri prvoj primeni.
  2. Trenutni backup trikova (`WinTrick_TrenutniBackup.reg` / `WinTrick_TrenutniStanje.dat`) — ažurira se pre svake nove primene.
  3. Sigurnosni backup registra (`WinTrick_RegistarPreCiscenja.reg` / `WinTrick_RegistarPreCiscenja.dat`) — automatski snima svaku stavku pre brisanja.
  - Svi backup fajlovi nose nazive shodno aktivnom jeziku, uz pametni fallback mehanizam koji automatski prepoznaje ranije bekape na bilo kom jeziku!
- **Vraćanje podešavanja i registra u 1 klik:**
  - `Vrati na zadano` (`CTRL+SHIFT+Z`) — vraća trikove na fabričko ili trenutno stanje.
  - `Vrati registar` (`CTRL+SHIFT+V`) — vraća registri bazu na stanje pre poslednjeg čišćenja.
- **Detaljan izveštaj i UTF-8 čuvanje:** Zasebni, detaljni izveštaji za primenu trikova i za čišćenje registra, sa mogućnošću snimanja u čist UTF-8 `.txt` fajl sa BOM-om (`CTRL+S`).

### ⌨️ Upravljanje preko tastature i prečice

- **Podrazumevani fokus:** Čim se program otvori, fokus je **odmah na listi trikova**.
- **Strelice Gore / Dole:** Kretanje kroz listu trikova.
- **Razmak (Space):** Označavanje / odznačavanje selektovanog trika.
- **Tab / Shift+Tab:** Logičan redosled kretanja po kontrolama:
  1. Lista trikova
  2. `Označi sve`
  3. `Poništi odabir`
  4. `Primeni trikove` (`CTRL+P`)
  5. `Očisti registar` (`CTRL+SHIFT+C`)
  6. `Vrati na zadano` (`CTRL+SHIFT+Z`)
  7. `Vrati registar` (`CTRL+SHIFT+V`)
  8. `Izveštaj o radnjama`
  9. `Sačuvaj izveštaj` (`CTRL+S`)
  10. `Jezik` (`CTRL+SHIFT+L`)
  11. `Pomoć` (`F1`)
  12. `Izlaz` (`CTRL+SHIFT+X` ili `Escape`)

#### 🌟 Sve prečice:
- **`CTRL+P`** — Primeni sve označene trikove.
- **`CTRL+SHIFT+C`** — Pokreni bezbedno čišćenje registra od zastarelih i napuštenih ključeva.
- **`CTRL+SHIFT+Z`** — Vrati trikove na fabričko ili prethodno stanje.
- **`CTRL+SHIFT+V`** — Vrati registar na stanje pre poslednjeg čišćenja.
- **`CTRL+S`** — Sačuvaj trenutni izveštaj u čistom UTF-8 `.txt` formatu sa BOM-om.
- **`CTRL+SHIFT+L`** — Izbor jezika programa (Srpski latinica, Hrvatski, English, Deutsch, Polski).
- **`F1`** — Otvara prozor Pomoći sa detaljnim objašnjenjem svakog trika i svake opcije na izabranom jeziku.
- **`Escape`** — Zatvara prozor Pomoći, Izveštaja ili Izbora jezika i vraća u glavni prozor (u glavnom prozoru zatvara program).
- **`CTRL+SHIFT+X`** — Potpuno zatvara program.
- **`CTRL+A` / `CTRL+C`** — Omogućeno u prozorima Pomoći i Izveštaja za brzo selektovanje i kopiranje teksta.

### 🌐 Višejezična podrška (i18n)

Program automatski detektuje jezik Windows sistema pri pokretanju:
- Ako je sistem na poljskom jeziku -> **Polski**
- Ako je sistem na srpskom jeziku -> **Srpski (latinica)**
- Ako je sistem na hrvatskom jeziku -> **Hrvatski**
- Ako je sistem na nemačkom jeziku -> **Deutsch**
- Ako je sistem na engleskom ili bilo kom drugom jeziku -> **English**

Korisnik u svakom trenutku može promeniti jezik pritiskom na **`CTRL+SHIFT+L`** ili klikom na dugme `Jezik`. Izbor se automatski pamti u `WinTrick.ini` fajlu.

### 🛡️ O defragmentaciji registra

Defragmentacija / sažimanje košnica registra (hive compaction) **nije uključena** iz sledećih tehničkih i bezbednosnih razloga:
1. Na savremenim **SSD diskovima**, fragmentacija fajlova ne utiče na brzinu pristupa podacima jer je vreme pretrage na fleš memoriji praktično nula (~0.05 ms). Zbog mehanizma raspodele habanja (Wear Leveling), fizička defragmentacija je nepotrebna i samo troši resurse SSD ćelija.
2. Na operativnim sistemima **Windows 10 i Windows 11**, Windows Kernel Configuration Manager dinamički upravlja memorijski mapiranim košnicama. Pokušaji zaključavanja ili "offline defragmentacije" košnica tokom butovanja nose realan rizik od oštećenja košnica registra (`BAD_SYSTEM_CONFIG_INFO` BSOD greške).
3. **WinTrick 3.1** umesto rizičnog diranja strukture fajla primenjuje **100% bezbedno čišćenje nepostojećih referenci** uz automatsko kreiranje sigurnosnih kopija i mogućnost trenutnog vraćanja (`CTRL+SHIFT+V`).


**Verzija:** 3.1

## Šta je novo


What's new in WinTrick 3.1:
1. Fixed disabling SmartScreen in Windows 11.
2. Disable automatic folder type discovery in Windows Explorer.
3. Disable automatic scanning of network shares and printers.
4. Disable taskbar and File Explorer selection animations.
5. Disable suggestions and promotional content in Windows Settings.
6. Fixed several additional bugs.

Šta je novo u WinTrick 3.1:
1. Popravljeno isključivanje opcije SmartScreen u Windowsu 11.
2. Isključi automatsko pogađanje tipa foldera u Windows Exploreru.
3. Isključi automatsko skeniranje mrežnih deljenja i štampača.
4. Isključi animacije taskbara i selekcije u Exploreru.
5. Isključi predloge i promotivni sadržaj u Windows Podešavanjima.
6. Ispravljeno nekoliko dodatnih bagova.


## Preuzimanje

- [Preuzmi WinTrick.exe](https://github.com/kuranovicka/Win-trick/releases/download/v3.1/WinTrick.exe)
- [Stranica izdanja (Release)](https://github.com/kuranovicka/Win-trick/releases/tag/v3.1)

**Veb stranica aplikacije:** https://kuranovicka.github.io/

## Slike aplikacije

![Slika aplikacije 1](screenshots/WinTrick_GlavniProzor.png)

---
*Objavljeno pomoću programa GH Programs.*
