# EveryButler geodata — obce a regiony z OpenStreetMap / municipalities and regions from OpenStreetMap

[Česky](#česky) · [English](#english)

Vydání / Release: [`v2026.12.10`](https://github.com/EveryButler/everybutler-geodata/releases/tag/v2026.12.10) ·
manifest SHA256 `5926a89a006e304f2622ceb7d806a3416a98c372f61ff12718e0be1f0387670e` (14 668 B) ·
22 balíků / packages, 330 776 146 B.

| Kód / Code | Stát / Country | Regiony / Regions | Obce / Municipalities | Soubor / File | MB |
| --- | --- | ---: | ---: | --- | ---: |
| AT | Rakousko / Austria | 9 | 2 090 | `5526c81c120180d5b0fdeaece8efeaa0c42d58d8f48223b745a8e788ab282cd3.json.gz` | 13.7 |
| BE | Belgie / Belgium | 3 | 565 | `b558fb344bcdb1e74de8ab2d67b3bde45911ab966ef7b8e35b18a14964b651fb.json.gz` | 4.1 |
| BG | Bulharsko / Bulgaria | 28 | 265 | `3fa7adeaaec6c199146ae8962aa1edaf57f2f4fb84232e8638cc8f9056163a2a.json.gz` | 6.4 |
| DE | Německo / Germany | 16 | 10 931 | `dedcf896d813f01e8cf49d23b2f62bb4dbe01eb756a56e69ec2a6039039e88f6.json.gz` | 46.8 |
| DK | Dánsko / Denmark | 5 | 98 | `26e1f5ae2838d97c39734f49a102874612cd69b50d66932f28c891a41aefb97f.json.gz` | 6.2 |
| EE | Estonsko / Estonia | 15 | 78 | `5202f008166426c7b7768a595b6c24e19a194e80c76440432f840831efa92024.json.gz` | 5.4 |
| ES | Španělsko / Spain | 19 | 8 124 | `b6f954c2cfe40b164c0cfa950dafd247b57e98453290c5e6285a1d5b874c2f76.json.gz` | 35.0 |
| FI | Finsko / Finland | 19 | 302 | `57bdc6c3332250c45531f52921745ebbd038c701844ca98a290e0859f758345e.json.gz` | 2.7 |
| FR | Francie / France | 18 | 34 873 | `0ebdec3ca5a6d6a4babe37f49cd6c5242ccdd9594a66dc0767972daed0330a27.json.gz` | 115.3 |
| HU | Maďarsko / Hungary | 20 | 3 155 | `8bd71201ff6d6ec83d742618abe9b274a0cc4337eca3bcd49ddb32a59d8d819d.json.gz` | 6.7 |
| IT | Itálie / Italy | 20 | 7 890 | `6b93848eab261a44043a2bbe29991d810f73cadf18bd59b2b17024e8fd91be19.json.gz` | 39.0 |
| LI | Lichtenštejnsko / Liechtenstein | 0 | 11 | `3a0a0b0670e8fe3b4c3e3bdba76768382dd02e95e8f5b32d0ecf0dad023b73d8.json.gz` | 0.1 |
| LT | Litva / Lithuania | 10 | 60 | `0fbe4e54918c46cac5e424f05f33874d0aa563937b755d4ca0f709f80f8bda5a.json.gz` | 2.3 |
| LU | Lucembursko / Luxembourg | 12 | 100 | `fab0400468105f69fe72df6a5060775096b4f6650c67370ab52d2024fe19103d.json.gz` | 1.0 |
| LV | Lotyšsko / Latvia | 0 | 42 | `21dfebba0bb189d8916cf530992e78d9071900731cf843119bbb1df83ab6a256.json.gz` | 1.7 |
| MT | Malta / Malta | 0 | 68 | `f00ec9fb5dd86e10a27ad791b06e2f39eaee44331366197325bc688f3aa8e2be.json.gz` | 0.2 |
| NL | Nizozemsko / Netherlands | 12 | 342 | `cf6c833519af60a489dae77b49dedf54f4d8d7860e298278ae0e63cc45a82552.json.gz` | 2.4 |
| PL | Polsko / Poland | 16 | 2 475 | `818a697b52f7a6a6ddee4a9462751440717429a30ed5faf9c330661f7a009235.json.gz` | 19.4 |
| PT | Portugalsko / Portugal | 20 | 308 | `d18968c1ffc19fdd1239d4b5e24a5986a2bff1e9eef467303e8f3c4d4786dd99.json.gz` | 6.9 |
| SE | Švédsko / Sweden | 21 | 290 | `ff1d805302fafc18c2aad80b0b341e2ff2228c492ce37cf1e99cc0fc7e17ad13.json.gz` | 4.1 |
| SI | Slovinsko / Slovenia | 0 | 212 | `6f8151f2b737a053c61e1b82509ee8528fdb90eacbf898cadfff41995dfcbd82.json.gz` | 2.4 |
| SK | Slovensko / Slovakia | 8 | 2 890 | `638534b2eea7881447f1a30a64cd5c573cb428a2899d1e44eb4a1f24ff80da66.json.gz` | 9.2 |

Regiony 0 = stát nemá v katalogu regionální úroveň (obce leží přímo pod státem). /
Regions 0 = the country has no regional level in the catalogue (municipalities sit directly under the country).

---

## Česky

### Co to je

Odvozená databáze správních území 22 evropských států, kterou EveryButler používá pro „konkrétní území“ (obec, region,
stát), ve kterém poskytovatel služeb pracuje. Pro každý stát jeden balík `<sha256>.json.gz` (gzip, JSON, UTF-8)
s celým státem, jeho regiony a všemi obcemi:

- `id`, `versionId` — stabilní identita území a přesná verze (UUID), `parentTerritoryId` — nadřazené území;
- `kind` — `3` stát, `2` region, `1` obec; `countryCode` — ISO 3166-1 alpha-2;
- `name` — název z OSM; `sourceKey` — národní kód obce nebo ISO 3166-2 regionu (např. `SK:ISO3166-2:SK-BC`);
- `osmRelationId`, `sourceUrl` — relace OpenStreetMap, ze které území vzniklo; `sourceRevision` — revize vydání;
- `fullGeometryWkt` — párovací geometrie (WKT, WGS 84), `previewGeoJson` — zjednodušený náhled (GeoJSON).

Hlavička balíku nese licenci, atribuci, popis zdroje (soubor, SHA256, velikost, čas a URL extraktu OSM) a postup
(pravidlo státu, verze nástrojů, parametry zjednodušení). Soubor `manifest.json` vyjmenovává balíky s jejich SHA256,
velikostí, zdrojem a počty.

### Licence

Obsahuje data z OpenStreetMap, © přispěvatelé OpenStreetMap. Databáze je zpřístupněna pod licencí
[Open Data Commons Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/); jednotlivý
obsah databáze pod [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). Podrobnosti
o autorských právech OSM: <https://www.openstreetmap.org/copyright>. Plné znění v souboru [`LICENSE`](LICENSE).

Při použití uveďte „© OpenStreetMap contributors · ODbL 1.0“. Pokud z těchto dat veřejně používáte odvozenou
databázi, sdílejte ji pod ODbL 1.0 (ODbL § 4.4 a 4.6).

Národní kódy obcí v Maďarsku (KSH) a Bulharsku (LAU) jsou spárované přes Wikidata (vlastnosti P939 a P782,
licence CC0 1.0) podle značky `wikidata` relace OSM.

### Jak ověřit stažené soubory

1. Stáhněte přílohy vydání `v2026.12.10` (balíky, `manifest.json`, `SHA256SUMS`).
2. Otisk manifestu musí být `5926a89a006e304f2622ceb7d806a3416a98c372f61ff12718e0be1f0387670e`:
   `sha256sum manifest.json` (stejný soubor je i v tomto repozitáři).
3. Ověřte všechny soubory: `sha256sum -c SHA256SUMS` (Linux) nebo `shasum -a 256 -c SHA256SUMS` (macOS);
   ve Windows `Get-FileHash -Algorithm SHA256 <soubor>`.
4. Název balíku je jeho SHA256 a `manifest.json` uvádí u každého státu `sha256` a `bytes` — balík, který
   manifestu neodpovídá, nepoužívejte.

### Jak data vznikla

- **Zdroj:** extrakty OpenStreetMap ve formátu PBF z 7.–9. 12. 2026 — evropský extrakt Geofabrik (zrcadlo
  ftp5.gwdg.de) a extrakty států z download.openstreetmap.fr; u FR a ES navíc zámořská území a několik cest přímo
  z API OpenStreetMap, u NL karibské extrakty. Každý balík nese URL, SHA256, velikost a čas svého extraktu.
- **Výběr:** z extraktu se vyberou jen hraniční relace (`boundary=administrative`) státu, regionů a obcí s jejich
  cestami a uzly, bez metadat (žádná jména uživatelů OSM) a bez značek cest a uzlů (podmnožina OPL, pyosmium 4.3.2 /
  libosmium 2.23.1). Podmnožina je připnutá otiskem SHA256, takže stejný vstup dá vždy stejný výsledek.
- **Pravidlo státu:** pro každý stát je pevně dané, na které úrovni `admin_level` leží obce a regiony a která značka
  nese národní kód (např. SK úroveň 8 a `ref` = kód obce ZUJ, regiony úroveň 4 a ISO 3166-2). Počet obcí se kontroluje
  proti počtu jednotek LAU Eurostatu; odchylky (např. Bratislava a Košice jako jedna obec místo městských částí) jsou
  v pravidle popsané. Kód obce se nikdy neodhaduje — obec bez platného národního kódu se nevydává.
- **Geometrie:** polygony se složí z cest relace (shapely 2.2.0, GEOS 3.14.1); obce, které se v OSM překrývají, se
  nevydávají a neopravují (vrátí se s dalším vydáním po opravě v OSM). Obce i regiony se zjednodušují společně po
  úrovních (`coverage_simplify`, 10 m, státní hranice a pobřeží beze změny), takže sousedé sdílejí tutéž hranu — bez
  mezer a překryvů; náhled 50 m.
- **Determinismus:** gzip bez jména a času; dva běhy nad stejnými vstupy dají bajtově shodné balíky i manifest.

### Chyby v hranicích

Chyby v hranicích opravujte přímo v OpenStreetMap; promítnou se do dalšího vydání.

---

## English

### What this is

A derived database of the administrative areas of 22 European countries that EveryButler uses for the "specific
area" (municipality, region, country) a service provider works in. One package `<sha256>.json.gz` (gzip, JSON,
UTF-8) per country with the whole country, its regions and all its municipalities:

- `id`, `versionId` — stable area identity and exact version (UUID), `parentTerritoryId` — the parent area;
- `kind` — `3` country, `2` region, `1` municipality; `countryCode` — ISO 3166-1 alpha-2;
- `name` — name from OSM; `sourceKey` — national municipality code or ISO 3166-2 region code (e.g. `SK:ISO3166-2:SK-BC`);
- `osmRelationId`, `sourceUrl` — the OpenStreetMap relation the area comes from; `sourceRevision` — release revision;
- `fullGeometryWkt` — matching geometry (WKT, WGS 84), `previewGeoJson` — simplified preview (GeoJSON).

The package header carries the licence, attribution, the source (file, SHA256, size, timestamp and URL of the OSM
extract) and the method (country rule, tool versions, simplification parameters). `manifest.json` lists the packages
with their SHA256, size, source and counts.

### Licence

Contains data from OpenStreetMap, © OpenStreetMap contributors. The database is made available under the
[Open Data Commons Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/); individual
contents of the database under the [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
OSM copyright details: <https://www.openstreetmap.org/copyright>. Full text in [`LICENSE`](LICENSE).

Attribute as "© OpenStreetMap contributors · ODbL 1.0". If you publicly use a derived database of this data, share it
under ODbL 1.0 (ODbL §§ 4.4 and 4.6).

National municipality codes for Hungary (KSH) and Bulgaria (LAU) are matched through Wikidata (properties P939 and
P782, CC0 1.0) by the `wikidata` tag of the OSM relation.

### How to verify the download

1. Download the assets of release `v2026.12.10` (packages, `manifest.json`, `SHA256SUMS`).
2. The manifest digest must be `5926a89a006e304f2622ceb7d806a3416a98c372f61ff12718e0be1f0387670e`:
   `sha256sum manifest.json` (the same file is in this repository).
3. Verify all files: `sha256sum -c SHA256SUMS` (Linux) or `shasum -a 256 -c SHA256SUMS` (macOS);
   on Windows `Get-FileHash -Algorithm SHA256 <file>`.
4. A package is named by its SHA256 and `manifest.json` gives `sha256` and `bytes` for each country — do not use a
   package that does not match the manifest.

### How the data was made

- **Source:** OpenStreetMap PBF extracts of 7–9 December 2026 — the Geofabrik Europe extract (ftp5.gwdg.de mirror)
  and country extracts from download.openstreetmap.fr; for FR and ES also overseas territories and a few ways straight
  from the OpenStreetMap API, for NL the Caribbean extract. Each package names the URL, SHA256, size and timestamp of
  its extract.
- **Selection:** only the boundary relations (`boundary=administrative`) of the country, its regions and
  municipalities are taken from the extract with their ways and nodes, without metadata (no OSM user names) and
  without way and node tags (an OPL subset, pyosmium 4.3.2 / libosmium 2.23.1). The subset is pinned by SHA256, so the
  same input always gives the same output.
- **Country rule:** each country has a fixed `admin_level` for municipalities and regions and a fixed tag carrying
  the national code (e.g. SK level 8 and `ref` = ZUJ municipality code, regions level 4 and ISO 3166-2). The number of
  municipalities is checked against Eurostat's LAU count; differences (e.g. Bratislava and Košice as one municipality
  instead of their boroughs) are documented in the rule. A municipality code is never guessed — a municipality without
  a valid national code is not released.
- **Geometry:** polygons are assembled from the relation's ways (shapely 2.2.0, GEOS 3.14.1); municipalities that
  overlap in OSM are left out, not repaired (they return with a later release once fixed in OSM). Municipalities and
  regions are simplified together per level (`coverage_simplify`, 10 m, the country border and coastline unchanged), so
  neighbours share the same edge — no gaps, no overlaps; the preview at 50 m.
- **Determinism:** gzip without name and time; two runs over the same inputs give byte-identical packages and manifest.

### Boundary errors

Please fix boundary errors directly in OpenStreetMap; they will be picked up by the next release.
