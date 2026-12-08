# BadView – třídění fotek z mostních prohlídek

Jednosouborová HTML aplikace na výběr a pojmenování fotek z prohlídek mostů, propustků a dalších konstrukcí. Nic se neinstaluje a nepotřebuje server.

## Verze

Aktuální verze je **2.0** (matrice CEV a upřesnění). Číslo verze je v hlavičce nápovědy (`?`). Drobné úpravy se číslují 2.1, 2.2…

## Spuštění

Stáhněte `BadView.html` a otevřete ho v **Google Chrome** nebo **Microsoft Edge** (jiné prohlížeče neumí pracovat se složkami).

## Postup

1. Vyberte typ objektu (Most, Propustek nebo vlastní typ).
2. Klikněte na **Otevřít (O)** (nebo stiskněte O). V okně se soubory vidíte náhledy a vyberete fotky myší s Ctrl nebo Shift (všechny Ctrl+A). Fotky (JPG) se seřadí podle data pořízení.
3. Ke každé vybrané fotce přiřaďte část konstrukce.
4. **Export** ukáže seznam nových názvů a fotky zkopíruje do cílové složky. Tu vyberete jednou přes **Změnit…** a aplikace si ji pamatuje. Originály zůstávají beze změny.

## Ovládání

| Klávesa | Akce |
|---|---|
| číslo části + `Enter` | přiřadit fotku k části (např. `74` `Enter` = Vozovka) |
| klik na část v seznamu | přiřadit fotku k části |
| 3 číslice + `Enter` | část + upřesnění (např. `063` = část 06 OP1, upřesnění 3 dřík → „OP1 - drik“; jde i `6.3`) |
| `←` `→` | předchozí / další fotka |
| `N` | poznámka k fotce (např. závada), `Enter` uloží |
| `Delete` | zrušit přiřazení |
| `Z` | označit fotku se závadou (červený rámeček) |
| `O` | otevřít fotky |
| `V` | převzít současný název fotky (znovu V = zrušit) |
| `U` | skok na další nepřiřazenou fotku |
| `P` | jen přiřazené fotky (znovu P = vše) |
| `E` | export (v okně exportu E spustí kopírování) |
| `Ctrl+Z` | vrátit poslední akci (přiřazení, odebrání, poznámka, závada, otočení, kresba) |
| `Ctrl+Y` / `Ctrl+Shift+Z` | znovu provést vrácenou akci |
| `?` | nápověda se všemi klávesovými zkratkami |
| `R` | otočit fotku o 90° (projeví se v exportované kopii) |
| `F` | zobrazit jen fotky části aktuální fotky (znovu F = vše) |
| `C` | porovnat s jinou fotkou stejné části (← → přepíná, 1 / 2 odebere levou / pravou fotku z části, Esc konec) |
| `D` | kreslení do fotky: rámeček, elipsa, čára, šipka, text (vypálí se jen do exportované kopie) |
| `Esc` | smazat napsané číslo |
| klik do fotky | přiblížit / oddálit |

## Další funkce

- Miniatury jsou vlevo a filtrují se na vše, nepřiřazené, přiřazené, se závadou nebo jen jednu část (klávesa F, nebo klik na počet u části v matrici).
- Pravý panel s částmi jde rozšířit tažením levé hrany (dvojklik vrátí původní šířku), přepnout na 2 sloupce a pod tlačítkem Aa (vedle ⚙) zmenšit písmo i mezery mezi řádky.
- Tlačítko **Závady…** upraví seznam častých závad, které se nabízejí při psaní poznámky.
- Rozdělaná práce se průběžně ukládá v prohlížeči. Po opětovném otevření stejné složky ji aplikace nabídne obnovit. Tlačítko **Projekty** ukáže všechny uložené práce: jde je otevřít, smazat jednotlivě nebo všechny najednou. Uchovává se nejvýš 10 posledních prací a každá nejdéle 10 dní, starší se mažou samy. Po exportu jde práci smazat tlačítkem „Smazat rozdělanou práci“.

## Návrat k už přejmenovaným fotkám

Otevřete už přejmenované fotky a klikněte na **Převzít**. Všechny nepřiřazené fotky si ponechají svůj současný název (bez .jpg), za něj se při exportu jen přidá poznámka, např. `03 Opera L - trhlina`. Jednotlivou fotku převezmete nebo převzetí zrušíte klávesou `V`. Když převzatou fotku přiřadíte k části matrice, převzatý název se zahodí a fotka se pojmenuje podle matrice. Nově přiřazené fotky se číslují až za nejvyšším převzatým číslem.

## Pojmenování výstupu

- Všechny kopie jdou do jedné složky, bez podsložek.
- Fotky jsou seřazené podle pořadí částí v matrici, uvnitř části podle data pořízení (EXIF), a očíslované průběžně 01, 02, 03…
- Název = pořadové číslo + název části + případně ` - poznámka`, bez diakritiky.
- Příklad: `01 NK - trhlina.jpg`, `02 Vozovka.jpg`.
- Nepřiřazené fotky se nekopírují.

Podobu názvu jde změnit tlačítkem **Formát názvu**. Výchozí šablona je `{poradi} {cast}[ - {pozn}]`.

| Značka | Význam |
|---|---|
| `{poradi}` | průběžné číslo fotky (01, 02…) |
| `{cast}` | název části z matrice |
| `{pozn}` | poznámka k fotce |
| `{cislo}` | číslo části v matrici |
| `{datum}` | datum pořízení (2026-12-03) |
| `{cas}` | čas pořízení (14-35) |
| `{original}` | původní název souboru |

Text v hranatých závorkách se vynechá, když je značka uvnitř prázdná. Nastavit jde také počet číslic, číslo, od kterého se čísluje, a odstranění diakritiky.

## Matrice

Matrice (seznam částí konstrukce) jde upravit přímo v aplikaci přes ozubené kolečko ⚙ vedle nadpisu „Části matrice“: přidat, přejmenovat, přečíslovat nebo smazat část a přidat vlastní typ objektu. Čísla určují jen pořadí. Úpravy si pamatuje prohlížeč.

Matrice jde uložit do textového souboru (⚙ → **Uložit do souboru (.txt)**), upravit v Poznámkovém bloku a načíst zpět (⚙ → **Načíst ze souboru**). Takhle si je můžete předat s kolegou. Formát souboru:

```
[Most]
01 Pohled po smeru staniceni
02 Pohled proti smeru staniceni
...
[Propustek]
01 Pohled po smeru staniceni
```

### Barevné skupiny

Části matrice jsou rozdělené do barevných skupin (pohledy, spodní stavba, ložiska, nosná konstrukce, závěry, svršek a vybavení, okolí). V pravém panelu má každá skupina nadpis a barevný pruh. V editoru matrice (⚙) jde u každé skupiny změnit barvu, název a část, od které začíná. Tím se posouvá hranice. Skupiny jde přidat, smazat a barvy úplně vypnout. V textovém souboru začíná skupinu řádek `== Název #barva`.

### Proměnný počet polí

V názvu části matrice můžete použít značky:

- `{P}`: řádek se zopakuje pro každý pilíř (P2, P3…).
- `{pole}`: řádek se zopakuje pro každé pole (1, 2…).
- `{OPk}`: koncová opěra (OP2 u jednoho pole, OP4 u tří polí).
- `{loz}`, `{pric}`, `{zav}`: řádek se zopakuje pro každou podpěru, která má ve schématu ložiska, příčník nebo závěr.

Počet polí se zadává v pravém panelu („Polí“). U 3 polí tak matrice mostu obsahuje OP1, P2, P3, OP4 a části se očíslují průběžně. Výchozí matrice Most tyto značky už používá.

**Schéma mostu** (tlačítko Schéma nebo klávesa S) nakreslí opěry, pilíře a pole podle počtu polí. Pod každou podpěrou zapnete, co na ní je (L ložiska, Př příčník, Z závěr), a matrice se podle toho upraví. Zelené prvky už mají přiřazené fotky.

Typy ze souboru nahradí stejnojmenné typy, ostatní zůstanou. Řádky s `#` se ignorují. `matrice.txt` obsahuje výchozí matrice, starší `matrice.json` jde načíst taky.

## Matrice CEV a upřesnění

Vedle původních matric jsou typy **Most (CEV)**, **Most klenbový (CEV)**, **Most ekodukt (CEV)**, **Propustek (CEV)** a **PHS (CEV)**. Části jsou seřazené a obarvené podle kategorií systému CEV (Pohledy, 1 Spodní stavba, 2.1 NK, 2.2 Ložiska, 2.3 Závěry, 2.4 Čelní zdi a přesypávka, 3 Svršek, 4 Vybavení, 5 Další části).

Část říká *kde* (OP1, P2, NK pole 1), upřesnění *co* (dřík, úložný práh, vpravo…). Sady upřesnění: vlastní sada části, jinak sada skupiny, jinak společná sada typu. V `matrice.txt` se zapisují řádkem `+ 1 vpravo | 2 vlevo | …` pod `[typ]`, `== skupinu` nebo část. Do názvu souboru se upřesnění přidá za název části, nebo tam, kde je ve formátu značka `{upr}`.
