# Integracja lrpm w lpm i lepm

Źródła `lpm` i `lepm` nie były częścią dostarczonych repozytoriów, więc ten dokument opisuje kontrakt, który muszą spełnić.
Cała logika (solver, installed.xml, blokady) jest w lrpm; po stronie narzędzia zostaje rozpakowanie plików i UI.

## Przepływ (lpm: install / upgrade / remove)

```h#
use "bit -> lrpm" from "rp"

let rows: [string] = rp::txn::flat_solve(cache, repos_hk, compat_hk, releasever, arch,
                                         installed_xml, want, erase, update, mode, opts, true)
;; 1) wiersz E (lub P) → pokaż błąd i przerwij; baza się NIE zmienia
;; 2) wiersze S → pliki RPM (kolumna 4) pobrane i zweryfikowane (sha256 + opcjonalnie gpgcheck)
;; 3) zastosuj transakcję: rozpakuj S do warstwy/roota, usuń pakiety z wierszy R
;; 4) DOPIERO PO UDANYM kroku 3:
let err: string = rp::txn::flat_commit_rows(installed_xml, rows, opts)
```

`flat_commit_rows` sam wybiera wiersze `B` (nowe bloki), `R` (usunięte) i `X` (zainstalowane pakiety zastępowane przez
upgrade/obsoleted) i atomowo aktualizuje `installed.xml`: nowy blok o tej samej parze name+arch zastępuje stary,
pakiety `multiversion=NAZWA` (np. kernel) zachowują starsze wersje. Wiersz `X` jest wymagany — bez niego stary NEVRA po
upgrade zostałby w bazie i solver widziałby dwie zainstalowane wersje.

Dla własnych struktur: `rp::txn::prepare` + `rp::txn::commit_db(installed_xml, prepared, opts)`.

## Wiersze flat_solve (TSV)

| Wiersz | Znaczenie |
|---|---|
| `E⇥błąd` | niepowodzenie (pierwszy wiersz) |
| `P⇥opis` | problem solvera |
| `W⇥tekst` | ostrzeżenie |
| `A⇥rodzaj⇥nevra` | akcja: install/upgrade/downgrade/reinstall/obsoletes/erase |
| `R⇥nevra` | pakiet do usunięcia |
| `X⇥nevra` | zainstalowany pakiet zastępowany (do wykreślenia z bazy) |
| `S⇥nazwa⇥nevra⇥plik⇥repo⇥ver-rel⇥arch⇥sha256⇥rozmiar` | pakiet do instalacji |
| `B⇥ścieżka` | bloki `<package>` nowych pakietów |

## repos.hk

`baseurl` / `mirrorlist` / `metalink`, `priority`, `filelists`, `gpgcheck` (podpisy RPM), `repo_gpgcheck` (podpis `repomd.xml`),
`gpgkey` — patrz `docs/POLICY.md`. Synchronizację (`meta::sync_all`) i pobieranie (`fetch::fetch_all`) chroni blokada cache,
więc kilka równoległych wywołań lpm/lepm jest bezpiecznych.
