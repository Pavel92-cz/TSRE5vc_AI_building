# AGENTS.md — komunitní pravidla AI asistované tvorby pro Open Rails / MSTS

**Veřejný pracovní návrh 0.1 · čeština · k diskusi a připomínkám komunity**

## 0. Účel a závaznost

Tento dokument je přenositelná šablona technických, modelovacích, integračních a kvalitativních pravidel pro AI agenty a automatizační nástroje při tvorbě tratí a modelů pro Open Rails a MSTS. Po převzetí si správce konkrétní tratě stanoví rozsah a místní konfiguraci; je konečnou autoritou pro akceptaci. Nadřazená bezpečnostní pravidla nástroje zůstávají platná; při rozporu instrukcí zastav dotčený zásah a vyžádej koordinaci.

Před jakýmkoli zápisem přečti tento dokument, relevantní dokumentaci, existující lokální instrukce a aktuální stav projektu. Neobcházej pravidla kvůli limitu tokenů, času nebo snaze vykázat PASS. Změnu převzatého kontraktu prováděj pouze se souhlasem správce. Při práci mimo projektový kořen zajisti explicitní načtení instrukcí. Historické reporty nejsou novou autorizací.

## 1. Autoritativní prostředí a hranice zápisu

Před kontrolou ověř cílový simulátor (např. Open Rails CZ/SK 3.0, jiná větev OR nebo MSTS), profil tratě a číslo sestavení včetně patche. U parseru dolož načtenou cestu ke knihovnám. Při chybějící nebo jiné verzi eviduj omezení podle § 10. Výsledek jiné větve nebo verze veď zvlášť. Nezaměňuj kompatibilitu formátu za podporu všech funkcí.

Správce vyplní lokální konfiguraci (nepublikuj ji společně s obecnou šablonou). Ověř ji na disku a respektuj případné novější legitimní změny.

| Logický vstup | Úloha |
| --- | --- |
| PROJECT_ROOT | Kořen spravovaného projektu a lokální instrukce |
| ASSET_ROOT | Knihovna zdrojů, nástrojů a registrů |
| WORK_ROOT | Vývoj, staging, jediná úkolová záloha a testy |
| ROUTE_ROOT | Autoritativní instalace konkrétní tratě |
| SIMULATOR_ROOT | Cílový simulátor a jeho knihovny |
| GLOBAL_ROOT | Skutečně načtený GLOBAL |
| GEODATA_ROOT | Referenční geodata a cache |
| EDITOR_ROOT | Cílový editor a jeho verze |

- Archivní, pilotní a testovací kopie nejsou autoritou. Inventarizuj je před použitím; datum modifikace samo o sobě neurčuje správnou verzi.
- Ověř gameRoot, aktivní profil, spouštěcí parametry a fyzickou identitu GLOBAL. Nezaměňuj odkaz a fyzickou kopii.
- Nepřesouvej geodata, neměň GLOBAL ani zdrojový kód editoru jako vedlejší účinek modelovacího úkolu.
- Zachovej existující schválenou kolejovou geometrii, výškové vedení, složené výhybky, interaktivní objekty a geodetické podklady.
- Trakční vedení, GLOBAL a kolejová geometrie se mění pouze v rozsahu konkrétního schváleného úkolu. Před modelováním trakce povinně prověř a přednostně použij existující vhodné schválené modely.
- Nová výstavba, prodlužování tratí, změna GLOBAL nebo modernizace enginu nejsou automatickým pokračováním oprav; vyžadují odpovídající mandát.

### 1.1 Závazné umístění testovacích prostředí a pracovních dat

- Produkční trať zůstává jediným výchozím stavem pro každou práci. Historické kopie mohou sloužit pouze jako read-only reference, nikoli jako výchozí stav pro další pokračování.
- Nové pracovní a testovací artefakty, jedinou úkolovou zálohu a zkušební obnovy ukládej do správcem určeného pracovního prostoru. Vytvářej pouze nezbytný rozsah dat; běžně nepřipravuj úplnou kopii tratě. Pokud je fyzicky oddělená testovací kopie celého prostředí nezbytná, vyžádej zvláštní souhlas, dolož kapacitu a po testu ji odstraň. Nesmí se stát neřízenou stavební větví ani druhou úkolovou zálohou.
- Produkci nepoužívej k destruktivním experimentům. Schválené produkční opravy a nedestruktivní přejímka probíhají nad aktuální produkční autoritou podle § 2, § 9 a § 16.
- Ověř gameRoot, skutečný cílový svazek po vyhodnocení přesměrování, fyzické identity souborů a volnou kapacitu. Při nedostatku místa nebo nejasné identitě zastav dotčený zápis. Nepoužívej jiný disk jako náhradní skladiště.
- Dosavadní chráněné referenční báze a historické podklady lze číst z původních cest. Toto pravidlo nepovoluje jejich plošný přesun ani odstranění.

## 2. Paralelní práce s uživatelem — single writer

Uživatel může současně stavět v TSRE5vc. Agent nesmí jeho práci přepsat.

- Paralelní práce je povolena jen při prokazatelně nepřekrývajících se rozsazích zápisu a ověřených sdílených závislostech. Před zápisem registruj TASK_ID, agenta, vstupní hashe, uzamčené zdroje, Asset ID, WORLD dlaždice, dotčené databáze a závislosti. Jeden zdroj, modelová rodina, generátor či společný produkční soubor smí mít právě jednoho zapisujícího vlastníka. Sdílený TDB/RDB/GLOBAL nepřiděluj dvěma nezávislým zapisujícím agentům ani při rozdílné lokalitě.
- Jeden integrátor koordinuje produkční zápisy. Při předání práce musí další agent načíst čerstvý produkční stav a aktuální registr, nikoli navazovat na zastaralou kopii. Úklid nesmí zasáhnout aktivní úkol, jeho zálohu, zdroje ani nepřímé závislosti.
- Modelování v jediném kanonickém zdroji, renderování, validace a dočasný export mohou probíhat paralelně pouze za těchto podmínek.
- Za běhu TSRE5vc lze zveřejnit nové nekolidující SHAPES/TEXTURES a případně aditivně doplnit REF pouze postupem předem ověřeným a výslovně povoleným vlastníkem pro konkrétní transakci. Ověř nové cesty, zachování existujících položek REF, absenci souběžného zápisu a možnost znovunačtení katalogu. Platí kontroly § 16. Při nesplnění kterékoli podmínky vyčkej na servisní okno.
- Externí zápis do aktivních WORLD, TDB, TIT, RDB, RIT, TRK, lokálního i globálního tsection.dat, terénních souborů a funkčních signalizačních konfigurací je za běhu editoru nebo Open Rails zakázán.
- Před instalací ověř, že mimo editor výslovně povolený podle § 2 ostatní dotčené aplikace a další zapisující agenti nejsou aktivní. Použij jeden společný zámek instalace, preflight hashů a kontrolu změn od pořízení snapshotu. Zámek nenahrazuje ověření procesů a změn na disku.
- Při konfliktu se zastav; neprováděj slepý merge ani přepis uživatelské práce. Přepočítej dotčené výsledky nad aktuálním stavem, ověř společné závislosti a znovu validuj. Nevytvářej další větev zdrojového modelu ani další úkolovou zálohu.
- U změny pouze modelu neměň kolejovou databázi ani konfiguraci signalizace. Změna funkčního traťového objektu je samostatný koordinovaný úkol.

## 3. Single Asset Authority — jeden vlastník geometrie

Každý skutečný objekt nebo logický konstrukční celek má stabilní Asset ID, evidovaný zdroj, vlastníka geometrie, aktivní revizi a evidenci umístění. Jedna aktivní instance příslušného fyzického prvku nesmí být nahrazována vrstvami konkurenčních oprav.

- Rozliš Asset ID (zdrojový typ), Instance ID (konkrétní fyzické umístění), revizi a komponentu. Opakované použití stejné lavičky, okna nebo jiného sdíleného assetu na různých místech je legitimní.
- Každý model má právě jeden kanonický editovatelný zdroj se stabilní cestou; u ručního modelování jde o jediný aktuální soubor `.blend`, u generovaného modelu o jediný generátor a jeho recipe/vstupy. Opravuj tento zdroj přímo v rámci přiděleného úkolu až po pořízení jediné úkolové zálohy. U generovaných modelů není autoritou náhodná ruční úprava exportu.
- Nevytvářej paralelní soubory `_v2`, `_final2`, `_fix`, `_new`, duplicitní generátory ani samostatné zálohy jednotlivých Blender modelů. Revizi eviduj v registru a hashi, ne novým názvem souboru. Existující stabilní názvy s historickou příponou nejsou důvodem k rizikovému přejmenování.
- S/D/K, levé a pravé výhybky, odlišná geometrie, LOD, materiálové a sezónní varianty, animované součásti a potřebné zdrojové či exportní formáty nejsou konkurenční verze, jsou-li evidované a funkčně odlišné.
- Komplexní celek může mít více samostatných meshů a exportů (např. mostovka, opěra, pilíř a zábradlí). Každá komponenta musí mít jednoznačný účel a definované rozhraní.
- LOD, denní/noční varianty, legitimní konstrukční spoje a opakované instance nejsou samy o sobě duplicity. Musí být deklarované a správně používané.
- Používej stabilní názvy odpovídající místní jmenné konvenci, např. `<LOKALITA>_<OBJEKT>_<KOMPONENTA>`. Eviduj skutečné názvy existujících modelů, nepřejmenovávej je plošně bez důvodu.

### 3.1 Povinný postup opravy

1. Reprodukuj vadu a identifikuj zdroj: mesh, materiál, transformace, WORLD instance, LOD, terén, nebo rozhraní se sousední konstrukcí.
2. Najdi existující autoritativní model, jeho zdroj, exporty, revize a všechny dotčené instance. Nezakládej automaticky nový model.
3. Uzamkni existující kanonický zdroj a před prvním zápisem jej zahrň do jediné úkolové zálohy podle § 12. Oprav příčinu v témže souboru, u generovaného assetu v témže generátoru nebo v jeho vstupech. U vady umístění připrav manifest změny transformace bez druhé verze modelu. Registr rozlišuje rozpracovaný zdroj a poslední schválený export; schválený produkční export do autorizované instalace neměň.
4. Z aktuálního kanonického zdroje znovu exportuj do dočasného stagingu; předchozí regenerovatelný testovací export nahraď, nevytvářej řadu jeho verzí. Při změně umístění nebo rozdělení komponent připrav přesně odpovídající změny WORLD instancí. Náhrada aktivní revize podléhá § 16.
5. Ověř, že v aktivní scéně nezůstala stará konkurenční geometrie, překryvy, skryté chyby nebo neplatné reference. Sdílený asset neodstraňuj, pokud jej používá jiná instance.
6. Proveď regresní kontrolu celého dotčeného celku a sousedních rozhraní, nikoliv pouze jednoho opraveného místa.

**Zakázáno:** zakrývání vad dalším meshem, překrývání původních chybných ploch, přidávání modelů typu fix/patch/overlay bez prokázaného konstrukčního důvodu, přímá úprava exportu bez opravy zdroje, násilné mazání všech starých souborů bez kontroly závislostí. Samostatná legitimní komponenta je povolena pouze s evidovaným účelem a odstraněním skutečně nahrazované geometrie.

## 4. Referenční autorita a kvalita

Před modelováním vytvoř referenční dossier: identita objektu, poloha, cílové datum, fotografie z různých stran, ortofoto, půdorys, výšky, skutečné rozměry, materiály, konstrukční detaily a zdroje včetně licence nebo podmínek použití. Agent má podklady aktivně vyhledat, pokud jsou dostupné a přístupné. Uživatel nemá být jediným zdrojem fotografií.

- Preferuj ČÚZK, relevantní projektovou dokumentaci, Správu železnic, městské zdroje, památkové katalogy a ověřené fotografie. Pro stavbu a opravy kolejiště platí pravidlo v následujícím bodě. U ostatních objektů používej OSM jako doplňkový zdroj. Nepoužívej neověřené údaje jako přesná měření.
- Při stavbě a opravách kolejiště kombinuj doložené mapy (např. OSM), ortofoto a dostupné plány. Urči vedení kolejí, větvení, napojení a ukončení. Zobrazení mapy ověř proti atributům, datu a cílovému období; styl čáry není univerzální důkaz stavu koleje. Zrušenou nebo budoucí kolej automaticky nestav. Při rozporu zaznamenej zdroje a nejistotu. Samotná kresba mapy nedokládá provozuschopnost, rychlost ani návěstní vazby.
- Eviduj datum podkladu, souřadnicový systém, výškové datum a omezení přesnosti. Odděl ověřené, odvozené a neznámé údaje. Nepovyšuj kandidátní geografickou transformaci na ověřenou.
- Ověř cílové období (epochu) projektu i konkrétního místa. Nepřimíchávej budoucí přestavby ani historicky neslučitelné prvky.
- Nepoužívej generický model místo dostupné reálné předlohy u důležitých objektů. Nedostupný podklad transparentně označ; nefalšuj přesnost nebo dokončení.
- Dodržuj licenční podmínky fotografií, textur, geodat a cizích assetů. Referenční snímek není automaticky licencovaná textura.

| Třída | Typ objektu | Požadavek |
| --- | --- | --- |
| A — LANDMARK | Výpravní budovy, hlavní mosty, dominanty | Detailní věrná geometrie, proporce a materiály, více referenčních pohledů |
| B — RAILWAY | Nádraží, zastávky, depa, nástupiště, stavědla | Věrnost funkčním a stavebním detailům, vazba na kolejiště |
| C — CORRIDOR | Zástavba a objekty bezprostředně u trati | Ověřený půdorys, výška, silueta, charakteristické fasády |
| D — BACKGROUND | Vzdálená zástavba a kulisy | Přiměřeně zjednodušené modely, správná poloha a měřítko |

Třídy mění požadovaný detail, nikoliv povinnost zabránit kolizím, duplicitám a neplatným exportům.

### 4.1 Objekty, vegetace a terénní textury

- Při doplňování okolí tratě zpracuj traťové objekty, domy a další stavby v dohodnutém koridoru. Měř nejkratší půdorysnou vzdálenost od skutečných os krajních kolejí včetně oblouků a zhlaví. Stavbu protínající hranici posuzuj jako celek a předej ji jedinému vlastníkovi. Šířku koridoru schvaluje správce podle viditelnosti, výkonu a účelu trati.
- Stejná měřítka kvality platí pro nově vkládané i již osazené modely. Nejdříve porovnej stav v trati s podklady, ověř instance i společné zdroje a zachovej správné části. Prokázanou chybu oprav ve stávajícím autoritativním zdroji podle § 3 a § 15 a zkontroluj všechny dotčené výskyty. Zabraň zakrytí chyby druhým objektem. Nejistotu polohy, vzhledu či původu eviduj.
- V blízkosti kolejí používej skutečné místní podklady a reálné fotografické textury s doloženým oprávněním k použití. Přednostně prověř blízké objekty a všechny dobře viditelné dominanty bez ohledu na hranici koridoru. Dolož půdorys, orientaci, viditelnou fasádu, střechu, materiál a osazení v terénu. Uveď, kde jde o snímek konkrétního objektu a kde o odpovídající vzorek materiálu. U vzdálené kontextové zástavby stačí běžné textury při zachování měřítka, siluety a místního rázu podle § 18.
- Po usazení staveb doplň vegetaci ve schváleném koridoru podle ortofota a druhu porostu. Husté lesy vyžadují odpovídající hustotu stromů. Rozliš okraje lesa, remízy, zahrady, sady, solitéry a volné plochy. Na svazích kopců a v údolích smí porost pro přirozenou návaznost pokračovat i za tuto hranici. Rozšíření dolož místním reliéfem a porostem. Kontroluj stávající vegetaci, průjezdný profil včetně korun, rozhled na návěstidla, stavby, cesty a vodu.
- Terénní textury řeš podle ortofotomapy v určené oblasti včetně viditelných ploch za hranicí koridoru. Zachovej správné povrchy. Hranice, členění a barevnost polí, luk, lesů, zahrad i zastavěných ploch odvozuj z místních podkladů. V místech se smíšeným využitím sleduj skutečnou hranici pozemku i uvnitř čtverce terénu. Nezakrývej koleje, vodní plochy, komunikace ani stavby. Ortofoto používej jako referenci v souladu s licencí. Bez podkladu nedoplňuj smyšlené detaily.
- Chodníky a další doložené pěší plochy doplňuj podle rozsahu a potřebného detailu jako vhodný model nebo terénní texturu. Průběh ověř podle OSM a ortofota. Rozlišuj asfalt, kamennou dlažbu, betonové kostky a desky. Obecné označení dlažby samo neurčuje materiál. Odvozené šířky a vzory spár přiznej, neznámé povrchy ponech k ověření. Před nanesením zkontroluj stávající modely a textury. Jednu plochu zobraz jen jednou, včetně míst, kde se liniový a plošný zákres překrývají. Zachovej nástupiště, silnice, koleje, stavby, vodu a výšky terénu. Zkontroluj průchodnost vůči vegetaci, přerušení u křížení a návaznost na hranách dlaždic. V TSRE5vc porovnej pohled před úpravou a po ní zblízka i z odstupu.
- Samotné texturování zachová výškové vzorky, břehy a hladiny. Nezbytné lokální výškové úpravy se řídí § 5. Zkontroluj návaznost přes okraje dlaždic, měřítko, mipmapy, opakování a výkon. V TSRE5vc porovnej původní a výslednou scénu z koleje i z nadhledu a u světelných nebo nočních variant také za tmy. Zaznamenej pokrytí, zdroje, odvozené části a otevřená místa. Produkční zápis podléhá § 16.

### 4.2 Silnice, dálnice a další cesty

- Použij stejný rozsah a způsob měření jako u staveb v § 4.1. V rámci schváleného koridoru zahrň dálnice s nájezdy a sjezdy, silnice I., II. a III. třídy, ulice ve městech a obcích, účelové a polní cesty, křižovatky a kruhové objezdy. Měř od skutečných os také v obloucích a zhlavích. Hraniční napojení eviduj jednou. Rozsah pro chodníky, vegetaci a terénní textury upravuje § 4.1.
- Vedení a propojení převezmi z aktuální OSM. Ověř v ortofotu skutečný průběh, šířku, povrch, jednotlivé jízdní pásy a výškové křížení. Odliš provozované, zrušené a plánované úseky. Při rozporu dolož rozhodnutí nebo ponech místo otevřené. Zachovej existující správnou geometrii bez zdvojení. Směrově dělené komunikace modeluj podle skutečných směrových pásů a místní technologie. Svodidla, odbočovací pruhy, chodníky, směrové sloupky a značení modeluj podle místních podkladů a schváleného detailu. Ověř polohu vůči vozovce a správnou orientaci odrazek.
- U mostů přizpůsob šířku mostovky vozovce a napoj oba konce včetně krajnic, svodidel a nájezdů. Odstraň viditelné schody, mezery a propady. Jen kde je třeba, lokálně dorovnej terén pod vozovkou a vytvoř plynulý násep se svahy. Chraň koleje, volný prostor pod konstrukcí, opěry, vodu a sousední stavby. U podzemních úseků stačí doložené viditelné vstupy, výstupy a návaznosti. Kolidující vegetaci místně přesaď a ověř nové místo. Během výstavby průběžně předkládej skutečné snímky z TSRE5vc včetně pohledu podél vozovky a z kolejí. Změnu rozsahu pásu projednej s vlastníkem.

Při použití fotografických textur oprav perspektivu, zkontroluj orientaci UV, měřítko vzoru, barevné přechody, opakování a viditelné švy. Pro střechy, náspy a mostovky používej podle potřeby vhodné licencované opakované materiály; neskrývej špatnou geometrii texturou.

## 5. Společný prostorový a konstrukční kontrakt

Komplexní celky mají společný souřadnicový a výškový rámec, definované originy, jednotky v metrech, orientaci, transformaci Blender → simulátor a evidované rozhraní komponent. Pro každý export ověř skutečnou konvenci os, měřítko, rotaci a lokální souřadnice WORLD; neodhaduj je.

- Nástupiště odvozuj od skutečné 3D osy kolejí a výšky hlavy kolejnice, ne jen od ortofota. Kontroluj celou délku, oblouky, výhybky, konce, nástupní hrany a navazující přístupy.
- Mosty a podjezdy kontroluj v půdorysu, podélném i příčném řezu. Ověř otvory, světlou výšku, šířku, mostovky, pilíře, opěry a napojení vozovek; žádné konstrukce přes průjezdný prostor.
- U mostů a nadjezdů stanov požadovaný průjezdný a případně trakční profil pro konkrétní místo a cílovou epochu podle doložených podkladů a schválených simulačních tolerancí. Měř svisle k nejnižšímu líci včetně nosníků, říms a příslušenství po celé délce křížení; zahrň obě kolejnice, okraje profilu, sklon, převýšení, oblouky, šikmá křížení, boční zásahy a všechny LOD. Zaznamenej minimum bez zaokrouhlení nahoru, místo, kolej a zdroj geometrie. Samotná výška v ose nestačí. Při nedostatku navrhni opravu konstrukce a napojení; změna nivelety vyžaduje samostatný mandát, kontrolu zhlaví, přejezdů, návěstidel, odvodnění a návazností. Neověřená či nevyhovující místa eviduj jako otevřená a dotčenou jednotku neuvolňuj do produkce. Znovu ověř po změně mostu, koleje nebo terénu. Tento dokument není náhradou skutečných železničních norem.
- Parkoviště a komunikace modeluj podle skutečných hran, ostrůvků, obrub, vjezdů, chodníků a výškových úrovní. Plochy nesmějí vytvářet náhodné překryvy, díry či z-fighting.
- Opěrné zdi, zábradlí, svahy, schodiště, výtahy, přístřešky a podchody sdílejí hranice a výškové body s navazujícími prvky. Neprojektuj každý kus izolovaně.
- Terén měň pouze v nezbytném lokálním rozsahu, s rozdílovou mapou a zálohou. Nesmí sloužit k zakrytí špatného modelu. Neprováděj plošnou regeneraci.
- Interiéry, podzemní prostory a skryté detaily mají rozsah podle zadání; nesmíš je označit za průchodné bez testu.
- Funkční návěstidla, rychlostníky, staničení a zastávky vyžadují samostatnou kontrolu provozní dokumentace, správné koleje, směru a databázových vazeb. Vizuální model není funkční zařízení. Nevymýšlej provozní hodnoty.

## 6. Doporučená organizace modelových dat

Nezakládej další plnou kopii projektu. Nejprve proveď read-only inventuru existujících zdrojů a nástrojů; využij je nebo na ně odkaž. Následující struktura je pouze příklad, nikoli povinný název složek. Neprováděj plošnou migraci bez schválení.

```text
<PROJECT_ROOT>/
  AGENTS.md
  assets/
    contracts/       # schémata, tolerance, rozhraní
    references/      # dossier, metadata a odkazy
    registry/        # assety, instance, závislosti a revize
    library/         # sdílené komponenty a materiály
    sources/         # autoritativní zdroje nebo odkazy
    generators/      # parametrické nástroje
    validators/      # geometrické a integrační kontroly
    exporters/       # export, instalace, rollback
    staging/         # dočasné exporty a testovací data
    evidence/        # měření, testy a kontrolní rendery
    releases/        # manifesty a transakční evidence
    docs/            # dokumentace
```

Centrální registry a kontrakty mají přednost před novými ad hoc skripty. Existující funkční nástroje nereimplementuj bez auditu. Každý nový nástroj má dokumentované vstupy, výstupy, testy, omezení a bezpečný režim dry-run, kde je relevantní.

### 6.1 Minimální evidence assetu

Registry musí umožnit dohledat alespoň: `asset_id`, `component_id`, `instance_id`, `parent_id`, `quality_class`, `source_path`, `source_hash`, `generator_version`, `active_revision`, `references`, `target_epoch`, `confidence`, `coordinate_frame`, `placement_transform`, `world_tile`, `world_uid`, `export_paths`, `export_hashes`, `dependencies`, `interface_ids`, `validation_results`, `known_issues`, `release_status`.

Pole, která se na objekt nevztahují, označ N/A s důvodem; neznámá pole označ UNKNOWN. UID posuzuj v kontextu dlaždice. Registry nesmí být falešným důkazem fyzické existence: ověřuj jej proti skutečným souborům.

### 6.2 Hierarchie velkých celků

Velké stanice a jiné komplexní celky rozděl na koordinované komponenty: ARCHITECTURE, PLATFORMS, BRIDGES, PUBLIC_SPACE, RETAINING_WALLS, ACCESS_SYSTEM, TERMINAL, RAILWAY_EQUIPMENT a okolní zástavbu dle potřeby. Master manifest sdružuje zdroje a jejich rozhraní; nemusí být jeden obří mesh. Oprava jedné komponenty nesmí vytvořit druhou paralelní verzi celé stanice.

## 7. Povinné geometrické a datové validátory

Před instalací proveď kontroly podle typu assetu. Kde validator dosud neexistuje, použij reprodukovatelné měření, test nebo přiznej NOT TESTED. Pouhá existence souboru, bounding box nebo úspěšný export nestačí.

| Gate | Minimální kontrola |
| --- | --- |
| TRACK_CLEARANCE | 3D průjezdný profil vůči TDB a skutečným kolejím, včetně oblouků a změn výšky |
| MESH_INTERSECTION | Nepovolené průniky meshů a konstrukcí |
| DUPLICATE_GEOMETRY | Stejné či téměř stejné fyzické prvky, staré a nové revize, duplicitní WORLD instance |
| SURFACE_OVERLAP | Nežádoucí překrytí, z-fighting, nesouvislé povrchy |
| SUPPORT_CONTACT | Plovoucí nebo nepřiměřeně zanořené objekty, kontakt s terénem či nosnou konstrukcí |
| BOUNDARY_CONTINUITY | Mezery, schody, nesouvislé hrany a rozhraní mezi komponentami |
| BRIDGE_CLEARANCE | Světlé profily a skutečná návaznost podjezdů, silnic a kolejí |
| REFERENCE_GEOMETRY | Rozměry, půdorysy, proporce a orientace proti podkladům |
| COORDINATE_INTEGRITY | Jednotky, osy, lokální originy, WORLD tile a transformace |
| MESH_HEALTH | Nechtěné degenerované plochy, normály, topologie, materiály, UV; otevřené plochy dle účelu nejsou automaticky vadné |
| EXPORT_PARITY | Shoda zdroje a skutečného exportu včetně LOD, textur a transformací |
| LEGACY_ASSET_DETECTION | Neaktivované nebo zapomenuté starší revize a závislosti |
| ROUTE_INTEGRITY | Nezměněné chráněné soubory a konzistence dotčených databázových vazeb |

- Používej skutečnou transformovanou geometrii; pro složité kolize nestačí AABB. Rozliš kandidátní detekci a přesné ověření.
- Povolené konstrukční průniky, kontakty a průchody musí mít dokumentované rozhraní; whitelist nesmí maskovat závady. Nezvyšuj tolerance, abys získal PASS.
- Tolerance odvozuj od doloženého profilu, přesnosti geodat, typu konstrukce a požadavků simulátoru; eviduj jednotky, zdroj, nejistotu a důvod. Bez podkladů označ limit jako neověřený, nikoliv oficiální.
- Kritická kolize s kolejí, překrytí kolejnic nástupištěm, neprůjezdný most, ztracené databázové definice nebo destruktivní zápis blokují nasazení dotčeného kandidáta.
- U nové validace přidej pozitivní a negativní testy, včetně úmyslně vložené vady. Validator musí prokazatelně selhat na chybném vstupu.

## 8. Povinná vizuální a referenční validace

Agent samostatně vyhledává a dokumentuje vady. Uživatel není povinen pořizovat desítky screenshotů ani jednotlivě vysvětlovat vady zjevné při běžné kontrole.

- Připrav reprodukovatelné kontrolní kamery podle velikosti a rizik objektu: čelní a boční pohledy, pohled shora proti ortofotu, pohled z kabiny v obou směrech, detail rozhraní, podjezd z úrovně vozovky, podélné a příčné řezy, pohled cestujícího a případně LOD přechody.
- U komplexních celků rozlož kamery systematicky po celé délce, především v rizikových místech a na koncích konstrukcí. Nepoužívej pouze výhodné perspektivy.
- Porovnej referenční snímek a render ze srovnatelné pozice, směru, měřítka a výšky. Eviduj odchylky, omezení a jejich opravu. Pokud srovnatelný snímek neexistuje, přiznej omezení.
- Ověř nejen Blender scénu, ale také finální export v kontextu skutečných okolních objektů, terénu a kolejové geometrie v TSRE5vc; podle rozsahu také cílový simulátor.
- Po opravě znovu spusť relevantní sadu kamer a kontrol celého dotčeného celku. Nestačí doložit jednu opravenou část.
- Pokud agent neumí sám prohlédnout render nebo runtime výstup, nesmí deklarovat vizuální PASS. Ulož důkazy a označ NOT TESTED nebo BLOCKED s konkrétním důvodem.

Při modelování posuď a podle rozsahu ověř vzhled objektu ve dne i v noci. Světelné nápisy a displeje mají mít odpovídající noční materiál nebo texturu. U dynamických informačních tabulí a hodin preferuj nativní funkce cílové verze simulátoru; ověř přiřazení koleje, směr, čitelnost, simulační čas, příjezdy, odjezdy a zpoždění. Statický vzor odliš od skutečných provozních dat.

### 8.1 Praktické poznámky pro cílový simulátor

- Při osazování nástupiště ověř výšku vůči temeni obou kolejnic a odstup hrany také uvnitř oblouku a v přechodnici. Při porovnání pevné a dynamické koleje sleduj profil, návaznost pražců, měřítko textur a přepínání detailu (LOD). Zkontroluj stejný pohled v editoru a při povolené jízdě v cílové verzi s uvedeným nastavením převýšení.
- Při opravách kontroluj dvojici S/SD, cesty k texturám, průhlednost, noční a sezónní varianty a viditelnost při změně vzdálenosti. Při chybě načtení zkontroluj i soulad WORLD s traťovou databází a skutečně načteným GLOBAL. Do protokolu přidej verzi tratě, místo, směr, podmínky, postup opakování a příslušnou část logu. Načtení parserem, kontrolu v TSRE5vc a průjezd v cílovém simulátoru vykazuj samostatně.
- Komunitní dokumentace a [MSTS fórum](https://forum.msts.cz/) mohou sloužit jako inspirace. U převzatého postupu zaznamenej odkaz, datum a variantu simulátoru. Před použitím cizích dat ověř licenci podle § 4.

## 9. Staging, nasazení a rollback

1. Proveď inventuru a baseline: dotčené soubory, závislosti, jejich SHA-256, runtime cesty a známé vady.
2. Před prvním zápisem založ jedinou úkolovou zálohu (§ 12); zdroje upravuj na kanonických cestách. Připrav pouze nezbytné dočasné exporty a manifest změn mimo aktivní trať. Pro velké celky použij koordinované komponenty a release jednotky pod stejným TASK_ID, bez dalších záloh.
3. Validuj kandidáta na izolovaném stagingu nebo bezpečné testovací kopii, pokud je nutná. Testovací objekty nesmějí zůstat v hlavní trati.
4. Ověř aktuální hashe a absenci konkurenčního zápisu. Před prvním přepisem každého dalšího dotčeného souboru doplň jeho původní obsah do téže úkolové zálohy, včetně evidence nových souborů a plánovaných odstranění. Nepřepisuj v záloze již uloženou výchozí verzi.
5. Nasaď pouze schválený rozsah; při chybě zastav a použij konzistentní rollback. Po instalaci ověř všechny výsledné hashe a nezměněné chráněné oblasti.
6. Ověř opakované načtení, a pokud se měnila editovatelná databáze, také uložení a restart. Rollback nesmí přepsat pozdější legitimní změny uživatele; při neshodě hashů zastav.

Nepoužívej slepý rebuild TDB, plošné přečíslování uzlů, návrat starého GLOBAL nebo přepis celé trati. Při kolejovém zásahu povinně kontroluj dostupnost sekcí a cest, WORLD/TDB/TIT vazby, dynamické ID vůči GLOBAL hranici, DKW a zachování geometrie a interaktivních položek.

## 10. Kvalitativní stavy a akceptace

Životní cyklus: `REFERENCE → BLOCKOUT → GEOMETRY → VISUAL → INTEGRATED → ACCEPTED`. Žádný krok nepřeskakuj pouhým tvrzením. U rozpracovaných modelů eviduj nejvyšší skutečně dosažený stav.

| Gate | Podmínka PASS |
| --- | --- |
| SOURCE | Autoritativní reprodukovatelný zdroj, evidence revize a závislostí |
| REFERENCE | Doložená shoda požadovaných vlastností s odpovídajícími podklady |
| GEOMETRY | Provedené relevantní geometrické testy bez blokujících vad |
| VISUAL | Skutečně prohlédnuté referenční a kontrolní pohledy v potřebném rozsahu |
| EXPORT | Ověřený skutečný kompatibilní export, materiály, textury a LOD |
| TSRE RUNTIME | Skutečné načtení a kontrola dotčených instancí v editoru |
| OPEN RAILS / MSTS | Skutečný test požadovaného chování v simulátoru; parser PASS není provozní PASS |
| USER ACCEPTANCE | Výslovné potvrzení uživatele v požadovaném rozsahu |

Výsledky mají hodnoty `PASS`, `FAIL`, `BLOCKED`, `NOT TESTED`, `N/A` (pouze s důvodem). Rozsah povinných gates stanov předem podle typu úkolu; neprovedený povinný test nesmí být zpětně překlasifikován na N/A jen kvůli uzavření úkolu. Každý výsledek má identifikaci testu, verzi vstupu, očekávání, skutečný výsledek, důkaz a rozsah. Finální `GREEN / ACCEPTED` vyžaduje všechny povinné gates PASS a vyřešené blokující vady. Částečný PASS označ přesným rozsahem. Nezaměňuj interní test, parser, screenshot a skutečný provozní test. Nepřepisuj test tak, aby zakryl závadu.

## 11. Regresní evidence a typické symptomy

Historické záznamy popisují tehdejší stav, nikoli nutně aktuální vady. Ověř živý stav v posledním schváleném reportu, registru a produkci. Uzavřené vady znovu neotvírej bez důkazu regrese; neuzavřené neprohlašuj za GREEN bez evidence.

Příklady symptomů k zařazení do regresních zkoušek:



- Nástupiště zasahující přes kolejnice.
- Mezery u opěrných zdí a zábradlí, nesouvislé plochy komunikací a odchylky proti referenci.
- Podjezdy: podezřelé průniky konstrukčních a komunikačních ploch; vyžadují kontrolu v řezech a z úrovně vozovky.
- Podezření na vrstvené opravy a konkurenční geometrii; konkrétní příčinu musí prokázat inventura zdrojových meshů, exportů a WORLD instancí.

Tyto symptomy jsou vstupy do regresních testů, nikoli automatická diagnóza všech příčin. Nevytvářej další překryvné opravy. Zachovej správné části existujících modelů a prověř celý konstrukční celek.

## 12. Správa dat, zdrojů a disku — ONE TASK / ONE BACKUP

### 12.1 Jedna úkolová záloha

- Každý implementační, stavební, modelovací, integrační, opravný nebo destruktivní úklidový úkol má jedno stabilní TASK_ID a právě jednu obnovitelnou rozdílovou úkolovou zálohu v určeném prostoru. Čistě read-only inventura nebo audit bez změn zálohu nevytváří. Nejde o náhradu pravidelných nezávislých záloh projektu nebo verzovacího systému.
- Záloha je jeden logický balík (adresář nebo archiv s manifestem), nikoli úplná kopie tratě. Obsahuje přesné původní bajty všech souborů, které budou přepsány, přesunuty nebo odstraněny, jejich fyzické identity, cesty a SHA-256, a seznam nově vytvořených souborů pro případ rollbacku. Zahrnuje podle rozsahu také Blender zdroje, generátory, textury a registry. Každý původní soubor zachyť právě jednou před prvním zásahem.
- Po dobu úkolu do stejného balíku doplňuj nově dotčené cesty; spoléhej na jeden ověřený výchozí stav. Dílčí dávky, opakované opravy, restarty agenta nebo validační cykly nezakládají další zálohy. Journal eviduje dokončené dávky. Pokud nelze izolovanou dávku bezpečně vrátit z této zálohy a doložených změn, zastav, zmenši dávku nebo koordinuj návrat celého úkolu.
- Před zápisem ověř úplnost balíku pro zamýšlený rozsah, čitelnost, hashe, kapacitu a proveditelnost obnovy. Pro test obnovy používej jen nezbytné dočasné soubory, které po ověření odstraň; nejsou další uchovávanou zálohou.
- Pokud se objeví souběžná změna vlastníka nebo jiného agenta mimo evidovaný rozsah, zastav dotčenou práci; neaktualizuj výchozí zálohu tak, aby zakryla konflikt.

### 12.2 Automatický úklid po schválení

- Jedinou úkolovou zálohu chraň až do výslovného **konečného schválení celého úkolu vlastníkem** a splnění požadovaných gates. Souhlas s instalací, dílčí PASS, uložení v editoru nebo částečná přejímka nejsou konečným schválením.
- Po konečném schválení ověř stav produkce a zdrojové autority, úplnost evidence a absenci závislosti otevřené práce na úkolové záloze. Poté, pokud správce výslovně přijal retenční politiku smazání úkolové zálohy, ji odstraň spolu s nadbytečnými dočasnými exporty, pracovními soubory a testovacími kopiemi tohoto úkolu. Bez takové politiky vyžádej souhlas s odstraněním. Neodstraňuj nezávislé zálohy projektu. Zaznamenej cestu, hash manifestu, rozsah smazání a skutečně uvolněné místo.
- Pokud chybí povinný test, stav je PARTIAL/BLOCKED/NOT TESTED nebo je požadován návrat, záloha zůstává chráněna. Po řádně schváleném rollbacku ji lze odstranit po ověření návratu a uzavření úkolu podle schválené retenční politiky. Nepřidávej další trvalou zálohu jako náhradu odstraněné.
- Po smazání zálohy již není garantována obnova historických bajtů daného úkolu. Uchovej kompaktní manifest, schválení, journal, výsledky testů, reference a evidenci známých vad; nejde o další kopii zdrojů.
- Toto pravidlo se nevztahuje zpětně na dosavadní chráněné obnovovací báze projektu, unikátní data ani zálohy jiných otevřených úkolů. Jejich vyřazení vyžaduje samostatnou inventuru, důkaz náhrady a schválení vlastníkem.

### 12.3 Ochrana zdrojů a retence

- Jeden autoritativní zdroj, jedna aktuální revize sady produkčních exportů, jedna aktivní trať. Nezakládej trvalé pracovní kopie ani kompletní databáze pro každého agenta.
- Dočasné artefakty mají účel, TASK_ID, vlastníka, datum a podmínku ukončení. Po dokončení zachovej jen potřebnou evidenci a prokazatelně potřebná data.
- Nikdy nemaž kanonické zdroje, legitimní varianty, originální reference, licence, unikátní podklady, produkční soubory ani chráněné zálohy bez příslušného mandátu. U souborů s nejasnou autoritou či závislostmi zachovej stav a dolož blocker. Nepřesouvej data plošně pouze kvůli úklidu.

## 13. Povinný závěrečný report

Každý implementační úkol ukonči dokumentací ve schváleném jazyce s těmito údaji:

- zadání, scope, cílový epoch a skutečný vstupní stav;
- identifikované vady, jejich příčiny a evidence;
- seznam změněných, nových a bezpečně nahrazených souborů/instancí, identifikátory assetů a revize;
- porovnání před/po, referenční snímky, výsledky měření, kontrolní rendery a testy;
- manifest SHA-256 a stav chráněných souborů;
- umístění zálohy, způsob nasazení a rollback;
- PASS/FAIL/BLOCKED/NOT TESTED/N/A po jednotlivých gates;
- nevyřešené vady, předpoklady, omezení, případné nutné rozhodnutí uživatele a doporučený další krok;
- stav jediné úkolové zálohy (ACTIVE, RETAINED, CLEANUP_DONE), potvrzení vlastníka, seznam odstraněných nadbytečných artefaktů a skutečně uvolněné místo;
- informace, zda zůstaly zastaralé nebo nepotřebné soubory a proč je nelze odstranit.

Nezahlcuj uživatele opakovaným vyžadováním snímků nebo potvrzení dílčích kroků, které můžeš bezpečně provést samostatně. Pokračuj autonomně na nezávislých částech, pokud je jiná část blokována. Nikdy si nevymýšlej dokončené kontroly, reference ani skutečné výsledky.

## 14. STOP podmínky

Zastav dotčený zápis či nasazení při nejasné autoritě souboru, konfliktu zapisujících procesů, změně baseline hashů, chybějící záloze, kritické kolizi, neznámém významu databázových referencí, nepovoleném zásahu do kolejové geometrie/GLOBAL/terénu nebo neověřeném rollbacku. Zdokumentuj přesný blocker; nezávislé bezpečné práce mohou pokračovat.

**Základní princip: opravuj příčinu v jediném autoritativním zdroji, zachovej práci uživatele, ověřuj celý celek a nikdy nezaměňuj úspěšné načtení za dokončený model.**

## 15. Zdrojová autorita a kontrola revizí — ONE MODEL / ONE SOURCE

Každý asset nebo samostatný konstrukční celek má v Asset Registry stabilní ID a právě jeden aktuální kanonický editovatelný zdroj. U generovaného modelu tvoří autoritu generátor, recipe, parametry, podklady a jejich hashe. Aktivní exporty a WORLD instance patří do stejné evidence. Revize je stav v registru a kontrolní součet, nikoli další trvalý soubor.

Před změnou dohledá agent stav autority, závislosti, poslední validaci a otevřené závady. Je-li původ nejasný, použije UNKNOWN a data zachová; chybí-li zdroj, uvede SOURCE_MISSING. Import simulátorového meshe do Blenderu označí jako odvozenou rekonstrukci, ne jako původní zdroj. Nový model vytvářej pouze tehdy, pokud byla prokazatelně vyloučena vhodná existující rodina či komponenta.

### Životní cyklus revize

1. **AUTHORITATIVE.** Ověř aktuální kanonický zdroj, produkční exporty a závislosti. Uzamkni příslušný asset/generátor a zaregistruj TASK_ID.
2. **IN_PROGRESS.** Před prvním přepisem ulož původní zdroj do jediné úkolové zálohy. Model opravuj ve stejném `.blend` na stejné cestě, generátor v témže kanonickém zdroji. Registr zaznamená rozpracovaný stav a poslední schválený export.
3. **VALIDATION.** Z aktuálního zdroje vytvoř dočasný export. Ověř všechny relevantní LOD, závislosti, transformace, skutečnou geometrii komponent a jejich návaznosti. Změna vstupu zneplatňuje závislé kontroly. Opakované opravy vždy prováděj v témže zdroji.
4. **RELEASE.** Po autorizované produkční instalaci, opakovaném načtení, povinných testech a konečné akceptaci vlastníkem aktualizuj hash a stav autoritativní revize v registru. Není nutné přesouvat ani přejmenovávat zdroj.
5. **ROLLBACK / CLEANUP.** Při vadě zachovej jediný ověřený úkolový rollback podle § 12 a § 16. Po schváleném uzavření úkolu proveď úklid podle § 12.2. Neuchovávej druhou finální revizi.

### Blender a generátory

- V aktivní modelové knihovně udržuj jeden soubor `.blend` na samostatně editovatelný model či komponentu. U již existujícího zdroje nepoužívej „Save As“ k zakládání dalších trvalých verzí. Modulární celek může využívat různé samostatné modely a sdílené knihovny, nikoli konkurenční kopie téhož modelu.
- Nevytvářej samostatné automatické či ruční zálohy `.blend1`, `.blend2`, `.bak` ani záložní varianty generátorů. Zabraň jejich vzniku bezpečným nastavením konkrétního modelovacího běhu, pokud to nástroj umožňuje. Neměň globální uživatelské nastavení Blenderu bez souhlasu; nevyhnutelné dočasné automatické kopie eviduj a odstraň po ověření uložení a jediné úkolové zálohy, nikdy je neudržuj jako další revize.
- Legitimní konstrukční části, LOD, S/D/K, sezónní a denní/noční textury, závislé knihovny a potřebné exporty zůstávají zachovány. Renderer si může vybírat vhodný LOD, ale agent musí dodat odpovídající optimalizovanou geometrii a textury. Nezaměňuj snížení grafického nastavení za automatickou redukci geometrie bez ověření.
- Před vyřazením starých variant z dřívějšího vývoje ověř přijatou náhradu, její editovatelnost, reprodukovatelnost, všechny instance, textury, licence a nepřímé závislosti. Pouhý název, stáří nebo shodný mesh nestačí. Historické autoritativní či unikátní zdroje se neodstraňují bez samostatného schválení.
- Export z Blenderu ověř v dočasném stagingu včetně přesného kódování a dvojice S/SD. Skutečné načtení knihovnou cílového simulátoru eviduj odděleně od geometrické a provozní akceptace. Vady opravuj u zdroje nebo v exportéru, nikoli přidáváním překryvných modelů.

Trvale eviduj Asset ID, kanonickou cestu, aktuální hash, recipe, verzi a vstupy generátoru, exporty, textury, původ a licence, skutečné WORLD instance, validační důkazy a otevřené vady. Historii uchovávej v kompaktních záznamech, ne v posloupnosti úplných Blenderů a exportů.

## 16. Transakční vydání a provozní zkouška

Každá instalace používá manifest evidovaný v registru assetů. Obsahuje přesné SHA‑256, vazbu Blender → S/SD → WORLD/REF → závislosti, dopady na další instance, blokace, schválení a plán rollbacku. Za čerstvý lze považovat pouze receipt navázaný na konkrétní vstupy, profil a verzi validátoru.

Povinné jsou geometrické kontroly podle typu prvku, kontrola okolních stavebních a kolejových vazeb, srovnání s použitelnými referencemi, vizuální kontrola a ověření exportu. Blender, TSRE5 / TSRE5vc, cílový simulátor a vlastnická akceptace mají samostatné důkazy. Žádné dílčí schválení nesmí rozšířit povolený rozsah automaticky.

### Servisní okno, výměna a rollback

Vlastník rozhoduje ANO/NE zvlášť pro instalaci, finální akceptaci, rollback a obnovu. Před rozhodnutím agent uvede operaci, release jednotku, ID transakce a přesný SHA-256 registrovaného manifestu. Bez výslovného ANO k předloženému rozsahu zastaví zápis. Při změně manifestu vyžádá nové rozhodnutí. Integrátor zaznamená skutečné rozhodnutí do žádosti daného servisního okna. Dodrž také místní bezpečnostní a autorizační pravidla.

Produkční zápisy vyžadují autorizaci konkrétního vydání a koordinované servisní okno. Jedinou výjimkou z požadavku servisního okna je výslovně povolený a ověřený aditivní postup podle § 2. Náhrada existujících produkčních modelů či textur a každý zápis WORLD nebo terénu vyžadují obojí. Bez samostatného pokynu vlastníka je zakázáno spouštět Open Rails i měnit Trainset. Proti souběhu se ověřují procesy TSRE5vc/Open Rails, další zapisující práce, společný zámek, hashe, fyzické identity a disková kapacita. Nezměněná WORLD identita a stabilní název exportu jsou standardem náhrady. Jediná úkolová záloha podle § 12 zachycuje každý dotčený soubor před prvním přepisem; samostatný snapshot pro každou instalační transakci nevytvářej. Trvalý journal spojuje výměny souborů, jejich ověření a stav v registru.

Částečná aplikace nesmí být označena jako schválené aktivní vydání. Recovery lze bezpečně opakovat. Pozdější legitimní souborová změna zastaví automatický rollback před jejím přepsáním. Po skutečném přijetí produkční revize koordinovaně aktualizuj registr kanonického zdroje. Jedinou úkolovou zálohu chraň do konečného schválení a poté s ní nalož podle § 12.2. Unikátní data chraň trvale.

### Disk a dočasná prostředí

Destruktivní diagnostika a testy ukládání používají minimální fyzicky oddělená testovací data podle § 1.1; úplná kopie není standardní pracovní postup. Produkční přejímka má autorizované servisní okno. U testů eviduj účel, rozsah, dobu potřebnosti a podmínku bezpečného ukončení. Historické zdroje, chráněné reference a zálohy mimo uzavřený úkol vyžadují samostatné schválení; běžný úklid jediné zálohy uzavřeného úkolu se řídí § 12.2.

## 17. Parametrické modely a oprava závad

Pro odpovídající konstrukce použij existující ověřené generátory, jsou-li dostupné. Zvláštní architektonický detail může mít vlastní editovatelnou komponentu. Udržuj společný souřadnicový rámec a rozhraní. Autoritu parametrické komponenty tvoří recipe, konkrétní verze generátoru, reference a jejich otisky. Při ruční změně zjisti původ odchylky před regenerací.

Každý kandidát prochází cyklem podklady → zdroj → sestavení → validace → oprava u zdroje → regrese → vydání. Kontroluj celý rozsah a každý LOD. Změna vstupu zneplatňuje závislé výsledky. Ukládej společné pohledy před opravou a po ní, výsledek nativního parseru a samostatný výsledek skutečné jízdy. U demonstračních rozměrů eviduj jejich účel a místní použitelnost. Rozhraní, jehož toleranci nebo skutečný stav neznáme, zůstává otevřené.

Samostatnou odpovědnost má technická způsobilost ve stagingu, věrnost reálnému místu a produkční akceptace. Každý automatický pilot má vymezená místa, podporované operace a předpoklady. Ověř jejich skutečný rozsah před použitím na jiné stanici. Návrat originálního bajtového obsahu prokazuj kontrolními součty. Historické zdroje mimo aktuální úkol lze vyřadit pouze podle zvláštního vlastníkem schváleného retenčního rozhodnutí; záloha právě uzavřeného úkolu se řídí § 12.2.

## 18. Standard modelování a přidělování práce

Kritéria níže slouží k přejímce modelů v simulátoru. Provozní rozměry a skutečné světlé profily se přebírají z doložených podkladů konkrétního místa.

| Oblast | Co musí modelář předat | Jak se přebírá |
|---|---|---|
| A · Dominanta a významná železniční stavba | Doložený půdorys, výškové kóty, charakteristická členění a materiály, alespoň dvě odlišné fotografické strany nebo zaměření zakrytých stran | Tabulka rozdílů v metrech pro půdorys, výšku, otvory a siluetu; předem uvést přesnost zdroje. Překročení deklarované nejistoty vyžaduje opravu nebo otevřený nález. Kamera v obou směrech od koleje a detail rozhraní |
| B · Nástupiště, přístupy a technické objekty | Skutečná 3D osa koleje, doložená strana, výška a průběh hrany; spojitá konstrukce v každém LOD | Kontrola průjezdného profilu z nativních trojúhelníků po celé délce včetně konců, oblouků a změn sklonu. Nula nedoložených průniků. Každý kontakt má vlastní toleranci a zdroj. |
| C · Zástavba viditelná od trati | Půdorys, výška nebo zaznamenaný odhad, tvar střechy, hlavní viditelná fasáda. Registrovat mapové ID, metodu a skutečně viditelnou stranu | Oba směry od koleje a nadhled. Započítat také viditelné objekty protínající hranici pásu. Zaznamenat chybu siluety; odhadnuté otvory uvést výslovně |
| D · Vzdálená zástavba | Poloha, rozumné měřítko, typ střechy a příslušnost k obci | Kontrola siluety při obvyklé vzdálenosti z tratě; využít sdílený typ. Individuální okna vyžadovat jen tehdy, mají-li v kontrolním pohledu rozlišitelný význam |
| Fotografické materiály | Autor, licence, datum nebo neznámá epocha, zdrojový výřez, měřítko opakování, barva a orientace | Zkontrolovat všechny odkazy, UV a mipmapy až do 1 × 1. Snímek v úrovni očí a šikmý pohled při přechodu vzdáleností. Doložit čitelnost jména stanice a absenci viditelných švů. Specifické materiály oddělit od regionálních sdílených vzorků |
| Vegetace | Typ porostu, obrys z ortofota, opakovatelný výběr variant a orientací, seznam instancí | Nula zasahujících korun v předepsaném profilu; sledovat viditelnost návěstidla z obou příjezdů, pokud je součástí výřezu. Rozlišit sad, lesní okraj, skupinu, solitér a podrost podle podkladu. Shodné transformace každé prověřit |
| Terén a konstrukce | Přiřazení povrchu k patchi, rozsah UV a mapový zdroj. Změny výšek samostatně po vzorcích s rozdílovou mapou | Nula děr, z-fightingu, přerušených pěších návazností nebo nezdůvodněných výškových změn. Prověřit přechody ze všech přilehlých dlaždic. Nádražní model určuje místní napojení terénu |
| LOD a výkon | Hranice každého S/SD, počty trojúhelníků po LOD, bajty, materiály, doby načtení a pracovní paměť | Obálka zahrnuje všechny vrcholy, každá úroveň má stejný počátek a kompatibilní siluetu. Změnu dělení porovnat nad stejnou geometrií ze stejných kamer. Přínos reprodukovat při opakovaném měření před změnou výchozího exportu. Pokles vizuální kvality blokuje optimalizaci |

**Přesná rekonstrukce** vyžaduje důkaz pro konkrétní měřený znak, jeho hodnotu a epochu. **Odvozená rekonstrukce** uvádí metodu, například půdorys a výšku DSM, a výslednou nejistotu. **Kontextová stavba** uvádí použitý typ, podklad pro velikost a důvod úrovně detailu. Klasifikace se vztahuje i na jednotlivé části téže budovy.

### 18.1 Předání a souběžná práce
Každé implementační zadání uvádí potřebné nástroje, rozsah a očekávaný výsledek; nastavení agenta zvol podle složitosti. Každý přidělený balík dostane jeden záznam s ID, vlastníkem, revizí vstupu, rozsahem uzlů a dlaždic, očekávanými Asset ID, sdílenými závislostmi, sousedy, termínem předání a stavem. Před převzetím ověřit, že aktivní vlastník stejného zdroje, komponenty ani instance neexistuje. Integrátor zveřejní přidělení v jednom společném přehledu. Převod odpovědnosti vyžaduje uvolnění původním vlastníkem a zaznamenání zbývající práce.

Modelář upravuje pouze přidělený kanonický zdroj pod zámkem a po pořízení jediné úkolové zálohy. Staging obsahuje pouze dočasné exporty a testovací data, ne další editovatelnou verzi. Správce sdílené rodiny jako jediný mění její generátor, přijímá návrhy ostatních a spouští regresi závislých variant. Sousedé si předají identifikátory a souřadnice společného rozhraní. Kontrolor čte hotový export a opakuje kamery a geometrické kontroly. Jeden integrátor skládá výsledné WORLD a terénní dlaždice, ověřuje konflikty UID, hashe, journal a rollback. Tyto role lze obsadit různými agenty.

Jednotkou akceptace je schválený manifest se skutečným WORLD umístěním, veškerými sdílenými závislostmi a vstupním hashem. Každý kandidát uvádí zvlášť technickou kontrolu, věrnost, pokrytí, výkon, provozní zkoušku a souhlas vlastníka. Změna po přejímce ruší platnost závislých výsledků. Sledují se také neotestované směry, neidentifikované textury a položky bez podkladů.

## 19. Přenositelnost ověřených postupů

Úspěch na pilotním místě není důkazem funkčnosti na celé síti. Před použitím na jiném místě ověř vstupy, místní geometrii, kompatibilitu modelů, LOD a skutečný rozsah automatizace. Opakuj relevantní testy a eviduj výsledek pro nové místo.

## 20. Autonomní stavba a opravy kolejí

Tato pravidla doplňují § 0–19 pro stavební agenty. Rozsah zápisu, původní ochrany, mandát správce, podmínky zastavení a samostatná přejímka vydání zůstávají v platnosti.

1. **QUALITY FIRST POLICY**. Upřednostni kvalitu, přesnost a úplnost před časem práce. Před zápisem zachyť skutečný pracovní stav včetně ručních změn. Odděl referenci, vývoj, diagnostiku a vydání. Nejprve změř příčinu vady, potom ověř postup na reprezentativním pilotu a pokračuj po vratných dávkách. Eviduj nevyřešená místa i důvod jejich vyřazení.
2. **HYBRID TRACK CONSTRUCTION POLICY**. Inventarizuj vlastní i GLOBAL definice a dostupné modely, závislosti a připojovací body. Pro přímé úseky, pravidelné oblouky, výhybky a spojky vybírej přednostně ověřené existující díly. Atypické oblouky, vyrovnání a nepravidelná napojení řeš účelně Dyntrackem nebo FLEXTRACK. Porovnej varianty při zachování polohy, tečen, metráže, nivelety a editovatelnosti. Nepoužívej procentní kvótu. Počet i délku dolož odděleně a popiš započtení větví složených dílů.
3. **JUNCTION GEOMETRY POLICY**. Navrhuj celé zhlaví včetně sousedních kolejí. Ověř typ a orientaci výhybek, úhly, všechny vstupy a výstupy, spojky, DKW, křížení a průjezdný profil. U samostatných uzlů ověř potřebný mezilehlý díl podle konkrétního editoru a kolejové knihovny; nepoužívej univerzální nedoloženou délku. Vnitřní vazby jedné konstrukce dolož zvlášť. Nevytvářej fiktivní spojení pro dosažitelnost.
4. **STATION COMPLETENESS POLICY**. Pro každou stanici porovnej datované mapy a ortofoto, ZABAGED, OSM, RINF, plány, fotografie a dostupné provozní podklady. Eviduj stav a funkci každé doložené koleje, včetně manipulačních, nákladových, odstavných, vleček v rozsahu mandátu, dep, přístupů k točnám, spojek a zakončení. Rozlišuj chybějící kolej, chybějící položku, chybějící model, přesah území a neověřenou funkci. Nejisté historické koleje nedomýšlej.
5. **RAIL GEOMETRY VALIDATION**. Vedle grafu ověř skutečné polohy temen a kontaktů v transformované geometrii použitých modelů a vykreslované dynamické koleje. Rozliš lože, temena a obálku vozidla. Prověř řádná a nepovolená křížení, souběhy, krátké díly, protisměrné oblouky a směrové i výškové zlomy. Uveď toleranci, zdroj, stav pohyblivých částí, LOD a rozsah měření. Ověř směrovou dosažitelnost včetně pořadí položek na stejném vektoru.
6. **VERTICAL ALIGNMENT POLICY**. Urči místní niveletu pro každou kolej a svaž ji s kontakty zhlaví. Prověř změny sklonu, sousední výšky, skutečný povrch, mosty, podpory, násypy a zářezy. Nejdřív rozhodni, zda je chyba v koleji, povrchu či chybějící konstrukci. Změny terénu odděl, respektuj souhlas vlastníka, ověř jejich vstupní soubory a účinek na nové geometrii i okolí.
7. **EDITABILITY ACCEPTANCE POLICY**. Na minimálních fyzicky oddělených dočasných diagnostických datech schválené verze podle § 1.1 a § 12 ověř přidání, odebrání, výhybku, sklon, dynamickou kolej, odpojení, napojení, uložení a restart. Porovnej starou a novou kolej. Ověř společně WORLD, TDB, TIT, lokální tsection.dat a závislé položky včetně návěstidel, rychlostníků, kilometrovníků, nástupišť a manipulačních kolejí. Hlídej přesnost dlouhých vektorů, vlastníky, fyzické konce i sdílené definice. Při rozporu odmítni celou dávku a ověř obnovu. Odliš test dat od skutečné operace v editoru. Diagnostické zápisy nesmějí vstoupit do výsledku.
8. **VISUAL ACCEPTANCE POLICY**. Pro významná kolejiště i problémová zhlaví zachyť srovnatelné pohledy před a po, celkový nadhled, mapu s překryvem i bez něj, oba směry, detail spojení a pohled z výšky stanoviště. Zaznamenej chyby i nepozorované oblasti. Průchod grafem ani samotné pořízení snímku nepředstavují vizuální přejímku. Závěr opři o důkazy včetně negativních testů, jediné obnovitelné úkolové zálohy a podkladů pro nezávislou kontrolu.
9. **SELF-AUDIT POLICY**. Pověřený agent odpovídá za analýzu, návrh, stavbu, vizuální revizi, audit, opravy, regresi, nástroje a předání. Opakuj analýzu, stavbu, prohlídku, identifikaci příčiny, opravu a měření účinku. Nezávislým výpočtem nad znovu načtenými soubory porovnej směrové cesty, kontakty, profily, terén a položky se skutečným vstupem. Vyhodnoť obsah snímků. Seskup související indikace, uchovej vazbu na každý řádek a rozliš nejistotu od vady. Uveď skutečný rozsah přejímky. Cílená nezávislá kontrola je možná na žádost vlastníka nebo podle potřeby před finální přejímkou.
10. **SELF-RECOVERY POLICY**. Pracuj nad aktuální produkční autoritou s ověřeným vstupním SHA-256; kontroly samotné nesmějí automaticky zapisovat. Udržuj jednu úkolovou zálohu a journal; vadnou transakci vrať jen při prokázané obnovitelnosti všech závislostí, jinak koordinuj obnovu celého úkolu. Při souběžné změně přeruš zápis a porovnej jednotlivé objekty s novější ruční prací. Otestuj čitelnost a obnovu dotčených dat mimo produkci v minimálním dočasném rozsahu. Aktualizuj záznam o rozpracovaném stavu, eviduj závislosti a hash každého kroku. Čas a složitost výpočtu nejsou důvodem k předání. Zlepšuj opakovaně použitelné nástroje pro celé úseky, lokální geometrii, nativní testy a zpětné čtení.
11. **OWNER HANDOFF POLICY**. Předávej jen doložené mezní případy vyžadující rozhodnutí, chybějící podklad či model, ruční přesnost nebo řešení omezení nástroje či rizika pro infrastrukturu. Udržuj geograficky a prioritně uspořádaný přehled otevřených bodů (např. Markdown, CSV a HTML atlas). Každá karta má ID, lokalitu, prioritu, Tile X/Z, WORLD UiD, uzly a vektory, místní XYZ, přesný popis, příčinu, pokusy, důvod otevření, postup, stávající díly, výhybky a položky, vyznačený detail, mapový překryv, požadovaný stav a opakovatelnou kontrolu. Připoj navigaci bez pomocných objektů v trati. Předání ponechává závadu otevřenou. Nasazení, změnu editoru a provozní přejímku posuzuj samostatně podle mandátu vlastníka.

## 21. Povinná správa kapacity a retence

Retenční plán přizpůsob dostupné kapacitě, požadavkům správce a ochraně unikátních dat. Nepřepisuj existující zálohovací politiku pouze kvůli této šabloně.

1. Před modelováním, exportem a výstavbou změř volné místo na každém zapisovaném svazku a dolož potřebnou špičkovou kapacitu včetně jediné úkolové zálohy a rezervy. Při nedostatku prostoru zmenši dávku nebo zastav dotčený zápis.
2. Pro každý TASK_ID eviduj pouze jednu zálohu v určeném prostoru, její rozsah, velikost, stav a podmínku smazání. Opakované spuštění či změna agenta pokračuje pod stejným TASK_ID a nepřidává nový balík. Oddělené úkoly nesmějí současně zasahovat do stejného zdroje nebo produkčního souboru bez koordinovaného předání.
3. Po přijetí změny ověř jediný kanonický editovatelný zdroj každé dotčené komponenty, jeho otevření, závislosti, export a instance. Nevytvářej další Blender verze ani automatické zálohy; zachovej legitimní varianty, referenční podklady a kompaktní důkazy podle § 15.
4. Každý úkol ukonči kontrolou stagingu, cache, revizí, kopií, testů a skutečné spotřeby. Jedinou úkolovou zálohu odstraň až po splnění § 12.2, podle přijaté retenční politiky. Dolož jednotlivé cesty, náhrady, změnu alokace a měřené volné místo. Nejasný obsah, starší chráněná data a závislosti otevřených úkolů zachovej k rozhodnutí vlastníka.
5. Udržuj stručné předání: TASK_ID, skutečný výchozí a výsledný hash, dotčené assety a datové struktury, stav přijetí, stav zálohy, otevřené vady a další povolený krok. Agent při restartu nejprve ověří tuto evidenci a aktuální produkční stav.

Veřejná šablona je návrhem, nikoli oficiální dokumentací Open Rails ani zárukou funkčnosti. Před převzetím ověř soulad s vlastními nástroji, licencemi, bezpečností a retenční politikou.

**ONE PRODUCTION AUTHORITY — ONE TASK / ONE BACKUP — ONE MODEL / ONE SOURCE — QUALITY FIRST.**
