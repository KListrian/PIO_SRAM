# PIO_SRAM

Projektet använder en Raspberry Pi Pico som en snabb, PIO-baserad
SRAM/ROM-emulator för en extern 8-bitarsbuss, till exempel en 6502-baserad
dator. Pico:n läser adress, R/W och PHI2 med PIO och använder en 32 KiB-array
(`sram.bin`) som minne. Vid läsning driver Pico:n databussen; vid skrivning
läser den databussen och sparar byten i minnesarrayen.

## Pico-anslutningar

Numren `GPIO` nedan är Pico:s GPIO-nummer. `Fysiskt ben` är numret på det
40-poliga Pico-headerbenet.

| Pico GPIO | Fysiskt ben | Extern signal | Riktning | Funktion |
|---:|---:|---|---|---|
| GPIO 0 | 1 | D0 | In/ut | Databuss bit 0 |
| GPIO 1 | 2 | D1 | In/ut | Databuss bit 1 |
| GPIO 2 | 4 | D2 | In/ut | Databuss bit 2 |
| GPIO 3 | 5 | D3 | In/ut | Databuss bit 3 |
| GPIO 4 | 6 | D4 | In/ut | Databuss bit 4 |
| GPIO 5 | 7 | D5 | In/ut | Databuss bit 5 |
| GPIO 6 | 9 | D6 | In/ut | Databuss bit 6 |
| GPIO 7 | 10 | D7 | In/ut | Databuss bit 7 |
| GPIO 8 | 11 | A0 | In | Adressbit 0, minst signifikant |
| GPIO 9 | 12 | A1 | In | Adressbit 1 |
| GPIO 10 | 14 | A2 | In | Adressbit 2 |
| GPIO 11 | 15 | A3 | In | Adressbit 3 |
| GPIO 12 | 16 | A4 | In | Adressbit 4 |
| GPIO 13 | 17 | A5 | In | Adressbit 5 |
| GPIO 14 | 19 | A6 | In | Adressbit 6 |
| GPIO 15 | 20 | A7 | In | Adressbit 7 |
| GPIO 16 | 21 | A8 | In | Adressbit 8 |
| GPIO 17 | 22 | A9 | In | Adressbit 9 |
| GPIO 18 | 24 | A10 | In | Adressbit 10 |
| GPIO 19 | 25 | A11 | In | Adressbit 11 |
| GPIO 20 | 26 | A12 | In | Adressbit 12 |
| GPIO 21 | 27 | A13 | In | Adressbit 13 |
| GPIO 22 | 29 | A14 | In | Adressbit 14, mest signifikant |
| GPIO 27 | 32 | R/W | In | Läs/skriv-status; hög = läsning |
| GPIO 28 | 34 | PHI2 / CLK | In | Bussens klocksignal |
| GPIO 26 | 31 | SERIAL | In/ut | Halvduplex seriell terminal, 200 kbaud |

### Övriga Pico-signaler

- **GPIO 25** används av `PICO_DEFAULT_LED_PIN` för den inbyggda LED:en.
  Den är inte en del av SRAM-bussen och har normalt inget externt headerben.
- **GPIO 23–24** används inte som externa signaler.
- **GPIO 23–26** råkar ingå i PIO:ns första breda sampling av GPIO 0–27, men
  deras värden används inte för adress- eller databussdekodningen. GPIO 26 är
  därför samtidigt fri för den seriella terminalen.
- Anslut **GND gemensamt** mellan Pico:n och den externa processorn/bussen.

## Bussens funktion

```text
6502                            Raspberry Pi Pico                     Avr 32u4
-----------                     ------------------                    ----------------
D0..D7       <-------------->   GPIO 0..7
A0..A14      --------------->   GPIO 8..22
R/W          --------------->   GPIO 27
PHI2/CLK     <---------------   GPIO 28             <---------------  Clock genereator
SERIAL                          GPIO 26             <-------------->  Serial RX and TX
RESET        <------------------------------------------------------  Reset
IRQ          <------------------------------------------------------  IRQ
NMI          <------------------------------------------------------  NMI
GND          ----------------   GND                 ----------------  GND
```

Adressbussen ger 15 bitar och adresserar därför `0x0000–0x7FFF` (32 KiB).
PIO-programmet väntar på att PHI2 blir hög, samplar adress och R/W och läser
sedan databussen under den aktiva delen av cykeln.

Vid en **läsning** hämtar Pico:n byten ur minnesarrayen, driver GPIO 0–7 och
släpper databussen när PHI2 blir låg. Vid en **skrivning** hålls databussen som
ingång och den samplade byten skrivs till minnesarrayen.

## Seriell terminal från `core1.c`

`core1.c` körs på Pico:ns andra kärna och sköter en halvduplex seriell terminal
på GPIO 26. Signalen är UART-liknande med 8 databitar, en startbit och en
stoppbit, utan paritetsbit, vid **200 kbaud**. Anslut terminalens signal till
GPIO 26 och dela jord med Pico:n. Terminalprogrammet ska använda 200000 baud,
8 databitar, ingen paritet och en stoppbit (`8N1`).

Den externa 6502-processorn kommunicerar med `core1.c` genom tre reserverade
bytes i SRAM:

| Adress | Namn i 6502-koden | Funktion |
|---:|---|---|
| `$0280` | `byte_out` | Tecknet som ska skickas från 6502 till terminalen. |
| `$0281` | `status` | Sätt till `1` när `$0280` innehåller ett nytt tecken. `core1.c` nollställer byte efter sändning. |
| `$0282` | `byte_in` | Senaste tecknet som tagits emot från terminalen. Värdet `0` betyder att inget nytt tecken finns. |

Arbetsflödet för utskrift är därför:

1. 6502 skriver tecknet till `$0280`.
2. 6502 skriver `1` till `$0281`.
3. `core1.c` upptäcker statusbyten, växlar GPIO 26 till sändningsläge och
   skickar tecknet.
4. När hela tecknet har skickats skriver `core1.c` `0` till `$0281`, vilket
   signalerar att nästa tecken kan skickas.

När `$0281` inte är `1` lyssnar `core1.c` i stället efter indata från
terminalen. Ett mottaget tecken skrivs till `$0282` och kan därefter läsas av
6502-koden. Eftersom samma GPIO används i båda riktningarna stängs PIO:ns
mottagningsmaskin av under sändning och sändningsmaskinen av under mottagning.

Vid uppstart rensas terminalskärmen och markören placeras längst upp. Kommandot
`Ctrl-A` (teckenkod `1`) begär en Pico-reset; övriga mottagna tecken placeras i
`$0282`.

## Viktigt vid inkoppling

- RP2350:s GPIO är **5 V-toleranta**. Nivåomvandlare behövs därför inte när
  den externa CPU:n arbetar med 5 V.
- Databussen är dubbelriktad. Se till att den externa CPU:n inte driver D0–D7
  samtidigt som Pico:n driver dem under en läscykel.
- Adress, R/W och PHI2 är ingångar till Pico:n. Kontrollera signalernas
  jordreferens, nivåer och timing innan strömmen slås på.
- GPIO 26 är en alternativ seriell terminal och ska inte anslutas till någon
  adress- eller kontrollsignal.

## Filer och implementation

- `Address.pio` samplar adress-, R/W-, PHI2- och databussignaler.
- `PIO_SRAM.c` utför SRAM-emuleringen på Pico:s första kärna.
- `serial.pio` och `core1.c` implementerar terminalkommunikation på GPIO 26.
- `sram.bin` länkas in som 32 KiB minnesinnehåll och kan fungera som ROM-
  initialisering. Skrivningar under körning ändrar den RAM-array som finns i
  Pico:s minne.

## VS Code-taskar

Projektets VS Code-taskar finns i `.vscode/tasks.json` och körs via
**Terminal → Run Task**. Pico-tillägget för VS Code används för att välja
målchip och den `.uf2`-fil som ska laddas eller flashas.

| Task | Funktion |
|---|---|
| `Configure CMake` | Konfigurerar projektet i `build/` med CMake och Ninja i Release-läge. |
| `Compile Project` | Kompilerar projektet med Ninja från `build/`. |
| `Run Project` | Laddar och startar den valda `.uf2`-filen med `picotool`. |
| `Flash` | Flashar den valda `.uf2`-filen med OpenOCD, verifierar och återställer Pico:n. |
| `Clean Build` | Tar bort katalogen `build/`. |
| `Compile sram.asm` | Assemblerar `sram.asm` med 64tass till `sram.bin`. |
| `Compile wozmon.asm` | Assemblerar `wozmon.asm` med 64tass till `sram.bin` och skapar `c:/tmp/wozmon.lst`. |
| `Rescue Reset` | Stoppar RP2350 via OpenOCD med rescue-konfigurationen. |
| `RISC-V Reset (RP2350)` | Växlar till RP2350:s RISC-V-kärna, stoppar den och visar arkitekturstatus. |

### Förutsättningar för taskarna

- Pico SDK:s Ninja finns i `.pico-sdk/ninja/v1.12.1/`.
- Pico SDK:s `picotool` finns i `.pico-sdk/picotool/2.2.0-a4/`.
- Pico SDK:s OpenOCD finns i `.pico-sdk/openocd/0.12.0+dev/`.
- 64tass finns som `c:/tmp/64tass.exe`.
- cc65-verktygen finns som `c:/tmp/ca65.exe` och `c:/tmp/ld65.exe`.

En vanlig byggsekvens är `Configure CMake`, `Compile Project` och därefter
`Flash` eller `Run Project`. SRAM-innehållet kan byggas separat med någon av
assembler-taskarna innan Pico-projektet kompileras.

