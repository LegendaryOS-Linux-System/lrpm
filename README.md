# lrpm — silnik RPM dla LegendaryOS (bez dnf)

Wspólna biblioteka bit (H#) dla **lpm** (na urządzeniu) i **lepm** (przy budowie obrazów):

```
repos.hk ─▶ meta (repomd → primary.xml → index.tsv) ─┐
installed.xml ───────────────────────────────────────┼─▶ solve (satsolv/libsolv) ─▶ fetch (curl + sha256 + GPG)
compat.hk (atrapy, wykluczenia, hooki) ──────────────┘                                  │
                                                       extract (bsdtar) ◀───────────────┘ ─▶ sysusers ─▶ hooks ─▶ installed.xml
```

* **Zero dnf.** Wymagane narzędzia: `curl`, `gawk`, `bsdtar`, `zstd`/`gzip`/`xz`, `sha256sum`, `rpmkeys` (pakiet `rpm`; tylko gdy `gpgcheck => true`).
* **Biblioteki wyłącznie przez bit:** `use "bit -> libfasttree" from "ft"` i `use "bit -> satsolv" from "sv"` w `src/lib.h#`. Brak kopii cudzego kodu.
* **Problem „pakiety wymagają systemd”** rozwiązuje polityka `compat.hk` — zob. [docs/POLICY.md](docs/POLICY.md).
* Architektura i ograniczenia: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

API wysokiego poziomu: `txn::prepare(Request, download)`, `txn::install_into(root, Prepared, Request)`, `txn::sync`, `txn::search`.

**Status (0.3.0):**
* Solver (`solve.h#` → satsolv → libsolv) ma zweryfikowane kodowanie żądań na prawdziwym libsolv: `bash tests/oracle/run.sh`
  (nie wymaga kompilatora H#; wymaga `gcc libsolv-dev libsolvext-dev python3 gawk`). Testuje też programy gawk wyciągnięte z `.h#`.
* Nowe w 0.3.0: `nazwa=1.5` bez release (libsolv sam tego nie dopasowuje), priorytety repo (`priority`), spójny `installed.xml`
  po upgrade/usunięciu (`txn::commit_db`, `txn::flat_commit_db`, wiersz `X` w `flat_solve`), timeouty curl, `xml:base` w `location`.
* Kod H# jest skompilowany i przetestowany (`bit test`: 29 testów, w tym `src/tests/e2e_test.h#` — prawdziwe `prepare` na repo `file://`).
  Uwaga: `bit test` linkuje satsolv, więc potrzebuje `LIBRARY_PATH=<satsolv>/.bit/native/libsolv/lib` (patrz `scripts/run-tests.sh`).
* Źródła metadanych: `baseurl`, `mirrorlist` (kolejne lustra próbowane po kolei), `metalink` (jak mirrorlist + weryfikacja sha256 `repomd.xml`).
  Lustro, które obsłużyło sync, jest zapamiętane (`meta/<repo>/baseurl.chosen`) i używane do pobierania RPM (`meta::resolved`).
* `filelists => true` w `repos.hk`: pobiera filelists.xml, ładuje go do solvera (`pool_addfileprovides`) i dopisuje `<file>` do `installed.xml`.
* Blokada cache między równoległymi procesami (`cachelock.h#`: `mkdir` + pid, przejmowanie po martwym właścicielu, timeout).
* `repo_gpgcheck => true` + `gpgkey`: weryfikacja podpisu GPG `repomd.xml` (własny pęk kluczy w cache, gpgv; zły/brak podpisu odrzuca lustro).
* Integracja lpm/lepm: `docs/INTEGRATION.md`, jedno wywołanie `txn::flat_commit_rows` po zastosowaniu transakcji.
* Pobieranie RPM ma failover luster: przy złej sumie sha256 lub błędzie pliku próbowane są kolejne lustra z ostatniej synchronizacji
  (`meta::download_bases`); gdy żadne nie da poprawnego pliku — błąd z liczbą prób.
* `gpgcheck => true` wymaga teraz PODPISU pakietu (wcześniej `rpmkeys --checksig` przepuszczał pakiety niepodpisane, sprawdzając tylko skróty).
* Testy z prawdziwym RPM (`src/tests/rpm_test.h#`: rpmbuild + createrepo_c + gpg + rpmsign): pobranie, instalacja do roota, idempotencja,
  failover luster, podpisany/niepodpisany pakiet. Bez tych narzędzi testy są pomijane; CI instaluje `rpm createrepo-c gnupg`.
* Źródła `lpm`/`lepm` nie były w uploadzie — nie są częścią tego repo.
