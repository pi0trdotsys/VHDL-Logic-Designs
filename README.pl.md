<div align="center">

# VHDL Logic Designs

**Układy cyfrowe w VHDL, od jednobitowego sumatora do prostego 8-bitowego procesora, dla osób, które uczą się opisu sprzętu.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/VHDL-Logic-Designs/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/VHDL-Logic-Designs/actions/workflows/ci.yml)
![VHDL-93](https://img.shields.io/badge/VHDL-93-543978)
[![Licencja](https://img.shields.io/github/license/pi0trdotsys/VHDL-Logic-Designs)](LICENSE)

[Zgłoś problem](https://github.com/pi0trdotsys/VHDL-Logic-Designs/issues)

</div>

Zestaw ćwiczeń w VHDL (języku opisu sprzętu), który pokazuje podstawowe elementy używane w projektach FPGA i ASIC. Każdy folder to jedno ćwiczenie, nazwane od daty, a ćwiczenia są coraz trudniejsze: sumatory i układ mnożący, licznik, automaty szukające wzorca bitów, a na końcu mały procesor z własnymi rozkazami. Prawie każdy układ ma testbench, więc uruchomisz go w symulatorze bez żadnego sprzętu.

## Funkcje

- **Arytmetyka:** jednobitowy pełny sumator i dwa układy z niego zbudowane, czyli sumator o dowolnej szerokości i układ mnożący 4x4 bity.
- **Licznik:** 8 bitów z asynchronicznym resetem.
- **Detektory sekwencji:** automaty stanów, które rozpoznają wzorzec bitów w sygnale wejściowym.
- **8-bitowy procesor:** osiem rejestrów, pamięć RAM, pamięć programu, a w nowszej wersji także jednostka arytmetyczno-logiczna (ALU) z rejestrem statusu.
- **Testbenche:** gotowe sygnały wejściowe dla symulatora, więc wystarczy obejrzeć przebiegi.
- **Zwykły VHDL-93:** tylko standardowe biblioteki `STD_LOGIC_1164` i `NUMERIC_STD`, więc wystarczy sam symulator.

## Jak zacząć

Potrzebujesz symulatora VHDL, na przykład [GHDL](https://ghdl.github.io/ghdl/), ModelSim albo Xilinx Vivado. W ModelSim i Vivado dodaj do projektu plik układu oraz jego testbench i uruchom symulację testbencha.

### Instalacja

W Ubuntu i Debianie GHDL i przeglądarka przebiegów GTKWave są w standardowych pakietach:

```bash
sudo apt-get install ghdl gtkwave
git clone https://github.com/pi0trdotsys/VHDL-Logic-Designs.git
cd VHDL-Logic-Designs
```

### Symulacja układu

Przykład dla 8-bitowego sumatora:

```bash
cd oct28
ghdl -a --std=93c SUM1B.vhd SUMNB.vhd testSUMNB.vhd
ghdl -e --std=93c testSUMNB
ghdl -r --std=93c testSUMNB --stop-time=1us --wave=testSUMNB.ghw
gtkwave testSUMNB.ghw
```

Dla pozostałych układów zmień folder, listę plików i nazwę testbencha. Opcja `--stop-time` jest potrzebna, bo w większości testbenchy zegar nigdy się nie zatrzymuje.

| Folder | Pliki, w tej kolejności | Testbench |
|---|---|---|
| `oct28` | `SUM1B.vhd SUMNB.vhd testSUMNB.vhd` | `testSUMNB` |
| `oct28` | `SUM1B.vhd MUL4x4.vhd testMUL4x4.vhd` | `testMUL4x4` |
| `nov04` | `CNT.vhd testCNT.vhd` | `testCNT` |
| `nov04` | `DET.vhd testDET.vhd` | `testDET` |
| `nov18` | `seq_det.vhd seqTEST.vhd` | `seqTEST` |
| `nov25` | `ex.vhd exTEST.vhd` | `exTEST` |
| `dec09` | `exALU.vhd exALUTEST.vhd` | `exTEST` |

Każdy folder kompiluj osobno, bo procesor w każdej wersji nazywa się `ex`.

## Układy

| Plik | Co to jest |
|---|---|
| `oct28/SUM1B.vhd` | jednobitowy pełny sumator |
| `oct28/SUMNB.vhd` | sumator o dowolnej szerokości (domyślnie 8 bitów), łańcuch `SUM1B` |
| `oct28/MUL4x4.vhd` | układ mnożący dwie liczby 4-bitowe, złożony z dwunastu `SUM1B` |
| `nov04/CNT.vhd` | licznik 8-bitowy z resetem |
| `nov04/DET.vhd` | detektor sekwencji 0110 |
| `nov04/DET2.vhd` | ten sam detektor podzielony na dwa procesy, niedokończony |
| `nov18/seq_det.vhd` | detektor sekwencji 1010, z nazwanymi stanami |
| `nov25/ex.vhd` | procesor: 7 rozkazów, 8 rejestrów, 32 bajty RAM, 32 słowa pamięci programu |
| `dec09/exALU.vhd` | ten sam procesor z ALU i rejestrem statusu, 21 rozkazów |
| `dec09/exALUold.vhd` | wcześniejsza wersja ALU, z kodami rozkazów, ale bez obliczeń |
| `dec16/exBRB.vhd` | kolejna wersja procesora, niedokończona |

Procesor potrzebuje dwóch taktów zegara na rozkaz: w pierwszym go pobiera, a w drugim wykonuje. Program jest zapisany wprost w stałej `ROM`. W `dec09/exALU.vhd` komentarze po polsku wyjaśniają, co robi każdy rozkaz.

## Technologie

- VHDL-93 z bibliotekami IEEE `STD_LOGIC_1164` i `NUMERIC_STD`
- GHDL do sprawdzania składni w GitHub Actions

## Dla deweloperów

Chętnie przyjmę zmiany: wyślij pull request z opisem tego, co zmieniasz lub dodajesz. GitHub Actions sprawdza składnię układów poleceniem `ghdl -s --std=93c`. Symulacji nie uruchamia.

## Status projektu

Ukończony zestaw ćwiczeń, zmienia się rzadko. Znane ograniczenia: `nov04/DET2.vhd` i `dec16/exBRB.vhd` są niedokończone i się nie kompilują, a rozkaz skoku `B` w żadnej wersji procesora jeszcze nie wykonuje skoku.

## Licencja

MIT, zobacz [LICENSE](LICENSE).
