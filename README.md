# Niky's Kitchen – web s blogem (Next.js)

**🌐 Web:** https://4613nikola-oss.github.io/nikys-kitchen-web/ · **📱 Appka:** https://4613nikola-oss.github.io/jidlo-od-a-z/

Nový web značky **Niky's Kitchen**: recepty (slané, sladké, nápoje) a krátké články o výživě, česky i anglicky. Je tu i obchod s digitálními produkty (zatím s ukázkami, prodej se připravuje). Časem sem přibude i appka – všechno v jednom projektu.

![Úvodní stránka Niky's Kitchen na počítači, tabletu a mobilu](docs/ukazky/ukazka-niky-web.webp)

**Technologie:** Next.js 16 (React 19), PostgreSQL 17, Docker, GitHub Actions + GitHub Pages, čeština a angličtina, přístupnost (WCAG).

## Jaký problém to řeší

Hodně lidí chce jíst zdravě, ale v praxi narazí na tohle:

- **Neví, kolik toho sníst.** Kalkulačka jim dá číslo v kcal, ale už neřekne, co si z toho dát k obědu.
- **Nemají čas.** Po práci nebo tréninku nechtějí složité recepty ani extra nákup.
- **Zapisování jídel je otravné.** Počítat a zapisovat každé sousto zabere čas a často vede k výčitkám, proto s tím hodně lidí brzy skončí.
- **Rady jsou roztroušené** po webech, appkách a sociálních sítích a často si odporují.

**Na co to je:** dát jednu jasnou odpověď na otázku *„co mám dnes jíst a kolik“*, a to bez zapisování a bez výčitek.

**Pro koho:** ženy i muži 18+, kteří berou zdravé jídlo jako investici do budoucna, ale nemají moc času. Chtějí zhubnout, udržet formu nebo nabrat svaly, často sportují nebo pracují na nohou.

**Čím je to jiné:**
- žádné zapisování jídel ani denní počítání, stačí jednou zadat profil,
- jeden základ receptu a tři varianty (zhubnout / udržet / nabrat), takže se pro celou rodinu vaří jednou,
- vaří se z toho, co je doma v ledničce, a nákupní seznam se sestaví sám,
- v plánu je i „sladká tečka“, protože zdravé jídlo nemá být trest,
- krátké texty s možností rozkliknout víc, čeština a angličtina, důraz na přístupnost (i pro lidi se zrakovým postižením),
- informace jen z ověřených zdrojů, bez zdravotních slibů.

## Proč se kouknout na web

- **Recepty pro lidi, kteří nemají čas.** Krátké postupy, jasné suroviny, přepočet porcí jedním klikem.
- **Jeden recept, tři varianty.** Stejný základ upravíš podle toho, jestli chceš zhubnout, udržet formu nebo nabrat, takže se nevaří zvlášť pro každého.
- **Články, které se dají přečíst za pár minut.** Nejdřív to hlavní „v kostce“, víc až po rozkliknutí, vždy s ověřenými zdroji.
- **Bez výčitek a bez zákazů.** Zdravé jídlo může být i sladké, a proto má každý plán svou „sladkou tečku“.
- **Pro co nejvíc lidí.** Čeština i angličtina, alergeny u každého receptu, přizpůsobené mobilu, s ohledem na čtečky obrazovky.
- **Navazuje na appku.** Z receptu se dostaneš rovnou do appky Jídlo od A–Z, kde si spočítáš, kolik toho sníst.

## Niky's Kitchen – jak to spolu souvisí

Niky's Kitchen má tři části. Cíl je pořád stejný: ulehčit lidem zdravé stravování bez složitého počítání a bez výčitek.

| Část | Co to je | Stav |
|------|----------|------|
| 🌐 **Web s blogem** (tento projekt) | recepty a články, každý recept má základ a varianty (zhubnout / udržet / nabrat) | online: https://4613nikola-oss.github.io/nikys-kitchen-web/ |
| 📱 **Appka Jídlo od A–Z** | kalkulačka příjmu, plán jídel, recepty z ledničky, nákupní seznam | online: https://4613nikola-oss.github.io/jidlo-od-a-z/ |
| 🛒 **Obchod** | digitální produkty: e-booky, online kuchařka, jídelní plány, kurzy | stránka obchodu s ukázkami je online, prodej připravujeme |

**Jak na sebe navazují:** web přivede čtenáře (recept, článek, sociální sítě) → appka mu pomůže v praxi (co a kolik jíst, z čeho uvařit) → obchod nabídne placené plány a e-booky pro ty, kdo chtějí víc.

Na webu: odkazy z receptů a článků vedou do appky (stránka Aplikace) a do obchodu (stránka Obchod). Recepty a články jsou propojené mezi sebou.

## Co na webu je

- **Úvod** – „Zpravodaj zdravé kuchyně“: titulek se zvýrazněným slovem, počty receptů a článků, Komiks dne s Tečkou
- **Recepty** – 29 receptů ve třech kategoriích, každý s fotkou, hledání (zvládne i překlepy), filtry podle jídla a alergenů, recept na 1 porci s přepočtem porcí i kcal, bílkoviny, odškrtávání surovin při vaření, alergeny (14 podle EU), varianty po dnech, tisk do PDF, tip od maskota Tečky
- **Detail receptu** – příběh receptu, náročnost jako obličej s tečkami, „Pro koho“, postup s fotkami a ikonkami kroků (čas a teplota zvýrazněné), tlačítko „Přidat do nákupu“, které pošle suroviny do appky, podobné recepty a články k tématu
- **Od babičky** – stránka s recepty podle babiččiných receptur
- **Články** – 6 delších článků s rámečky „Víš, že…?“, tipy a recepty v textu, filtr podle cíle (Fit / Normal / Svaly) a hashtagy, Tečka podle tématu, se zdroji
- **Obchod** – 7 produktů z databáze (plán, e-booky, kuchařka, kurz online a kurz naživo), formulář „Mám zájem“, ukázky zdarma, listování knihou; **newsletter** s dárkem (Startovací knížka v PDF) – přihlášky jdou přes Make do Google tabulky
- **Vzhled** – novinový a komiksový styl (tmavé obrysy, komiksová okénka s bublinou), vlastní ikonky místo emoji, maskot Tečka v tenké lince jako logo, mikroanimace (respektují „omezit pohyb“)
- **Aplikace, O mně** – představení dalších částí
- **Ochrana soukromí a prohlášení o přístupnosti** – vlastní stránky, odkaz v patičce
- Čeština a angličtina (`/cs/`, `/en/`), responzivní, přístupnost (WCAG), SEO (mapa webu, náhledy při sdílení, data receptů pro Google), maskot Tečka

## Ukázky

**Responzivní design:** stejná stránka na počítači, tabletu i mobilu.

![Recept Koláč od Niky na počítači, tabletu a mobilu](docs/ukazky/responzivita-recept.webp)

| Recept na počítači | Přehled receptů |
|---|---|
| ![Recept Koláč od Niky: čas, porce, kcal, bílkoviny, náročnost a alergeny](docs/ukazky/web-recept.webp) | ![Přehled receptů s hledáním a filtry podle kategorie, jídla a alergenů](docs/ukazky/web-recepty.webp) |

| Postup s fotkami kroků | Články |
|---|---|
| ![Suroviny s přepočtem porcí a postup s fotkami, zvýrazněnou teplotou a ikonkou kroku](docs/ukazky/web-recept-postup.webp) | ![Články: komiksové okénko, filtr podle cíle a hashtagy](docs/ukazky/web-clanky.webp) |

![Článek Kolik toho sníst](docs/ukazky/web-clanek.webp)

| Obchod | Detail produktu |
|---|---|
| ![Obchod: produkty s obálkami a ilustracemi kurzů, ceny](docs/ukazky/web-obchod.webp) | ![Kurz vaření naživo: cena, formulář Mám zájem, ilustrace skupiny, která vaří s lektorkou](docs/ukazky/web-produkt.webp) |

**Mikroanimace** (hrají jen chvilku; kdo má v telefonu „omezit pohyb“, uvidí rovnou konečný stav):

| Tečka se promění v dort | Odškrtnutí na nákupu |
|---|---|
| ![Animace: maskot Tečka se na úvodní stránce promění v dort](docs/ukazky/animace-tecka-dort.gif) | ![Animace: v nákupním seznamu se nakreslí fajfka a položka se přeškrtne](docs/ukazky/animace-odskrtnuti.gif) |

Fotky receptů jsou zatím ilustrační fotky s volnou licencí (Openverse/Flickr, CC0, Public Domain a CC BY). Autor a licence jsou u každé fotky na stránce receptu.

| Web v mobilu | Recept v mobilu | Appka: Můj den | Appka: nákup z receptu |
|---|---|---|---|
| ![Úvodní stránka v mobilu](docs/ukazky/web-mobil.webp) | ![Recept v mobilu s časem, porcemi a kcal](docs/ukazky/web-recept-mobil.webp) | ![Appka rozdělí denní příjem do jídel a navrhne recepty](docs/ukazky/appka-den.webp) | ![Nákupní seznam v appce podle skupin v obchodě](docs/ukazky/appka-nakup.webp) |

## Jak to funguje uvnitř

Recepty a články jsou uložené **jen jednou – v databázi PostgreSQL**. Web i appka si je berou odtud.

```mermaid
flowchart LR
    A[(Databáze<br>PostgreSQL)] -->|recepty, články,<br>alergeny| B[Next.js<br>sestaví web]
    B --> C[Hotové stránky<br>cs + en]
    B --> D[api/appka.json]
    C --> E[GitHub Pages]
    D --> E
    E --> F[Návštěvník webu]
    E -->|stáhne recepty| G[Appka<br>Jídlo od A–Z]
```

- **Při vývoji** běží databáze v Dockeru vedle webu. Obsah se dá prohlížet a upravovat v Admineru.
- **Při nasazení** si GitHub Actions spustí dočasnou databázi, nahraje do ní data z `db/init/`, sestaví web a výsledek zveřejní na GitHub Pages. Web je pak rychlý a nepotřebuje žádný server.
- **Appka** si stáhne `api/appka.json`. Když se to nepovede (bez internetu), použije záložní recepty, které má v sobě.

| Tabulky v databázi | Pohled pro appku |
|---|---|
| ![Seznam tabulek v Admineru](docs/ukazky/databaze-tabulky.webp) | ![Pohled appka_recepty: recepty v podobě, jakou potřebuje appka](docs/ukazky/databaze-appka.webp) |

**Tabulky:** `recepty`, `recepty_texty` (cs/en), `suroviny`, `alergeny` + `recepty_alergeny` (14 alergenů EU), `clanky`, `clanky_texty`, `recepty_clanky`, `newsletter`, obchod (`produkty`, `produkty_texty`, `slevove_kody`, `objednavky`, `objednavky_polozky`) a pohled `appka_recepty`.

## Spuštění

Všechno se spouští **jen v Dockeru**, nic se neinstaluje do Windows.

```
docker compose up -d                          # web → http://localhost:3000/cs/, databáze → http://localhost:8081
docker compose logs -f web                    # co se děje (Ctrl+C ukončí výpis)
docker compose restart web                    # když server nevidí nový soubor
docker compose down                           # zastavit
docker compose exec web npm run lint          # kontrola kódu
docker compose exec web npx next build        # statický web do složky out/
```

Úvodní adresa `/` přesměruje na `/cs/` až v hotovém buildu. Ve vývoji otevírej rovnou `/cs/` nebo `/en/`.

### Databáze

Při prvním spuštění zkopíruj `.env.example` jako `.env` a vymysli si heslo. Soubor `.env` se na GitHub nenahrává.

**Adminer** (http://localhost:8081): systém *PostgreSQL*, server `db`, uživatel, heslo a databáze podle `.env`.

```
docker compose exec db sh /db/zaloha.sh      # po úpravách v Admineru: uloží data do db/init/02-data.sql
docker compose down -v                       # POZOR: smaže databázi; při dalším startu se nahraje znovu z db/init/
```

Nejdřív zálohuj, pak nahraj na GitHub – jinak se úpravy z Admineru na živý web nedostanou.
## Struktura

```
app/[lang]/        stránky pro každý jazyk (cs, en)
  layout.js        společný rámec: písma, hlavička, patička
  page.js          domovská stránka
  recepty/ clanky/ aplikace/ obchod/ o-mne/
app/api/appka.json/ recepty a články pro appku (vznikne při sestavení)
db/init/           01-tabulky.sql (struktura), 02-data.sql (obsah) – nahraje se do databáze
db/zaloha.sh       záloha dat z databáze zpět do 02-data.sql
components/        Header, NavMenu, Footer, Tecka, RecipeCard, ArticleCard, PortionCalculator
dictionaries/      cs.json, en.json – texty webu (ne v kódu)
lib/               db.js (připojení k databázi), content.js (recepty a články), i18n.js, asset.js
app/globals.css    barvy, písma, rozměry jako proměnné
assets/            logo NK, maskot Tečka
public/            favicon, obrázky receptů
```

## Větve

- `dev` – rozpracované změny
- `main` – hotové a schválené

## Fáze

* **Fáze 0 (hotovo):** nastavení, Docker, struktura, jazyky, barvy a písma
* **Fáze 1 (hotovo, první verze):** recepty, články, design, maskot
* **Databáze (hotovo):** PostgreSQL v Dockeru, web i appka čtou recepty z jedné databáze
* **Hotovo:** SEO, ochrana soukromí a přístupnost, newsletter, obchod s ukázkami, novinový a komiksový vzhled, delší články, propojení receptů s appkou (nákupní seznam)
* **Později:** appka uvnitř webu, placený prodej, přihlášení i na webu
