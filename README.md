# ClaudeDeck

**Jedno okno na wszystkie sesje Claude Code.** Zamiast dziesięciu terminali — kafelki z sesjami, statusy (kto pracuje, kto na Ciebie czeka, co gotowe), powiadomienia i automatyzacja. Każda zakładka to **prawdziwy `claude`** w terminalu (pełne 1:1: tryb auto, `Shift+Tab`, slash-komendy, Twoja subskrypcja) — a dookoła spokojny kokpit.

> 🧪 **Wersja beta** (`v1.6.0-beta.1`) — do testów zespołowych. Buildy są **niepodpisane**, więc system przy pierwszym uruchomieniu ostrzega — to normalne (patrz *Pierwsze uruchomienie*). Uwagi i pomysły mile widziane.

---

## Pobierz

Weź plik dla swojego systemu z najnowszego wydania **beta** (obecnie `v1.6.0-beta.1`):

| System | Plik |
|---|---|
| 🪟 **Windows** 10/11 | [ClaudeDeck.exe](https://github.com/kamilszalkucki/claudedeck-releases/releases/download/v1.6.0-beta.1/ClaudeDeck.exe) |
| 🍎 **macOS** (Apple Silicon / M1+) | [ClaudeDeck.dmg](https://github.com/kamilszalkucki/claudedeck-releases/releases/download/v1.6.0-beta.1/ClaudeDeck.dmg) |
| 🐧 **Linux** | [ClaudeDeck.AppImage](https://github.com/kamilszalkucki/claudedeck-releases/releases/download/v1.6.0-beta.1/ClaudeDeck.AppImage) · [ClaudeDeck.deb](https://github.com/kamilszalkucki/claudedeck-releases/releases/download/v1.6.0-beta.1/ClaudeDeck.deb) |

Nowsze wersje: zakładka **[Releases](https://github.com/kamilszalkucki/claudedeck-releases/releases)** → bierz najnowszą pozycję oznaczoną *Pre-release*.

### Pierwsze uruchomienie (build niepodpisany — system marudzi)

- **Windows** — SmartScreen: „Windows protected your PC" → **Więcej informacji → Uruchom mimo to**.
- **macOS** — „nie można otworzyć / nieznany deweloper" → **prawy klik na apkę → Otwórz → Otwórz**. Gdyby dalej blokował: Terminal → `xattr -cr /Applications/ClaudeDeck.app`.
- **Linux** — `chmod +x ClaudeDeck.AppImage && ./ClaudeDeck.AppImage`, albo `.deb`: `sudo dpkg -i ClaudeDeck.deb`.

---

## Czego potrzebujesz

Apka steruje Twoim **lokalnym Claude Code**, więc kilka rzeczy musi być na maszynie. Nie musisz tego sprawdzać ręcznie — przy pierwszym starcie odpala się **health-check**, który pokaże, co jest, a czego brakuje, z przyciskiem **„Napraw"**.

- ✅ **Claude Code** w `PATH` i zalogowany (`claude --version`, potem raz `claude`, by się zalogować).
- ✅ **git** — na nim opierają się izolowane gałęzie zadań (worktree) i podgląd zmian.
- ➕ **GitHub CLI (`gh`)** zalogowany (`gh auth login`) — pobieranie repo/issues i **„Utwórz PR"** jednym klikiem.
- ➕ **Linux**: `curl` + `notify-send` na powiadomienia (`sudo apt install libnotify-bin curl`).
- ➕ **Jira** (opcjonalnie): `uv` + skill Jira + `~/.env.jira` — import ticketów jako zadań.

Wszystko działa **lokalnie**; jedyny ruch na zewnątrz to auto-update i to, co sam wywołasz (Claude, `gh`, Jira). Każdy w zespole potrzebuje **własnej subskrypcji Claude** — limity są per konto, apka nie współdzieli planu.

---

## Co możesz robić

**Codzienne żonglowanie sesjami**
- **Kafelki + statusy** — 🔵 pracuje · 🟡 czeka na Ciebie · 🟢 gotowe. Koniec zgadywania, co się dzieje w którym oknie.
- **Powiadomienia + tacka** — sesja w tle skończy albo o coś zapyta → powiadomienie systemowe (klik = skok do niej); ikona w tacce pokazuje, ile sesji czeka. `Ctrl+Alt+C` przywołuje okno z dowolnego miejsca.
- **Historia rozmów** — wznów dawną sesję w nowej zakładce (tytuł generuje Claude).
- **Podział ekranu** (2–3 sesje obok siebie) i **broadcast** — to samo polecenie do wielu sesji naraz.
- **Pamięć projektów** — otwarte zakładki wracają po restarcie i wznawiają rozmowę.

**Automatyzacja — Claude odwala robotę**
- **Skan projektu** → lista zadań: 🔧 **naprawy** (błędy, TODO/FIXME, dług, brak testów) albo 💡 **pomysły**. Tryb tylko-odczyt: apka proponuje, Ty zaznaczasz.
- **Wykonanie w izolowanej gałęzi** — klik **▶** przy zadaniu: Claude pisze **spec** (akceptujesz), a potem realizuje w osobnym worktree w tle. `master` zostaje nietknięty („zleć i zapomnij").
- **Podgląd zmian (diff)** i **auto-testy 🟢/🔴** przed scaleniem; **„Utwórz PR"** jednym klikiem (`gh`). Bezpiecznik: PR-a nie zapisze prosto na gałąź główną.
- **Workflow presety** (🐛 Bugfix / ✨ Feature / ♻️ Refactor / 👁 Review-only) + **kolejka wsadowa** — „wykonaj zaznaczone", limit równoległości, pauza/wznów, auto-pauza przy wysokim zużyciu limitu.

**Ogląd i współpraca**
- **Mission Control** — tablica **Backlog → W toku → Weryfikacja → Gotowe**; przeciągnięcie karty = uruchomienie zadania.
- **Zadania zespołowe** — wspólny backlog przez prywatne repo git (pliki `tasks/*.md`, sync w tle, **bez serwera i bazy**). Przypisania, priorytety, komentarze, powiadomienia; konflikty scalane bezstratnie.
- **Jira** — panel ticketów oraz **import do backlogu** (klucz projektu albo JQL; ponawialny, bez duplikatów).
- **Biblioteka komend** — Twoje `.claude/commands/*.md` w GUI (globalne i projektowe); z palety wpisz `/` i wyślij komendę do sesji.
- **Panel Zdrowie** — health-check środowiska z akcjami „Napraw" i sprzątaniem gałęzi worktree.
- **Motywy** — Grafit / Indygo / Bursztyn / Mr Robot (paleta → „Motyw").

---

## Przydatne skróty

| Skrót | Akcja |
|---|---|
| `Ctrl+Shift+P` | paleta poleceń — wszystko z jednego miejsca |
| `Ctrl+Shift+T` / `Ctrl+Shift+W` | nowa / zamknij sesję |
| `Ctrl+Tab` · `Ctrl+1..9` | skok do czekającej sesji · wybór sesji |
| `Ctrl+Shift+S` | podział ekranu (1 / 2 / 3) |
| `Ctrl+Shift+H` | historia rozmów |
| `Ctrl+Shift+B` | broadcast do wielu sesji |
| `Ctrl+Shift+K` | skan projektu → zadania |
| `Ctrl+Shift+M` | Mission Control (tablica) |
| `Ctrl+Shift+U` | zadania zespołowe |
| `Ctrl+Shift+J` | panel Jira |
| `Ctrl+Shift+D` | podgląd zmian (diff) |
| `Ctrl+Shift+L` | biblioteka komend |
| `Ctrl+Alt+C` | przywołaj/ukryj okno (globalny) |
| `F1` | ściąga skrótów |

`Shift+Tab` / `Tab` idą prosto do Claude (tryby, autouzupełnianie).

---

## Uwagi i zgłoszenia

To wczesna beta — jak coś nie działa albo masz pomysł, załóż **[issue](https://github.com/kamilszalkucki/claudedeck-releases/issues)** w tym repo albo napisz wprost. Numer wersji widać w oknie **„About"**.
