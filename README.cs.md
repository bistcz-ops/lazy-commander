<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Ikona Lazy Commanderu">
</p>

<h1 align="center">Lazy Commander</h1>

<p align="center">
  Dvoupanelový správce souborů pro macOS ovládaný klávesnicí.<br>
  Pro všechny, kterým na Macu chybí Total Commander.
</p>

<p align="center">
  <a href="https://github.com/bistcz-ops/lazy-commander/releases/download/v1.0.0-beta.1/LazyCommander-1.0.0-beta.1-arm64.dmg"><img src="assets/download-cs.svg" width="360" alt="Stáhnout Lazy Commander pro macOS (DMG)"></a><br>
  <sub>1.0 Public Beta 1 · 6 MB · <a href="#stažení-a-instalace">Jak aplikaci poprvé spustit</a></sub>
</p>

<p align="center">
  <a href="README.md">🇬🇧 English</a> · 🇨🇿 <b>Čeština</b>
</p>

<p align="center">
  <a href="https://github.com/bistcz-ops/lazy-commander/releases"><img src="https://img.shields.io/github/v/release/bistcz-ops/lazy-commander?include_prereleases&label=st%C3%A1hnout" alt="Poslední verze"></a>
  <img src="https://img.shields.io/badge/macOS-12%2B-blue" alt="macOS 12 a novější">
  <img src="https://img.shields.io/badge/Apple%20Silicon-nativn%C4%9B-brightgreen" alt="Nativně pro Apple Silicon">
  <img src="https://img.shields.io/badge/cena-zdarma-orange" alt="Zdarma">
</p>

![Lazy Commander: vlevo Stažené soubory, vpravo Dokumenty](assets/screenshots/main-cs-light.png)

---

## Proč Lazy Commander?

- **Dva panely, ruce na klávesnici.** F3–F8, Tab, Ctrl i Option fungují tak, jak je znáte z ortodoxních správců souborů. Funguje i obvyklé Cmd z macOS.
- **Rychlý a nativní.** Je napsaný v Rustu a startuje okamžitě. Kopírování, přesun i mazání běží na pozadí s ukazatelem průběhu a tlačítkem Zrušit, takže okno nikdy nezamrzne.
- **Pro moderní Mac.** Mazání jde do Koše (včetně „Vrátit zpět“). Soubory pošlete přes AirDrop, Mail, Zprávy nebo Tailscale, prohlédnete si je přes Quick Look a přetáhnete do jakékoli aplikace a zpět.
- **Rozumí cloudovým úložištím.** U Google Drive, OneDrive, Dropboxu a iCloud Drive vidíte, které soubory jsou v Macu a které jen online. Jedním klikem je stáhnete nebo uvolníte místo, a velikost složek zjistíte, aniž by se cokoli stahovalo.
- **Soukromí především.** Žádná telemetrie, analytika ani síťový kód. Lazy Commander se sám nikdy nepřipojuje k internetu.

## Funkce

**Navigace**
- Dva panely se zobrazením *Podrobně*, *Stručně* a *Ikony* a nastavitelnými sloupci
- Záložky v každém panelu, zamčené záložky a rozbalovací menu pro skryté záložky
- Oblíbené složky (Hotlist), historie zpět a vpřed, lišta disků a míst s vysunutím
- Přirozené řazení, které rozumí číslům i diakritice
- Záložky, oblíbené složky a nastavení se obnoví při každém spuštění

**Operace se soubory**
- Kopírování (F5), přesun (F6) a mazání (F8) běží na pozadí s průběhem a možností zrušení
- Bezpečné slučování složek a zachování symlinků
- Přejmenování přímo v panelu (Shift+F6), které označí jen název bez přípony
- Hromadné přejmenování (Ctrl+M) s maskami, nahrazováním a změnou velikosti písmen
- Balení a rozbalování ZIP archivů (Option+F5 / Option+F9)
- Výběr podle masky (`+`, `-`, `*`), porovnání složek, výpočet velikosti složek

**Prohlížení a hledání**
- Vestavěný prohlížeč (F3) pro text, hex a obrázky a rychlý náhled (Ctrl+Q) s náhledy Quick Look pro PDF, Office, iWork a další
- Vestavěný textový editor (F4)
- Rychlé hledání psaním, okamžitý filtr (Ctrl+S), hledání souborů (Option+F7)
- Vestavěný příkazový řádek, který začíná v aktuální složce

**macOS a cloud**
- Otevřít Terminál nebo iTerm v aktuální složce, Otevřít v aplikaci, Ukázat ve Finderu
- Odznaky stavu cloudových souborů a akce Ponechat v Macu a Uvolnit místo
- Rychlý přístup k nastavení Plného přístupu k disku

**Vzhled**
- Světlé a tmavé téma, včetně retro modrého
- Vlastní klávesové zkratky
- 7 jazyků a možnost přidat vlastní jazykové balíčky

## Klávesové zkratky

| Klávesa | Akce | Klávesa | Akce |
|---|---|---|---|
| `Tab` | Přepnout panel | `Ctrl+T` | Nová záložka |
| `F3` | Zobrazit | `Ctrl+W` | Zavřít záložku |
| `F4` | Upravit | `Ctrl+U` | Prohodit panely |
| `Shift+F4` | Nový textový soubor | `=` | Cíl = zdroj |
| `F5` | Kopírovat | `Ctrl+D` | Oblíbené složky |
| `F6` | Přesunout | `Ctrl+Q` | Rychlý náhled |
| `Shift+F6` | Přejmenovat | `Ctrl+S` | Okamžitý filtr |
| `F7` | Nová složka | `Ctrl+H` | Skryté soubory |
| `F8` | Smazat (do Koše) | `Ctrl+L` | Velikost složky |
| `Option+F7` | Hledat soubory | `Shift+F2` | Porovnat složky |
| `Ctrl+M` | Hromadné přejmenování | `Option+F5` / `Option+F9` | Zabalit / rozbalit ZIP |
| `Option+←` / `Option+→` | Historie zpět / vpřed | `F1` | Všechny zkratky |

## Snímky obrazovky

**Tmavý motiv.** Šest vestavěných motivů, od klasického světlého po retro modrý.

![Lazy Commander v tmavém motivu](assets/screenshots/main-cs-dark.png)

**Klávesové zkratky.** Každou akci si můžete v konfiguraci přemapovat.

![Klávesové zkratky v konfiguraci](assets/screenshots/settings-hotkeys-cs.png)

## Stažení a instalace

1. Stáhněte `.dmg` zeleným tlačítkem nahoře, nebo poslední verzi ze stránky **[Releases](https://github.com/bistcz-ops/lazy-commander/releases)**.
2. Otevřete ho a přetáhněte **Lazy Commander** do složky **Aplikace**. Spouštějte ho vždy ze složky Aplikace, ne přímo z DMG.

> [!IMPORTANT]
> **První spuštění: macOS aplikaci napoprvé zablokuje.** Tahle beta zatím není notarizovaná u Applu, takže macOS napíše, že Lazy Commander nemůže ověřit. Stačí ho jednou odblokovat a pak už se spouští normálně:
>
> 1. V dialogu klikněte na **Hotovo**, ne na *Přesunout do koše*.
> 2. Otevřete **Nastavení systému → Soukromí a zabezpečení** a sjeďte dolů.
> 3. U Lazy Commanderu klikněte na **Přesto otevřít** a potvrďte heslem nebo Touch ID.
> 4. Spusťte Lazy Commander znovu ze složky Aplikace.

3. **Doporučeno:** povolte Lazy Commanderu **Plný přístup k disku** (Nastavení systému → Soukromí a zabezpečení → Plný přístup k disku). Pak může procházet všechny složky bez opakovaných dotazů. V konfiguraci aplikace na to najdete zkratku.

**Požadavky:** macOS 12 Monterey nebo novější a Mac s čipem Apple Silicon (M1 a novější). Macy s Intelem zatím podporované nejsou.

## Jazyky

English, Čeština, Slovenčina, Deutsch, Polski, Español a Français. Všech sedm jazyků je přeložených celých.

Chcete Lazy Commander ve svém jazyce? V aplikaci otevřete **Konfigurace → Jazyk → Exportovat šablonu**, přeložte soubor `.lng` a pošlete ho v [issue s překladem](https://github.com/bistcz-ops/lazy-commander/issues/new/choose). Překladatelé jsou uvedeni v aplikaci.

## Soukromí

Lazy Commander neobsahuje telemetrii, analytiku ani síťový kód. Soubory opustí váš Mac jen tehdy, když je sami pošlete přes AirDrop, Mail, Zprávy nebo Tailscale. Nastavení se ukládá jen lokálně do `~/Library/Application Support/LazyCommander/`. Podrobnosti najdete v [PRIVACY.md](PRIVACY.md).

## Chyby, nápady a kontakt

Pište prosím do [Issues](https://github.com/bistcz-ops/lazy-commander/issues). Česky i anglicky. Když přikládáte screenshot, zkontrolujte, že na něm nejsou osobní údaje (názvy souborů, uživatelská jména, cesty).

Ostatní dotazy (licence, spolupráce, média) posílejte na **hello@lazycommander.app**.

## Je to zdarma?

Ano. **Lazy Commander 1.x je zdarma** pro osobní i firemní použití. Budoucí velké verze mohou nabídnout volitelnou placenou licenci, ale každá verze, kterou už máte, zůstane zdarma navždy.

Zatím projekt nejvíc podpoříte, když repozitáři dáte ⭐ hvězdičku a řeknete o něm kamarádům.

## Časté otázky

**Je to Total Commander pro Mac?**
Ne. Lazy Commander je samostatná aplikace inspirovaná klasickými ortodoxními správci souborů. S Total Commanderem ani jeho autorem nemá nic společného.

**Kde je zdrojový kód?**
Lazy Commander má uzavřený kód. Tento repozitář slouží ke stahování, dokumentaci a hlášení chyb.

**Proč „Lazy“?**
Protože nejrychlejší práce se soubory je ta, při které nesáhnete na myš.

## Licence

Lazy Commander je freeware, viz [LICENSE.md](LICENSE.md). Používá open-source komponenty pod jejich vlastními licencemi (MIT, Apache-2.0 a další), jejichž seznam je v aplikaci.

---

<sub>Lazy Commander je nezávislý projekt. Není nijak spojen se společností Ghisler Software GmbH ani s autory jiných správců souborů, ani jimi podporován či sponzorován. Total Commander je produkt společnosti Ghisler Software GmbH. Všechny ostatní názvy produktů a ochranné známky patří jejich vlastníkům.</sub>
