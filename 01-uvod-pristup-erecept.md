# Kapitola 1 — Úvodní ustanovení, přístupové údaje a certifikáty, komunikace se systémem eRecept, elektronický recept — identifikátor, údaje, vytvoření, změna, zrušení, platnost, zpracovávané údaje, ověřený výstup (§ 1–11)

**Téma kapitoly:** Kapitola komentuje první, „elektronickou“ část vyhlášky Ministerstva zdravotnictví č. 329/2019 Sb., o předepisování léčivých přípravků při poskytování zdravotních služeb (dále „vyhláška“), v konsolidaci účinné od 1. 1. 2026: § 1 (předmět úpravy), § 2 (přístupové údaje a přístupové certifikáty pro systém eRecept), § 3 (komunikace se systémem eRecept, strukturovaná data, uznávaný elektronický podpis, provozní dokumentace), § 4 (forma identifikátoru elektronického receptu), § 5 (obsah požadavku na vytvoření elektronického receptu — údaje o receptu, o pacientovi, o léčivém přípravku, o lékaři a poskytovateli, limity počtu druhů léčivých přípravků), § 6 (zaslání požadavku a potvrzení), § 7 a § 8 (změna a zrušení elektronického receptu), § 9 (doba platnosti), § 10 (kontaktní údaje lékaře a farmaceuta) a § 11 (ověřený výstup ze systému eRecept). Správa souhlasů, záznam o očkování, listinné recepty, recept v přeshraniční péči, žádanky a lékařské předpisy s modrým pruhem jsou předmětem kapitoly [02-souhlasy-ockovani-listinne-recepty-modry-pruh.md](02-souhlasy-ockovani-listinne-recepty-modry-pruh.md), vzory tiskopisů kapitoly [03-prilohy.md](03-prilohy.md). „Ústavem“ se rozumí Státní ústav pro kontrolu léčiv (§ 13 odst. 1 zákona č. 378/2007 Sb., o léčivech, dále „ZL“).

**Zmocnění a ústavní rámec.** Vyhláška je prováděcím předpisem ministerstva vydaným podle čl. 79 odst. 3 Ústavy, tedy jen na základě a v mezích zákona. Úvodní věta ji opírá o § 114 odst. 1 ZL „k provedení § 80 odst. 5 písm. a) až d) a f) až i), § 81 odst. 4 písm. a) a b), § 81a odst. 1 a 4 a § 81e odst. 6“; novely přidaly další základy — zejména § 81fb odst. 5 ZL (vyhlášky č. 522/2021 Sb. a 421/2022 Sb.) a § 13 odst. 11 písm. a) až d) zákona č. 167/1998 Sb., o návykových látkách (dále „NLZ“; vyhláška č. 522/2021 Sb.). V místní konsolidaci ZL účinné od 1. 11. 2026 § 114 odst. 1 dosud zmocňuje ministerstvo k provedení mj. § 80 odst. 5, § 81 odst. 4 písm. a) a b), § 81a odst. 1 a 4, § 81e odst. 6, § 81fb odst. 5 a § 81g odst. 5. § 80 odst. 5 ZL však v této konsolidaci obsahuje jen písmena a) až h), takže písmenné odkazy úvodní věty je nutno přiřazovat podle obsahu (podrobně u § 1). Soudce je podle čl. 95 odst. 1 Ústavy vázán zákonem a je oprávněn posoudit soulad vyhlášky se zákonem; ustanovení, které by meze zmocnění překročilo nebo se zákonem kolidovalo, by nepoužil. V této kapitole je takto třeba sledovat zejména § 2 odst. 7 (přístupový certifikát vydávaný Ústavem) ve vztahu k dnešnímu znění § 81a odst. 1 ZL a omezení opakovaného výdeje u přípravků s příznakem „omezená dostupnost“ (§ 5 odst. 1 písm. c) bod 1).

### § 1 — Úvodní ustanovení

> **§ 1 — Úvodní ustanovení**
>
> Tato vyhláška stanoví
>
> - a) postup a podmínky pro získání přístupových údajů a certifikátů pro komunikaci se systémem eRecept,
>
> - b) postup a podmínky pro komunikaci lékařů a farmaceutů se systémem eRecept,
>
> - c) formu identifikátoru elektronického receptu, kterou systém eRecept poskytuje předepisujícím lékařům a pacientům,
>
> - d) rozsah údajů potřebných pro vytvoření, změnu a zrušení elektronického receptu a jeho náležitosti a dobu jeho platnosti,
>
> - e) způsob zasílání požadavků na vytvoření, změnu a zrušení elektronického receptu předepisujícím lékařem,
>
> - f) rozsah kontaktních údajů lékaře a farmaceuta, které Ústav zpracovává prostřednictvím systému eRecept,
>
> - g) rozsah údajů na ověřeném výstupu ze systému eRecept,
>
> - h) postup pro vyjádření nebo odvolání nesouhlasu a udělení nebo odvolání souhlasu pacienta k možnosti nahlížet na údaje podle § 81d odst. 3 zákona o léčivech a způsob správy evidence,
>
> - i) rozsah údajů uváděných na receptu vystaveném v listinné podobě a dobu jeho platnosti,
>
> - j) pravidla pro používání receptu v listinné podobě,
>
> - k) rozsah údajů uváděných na žádance, dobu její platnosti a pravidla pro její používání,
>
> - l) rozsah údajů potřebných pro vytvoření, změnu a zrušení záznamu o očkování,
>
> - m) rozsah údajů uváděných ve výpisu provedených očkování a jeho formu,
>
> - n) vzor receptu s modrým pruhem, který se vystavuje v listinné podobě, a vzor žádanky s modrým pruhem, která se vystavuje v listinné podobě,
>
> - o) údaje uváděné na receptu s modrým pruhem, který se vystavuje v listinné podobě, dobu jeho platnosti a pravidla pro jeho používání,
>
> - p) údaje uváděné na žádance s modrým pruhem, která se vystavuje v listinné podobě, dobu její platnosti a pravidla pro její používání,
>
> - q) pravidla a způsob distribuce, vedení evidence, vracení a likvidace tiskopisů receptů a žádanek s modrým pruhem.

**Výklad:**

#### Povaha ustanovení

§ 1 vymezuje předmět vyhlášky. Sám práva ani povinnosti nezakládá; jeho význam je systematický a interpretační — ukazuje, které zákonné „blankety“ vyhláška vyplňuje, a tím i vnější meze, v nichž se její normativní ustanovení smějí pohybovat (čl. 79 odst. 3 Ústavy). Formulace písmen a) až q) převážně doslova přebírají znění zmocňovacích ustanovení ZL a NLZ.

#### Přiřazení písmen ke zmocněním (ověřeno v místní konsolidaci ZL k 1. 11. 2026 a NLZ k 1. 1. 2026)

- **písm. a)** přístupové údaje a certifikáty → § 81a odst. 1 věta poslední ZL („Postup a podmínky pro získání přístupových údajů stanoví prováděcí právní předpis“); provedeno v § 2. Dnešní zmocnění zmiňuje jen přístupové údaje, nikoli certifikáty (k tomu výklad § 2 odst. 7).
- **písm. b)** komunikace se systémem eRecept → § 80 odst. 5 písm. a) ZL; § 3.
- **písm. c)** forma identifikátoru → § 80 odst. 5 písm. b) ZL; § 4.
- **písm. d)** rozsah údajů, náležitosti a doba platnosti elektronického receptu → § 80 odst. 5 písm. f) ZL; § 5, § 7 až 9.
- **písm. e)** způsob zasílání požadavků → § 80 odst. 5 písm. c) ZL; § 6 až 8.
- **písm. f)** kontaktní údaje lékaře a farmaceuta → § 81 odst. 4 písm. a) a b) ZL; § 10.
- **písm. g)** ověřený výstup → § 81a odst. 4 ZL; § 11.
- **písm. h)** nesouhlas a souhlas s nahlížením do lékového záznamu → § 81e odst. 6 ZL; § 12.
- **písm. i) a j)** recept v listinné podobě → § 80 odst. 5 písm. g) a h) ZL; § 13, 14 a 16.
- **písm. k)** žádanka → § 80 odst. 5 písm. d) ZL; § 17 a 18.
- **písm. l) a m)** záznam o očkování a výpis provedených očkování → § 81fb odst. 5 písm. a) a b) ZL; § 12a a 12e.
- **písm. n) až q)** lékařské předpisy s modrým pruhem → § 13 odst. 11 písm. a) až d) NLZ; zmocnění ministerstva je v místním znění NLZ v § 44c odst. 6 (vyhláška č. 522/2021 Sb. v úvodní větě citovala § 44c odst. 5 NLZ ve znění tehdy účinném); § 19 až 23 a přílohy č. 1 a 2.

Písmeno e) § 80 odst. 5 ZL (průvodka) vyhláška neprovádí. § 114 odst. 1 ZL dále zahrnuje mj. § 81b odst. 2 a § 81c odst. 1 a odst. 4 písm. b); na tato ustanovení § 1 ani úvodní věty vyhlášky a jejích novel v místní sbírce neodkazují a komentář jejich provedení nerozvádí. Recept v přeshraniční péči (§ 15) není v § 1 výslovně uveden.

#### Vývoj výčtu

Výčet byl změněn vyhláškou č. 522/2021 Sb. (čl. I body 1 a 2 — nové znění písm. l) a m) a doplnění písm. n) až r); účinnost 1. 1. 2022) a vyhláškou č. 421/2022 Sb. (čl. I bod 1 — zrušení písm. m) o způsobu zasílání požadavků na vytvoření, změnu a zrušení záznamu o očkování a přeznačení písm. n) až r) na m) až q); účinnost 1. 1. 2023). Týmž předpisem byly zrušeny § 12b až 12d (čl. I bod 3). Změna odpovídá dnešnímu § 81fb odst. 1 ZL, podle něhož se záznam o očkování vytváří automatizovaným přenosem z registru vedeného podle zákona o ochraně veřejného zdraví, nikoli požadavkem lékaře.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický poskytovatel ambulantní péče se v kontrolním řízení brání tím, že povinnost uvádět v požadavku na elektronický recept identifikátor pacienta (§ 5 odst. 2 písm. h)) nemá oporu v zákoně, protože ZL identifikátor pacienta výslovně nezmiňuje.

**2. Právní otázka.** Pohybuje se požadavek na tento údaj v mezích zákonného zmocnění?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 1 písm. d) — rozsah údajů potřebných pro vytvoření elektronického receptu.
- *Související ustanovení téhož předpisu:* § 5 odst. 2 písm. h) a poznámka pod čarou č. 19.
- *Související předpisy:* § 80 odst. 5 písm. f) a § 114 odst. 1 ZL; § 2 odst. 2 zákona č. 325/2021 Sb., o elektronizaci zdravotnictví; čl. 79 odst. 3 a čl. 95 odst. 1 Ústavy.

**4. Subsumpce.** Zákon svěřuje prováděcímu předpisu „rozsah údajů potřebných pro vytvoření … elektronického receptu“ bez uzavřeného výčtu. Identifikátor pacienta je údajem sloužícím k identifikaci pacienta při poskytování zdravotních služeb (§ 2 odst. 2 zákona o elektronizaci zdravotnictví) a do rozsahu identifikačních údajů o pacientovi spadá.

**5. Řešení.** Požadavek je v mezích zmocnění; námitka neobstojí.

**6. Varianty.** (a) Kdyby vyhláška ukládala povinnost, která s rozsahem údajů ani s jinou zmocňovací oblastí nesouvisí (např. poplatek za vytvoření receptu), šlo by o překročení zmocnění a soud by ustanovení nepoužil. (b) Neodpovídá-li písmenné označení v úvodní větě dnešnímu členění § 80 odst. 5 ZL, rozhoduje obsahová shoda, nikoli písmeno.

#### G. Protiargumenty a rizika

- *„§ 1 stanoví povinnost lékaře…“* — Nikoli; § 1 je pouze vymezením předmětu, povinnosti plynou z navazujících ustanovení a ze ZL.
- *Posun číslování ve zmocňovacích zákonech* (písmena § 80 odst. 5 ZL, odstavce § 44c NLZ) sám o sobě zmocnění neruší, je-li obsahově zachováno; vyžaduje však pečlivé obsahové přiřazení.
- *Slabé místo:* ustanovení, jejichž zákonný podklad se pozdější změnou zákona posunul (§ 2 odst. 7), je nutno posuzovat podle dnešního znění zákona.

#### H. Praktický závěr

§ 1 je mapou vyhlášky a současně měřítkem jejích mezí: každé ustanovení je třeba umět přiřadit ke konkrétnímu zmocnění ZL nebo NLZ.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Ke kterému písmenu § 1 a ke kterému zmocnění ZL nebo NLZ posuzované ustanovení patří?
- [ ] Odpovídá zmocnění obsahově dnešnímu znění zákona (posun písmen či odstavců)?
- [ ] Nestanoví vyhláška povinnost nad rámec zmocnění?
- [ ] Je ustanovení ve znění rozhodném pro posuzovanou dobu (novely 2020–2025)?

**Typicky rozhodné podklady:** úvodní věty vyhlášky a novel, § 114 odst. 1 ZL, § 44c NLZ, znění rozhodné ke dni skutku.

### § 2 — Postup a podmínky pro získání přístupových údajů a certifikátů

> **§ 2 — Postup a podmínky pro získání přístupových údajů a certifikátů**
>
> (1) Ústav na žádost vydá přístupové údaje podle § 81a odst. 1 zákona o léčivech
>
> - a) lékaři, který je oprávněn předepisovat léčivé přípravky podle zákona o léčivech,
>
> - b) smluvnímu lékaři předepisujícímu léčivé přípravky sobě, manželovi nebo partnerovi, svým rodičům, prarodičům, dětem, vnukům a sourozencům podle zákona o veřejném zdravotním pojištění1),
>
> - c) farmaceutovi,
>
> - d) pověřenému pracovníkovi zdravotní pojišťovny,
>
> - e) pověřenému pracovníkovi Ministerstva zdravotnictví,
>
> - f) pověřenému pracovníkovi Policie České republiky.
>
> (2) Osoba uvedená v odstavci 1 písm. a) až c) získá od Ústavu přístupové údaje podle § 81a odst. 1 zákona o léčivech na základě své žádosti zaslané prostřednictvím elektronického formuláře zveřejněného na internetových stránkách Ústavu.
>
> (3) Osoba uvedená v odstavci 1 písm. d) až f) získá od Ústavu přístupové údaje podle § 81a odst. 1 zákona o léčivech na základě písemné žádosti
>
> - a) příslušné zdravotní pojišťovny v případě osoby podle odstavce 1 písm. d),
>
> - b) Ministerstva zdravotnictví v případě osoby podle odstavce 1 písm. e),
>
> - c) Policie České republiky v případě osoby podle odstavce 1 písm. f).
>
> (4) Každá fyzická osoba může mít současně vydány pouze jedny přístupové údaje. Přístupové údaje jsou nepřenosné a mohou být využívány pouze fyzickou osobou, které byly vydány. Vydání nových přístupových údajů je možné pouze v případě zrušení dříve vydaných přístupových údajů.
>
> (5) Osoba uvedená v odstavci 1 písm. a) až c) využívá své přístupové údaje získané podle odstavce 2 při výkonu svého povolání, a to i v případě výkonu povolání u více poskytovatelů zdravotních služeb současně. Získané přístupové údaje se v případě změny zaměstnavatele ani v případě změny údajů obsažených v žádosti, na jejímž základě osoba podle věty první obdržela přístupové údaje, nemění.
>
> (6) Osoba uvedená v odstavci 1 písm. d) až f) může využívat své přístupové údaje získané podle odstavce 3 pouze jako pracovník subjektu, který o její přístupové údaje zažádal. V případě změn údajů obsažených v žádosti, na jejímž základě osoba přístupové údaje získala, se přístupové údaje nemění.
>
> (7) Ústav vydá na základě jeho žádosti poskytovateli zdravotních služeb, zdravotní pojišťovně, Ministerstvu zdravotnictví a Policii České republiky přístupový certifikát podle § 81a odst. 1 zákona o léčivech sloužící k zabezpečené komunikaci se systémem eRecept; žádost o vydání přístupového certifikátu se zasílá prostřednictvím elektronického formuláře zveřejněného na internetových stránkách Ústavu.
>
> (8) Ústav zruší přístupové údaje osoby podle odstavce 1
>
> - a) v případě úmrtí osoby, které byly přístupové údaje vydány,
>
> - b) v případě vydání nových přístupových údajů na základě žádosti dané osoby,
>
> - c) v případě podezření na zneužití nebo kompromitaci přístupových údajů,
>
> - d) na žádost osoby, která o vydání přístupových údajů požádala.

**Výklad:**

#### Zákonný rámec

§ 81a odst. 1 ZL stanoví, že k systému eRecept přistupuje lékař a farmaceut prostřednictvím přístupových údajů vydaných Ústavem a resortního systémového přístupového certifikátu poskytovatele zdravotních služeb podle zákona o elektronizaci zdravotnictví; přístupové údaje lékaře a farmaceuta lze nahradit prokázáním totožnosti s využitím Národního bodu pro identifikaci a autentizaci. Pověřený pracovník zdravotní pojišťovny, Ministerstva zdravotnictví a Policie České republiky přistupuje prostřednictvím přístupových údajů vydaných Ústavem. Postup a podmínky pro získání přístupových údajů svěřuje zákon prováděcímu předpisu — to je obsahem § 2.

#### Okruh žadatelů (odst. 1)

Písm. a) a c) zahrnují lékaře oprávněné předepisovat podle ZL a farmaceuty. Písm. b) míří na smluvního lékaře předepisujícího sobě a osobám blízkým podle zákona o veřejném zdravotním pojištění (poznámka pod čarou č. 1 odkazuje na § 17 odst. 7 zákona č. 48/1997 Sb.; v místní konsolidaci tohoto zákona jde o § 17 odst. 7 písm. a), který vyžaduje zvláštní smlouvu se zdravotní pojišťovnou). Slova „nebo partnerovi“ vložila vyhláška č. 260/2024 Sb. (čl. I bod 1; účinnost 1. 1. 2025). *Výkladová otázka:* zákon o veřejném zdravotním pojištění rozlišuje „partnera nebo registrovaného partnera“, kdežto vyhláška uvádí jen „partnera“ a § 81f odst. 1 písm. b) ZL (listinný recept pro osoby blízké) partnera neuvádí vůbec; okruh osob je třeba vykládat ve vazbě na zákonnou úpravu, na kterou vyhláška odkazuje. Písm. d) až f) odpovídají § 81a odst. 1 větě čtvrté ZL. Klinického farmaceuta, jemuž ZL přiznává nahlížení do lékového záznamu (§ 81d odst. 7), vyhláška samostatně neuvádí; jde o výkladovou otázku, zda je zahrnut pod „farmaceuta“.

#### Dva režimy žádosti (odst. 2 a 3)

Zdravotničtí pracovníci (písm. a) až c)) žádají sami elektronickým formulářem zveřejněným na internetových stránkách Ústavu. Pro pracovníky institucí (písm. d) až f)) podává písemnou žádost příslušná zdravotní pojišťovna, ministerstvo, resp. Policie České republiky.

#### Jedinečnost, nepřenosnost a profesní vázanost (odst. 4 až 6)

Každá fyzická osoba může mít současně jen jedny přístupové údaje; jsou nepřenosné a nové lze vydat jen po zrušení dosavadních. U zdravotnických pracovníků jsou údaje vázány na osobu a povolání — slouží i při výkonu povolání u více poskytovatelů současně a nemění se při změně zaměstnavatele ani údajů v žádosti. U pracovníků institucí jsou naopak vázány na subjekt, který o ně požádal. Veškerá činnost je evidována v žurnálu činností (§ 81 odst. 5 ZL), takže úkony se přičítají držiteli přístupových údajů.

#### Přístupový certifikát (odst. 7) — výkladová otázka

Podle citovaného znění vydává Ústav poskytovateli zdravotních služeb, zdravotní pojišťovně, ministerstvu a Policii České republiky „přístupový certifikát podle § 81a odst. 1 zákona o léčivech“. Dnešní § 81a odst. 1 ZL však u poskytovatele zdravotních služeb hovoří o resortním systémovém přístupovém certifikátu podle zákona o elektronizaci zdravotnictví (služba vydávání těchto certifikátů je vymezena v § 26 odst. 1 písm. d) tohoto zákona, poskytovatel je povinen ji pro přístup k Integrovanému datovému rozhraní využívat podle § 26 odst. 2 písm. b) a certifikáty vydává ministerstvo podle § 38 odst. 2 písm. d)) a zmocnění v poslední větě § 81a odst. 1 ZL se týká jen přístupových údajů. Odst. 7 proto nelze vykládat proti zákonu: kde zákon vyžaduje resortní certifikát, certifikát vydaný Ústavem podle vyhlášky jej nenahradí. Jaký význam odst. 7 dosud má pro zdravotní pojišťovny, ministerstvo a policii, z místních zdrojů jednoznačně neplyne; doporučuje se ověřit aktuální provozní dokumentaci systému eRecept.

#### Zrušení přístupových údajů (odst. 8)

Ústav přístupové údaje zruší při úmrtí držitele, při vydání nových údajů, při podezření na zneužití nebo kompromitaci a na žádost osoby, která o vydání požádala. U pracovníků institucí je touto osobou instituce — ta by měla o zrušení požádat při skončení pracovního zařazení, neboť údaje jinak nelze používat mimo tento subjekt (odst. 6). Formu úkonu Ústavu ani opravné prostředky vyhláška neupravuje; povaha úkonu je výkladovou otázkou.

#### F. Kazuistika

**1. Modelová situace.** Hypotetické praktické lékařce MUDr. K., která ordinuje u dvou poskytovatelů, je odcizen notebook s uloženými přístupovými údaji do systému eRecept. Druhý den má ordinační hodiny a potřebuje předepisovat.

**2. Právní otázka.** Jak naložit s kompromitovanými přístupovými údaji, kdy lze získat nové a jak mezitím předepisovat?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 2 odst. 4, 5 a odst. 8 písm. c) a d).
- *Související ustanovení téhož předpisu:* § 3 odst. 4 věta druhá (přístup přes Národní bod bez uznávaného elektronického podpisu).
- *Související předpisy:* § 81a odst. 1 věta druhá ZL (náhrada přístupových údajů prokázáním totožnosti přes Národní bod); § 81f odst. 7 a 8 ZL (listinný recept z prokazatelných technických důvodů); § 81 odst. 5 ZL (žurnál činností).

**4. Subsumpce.** Odcizení zařízení s uloženými údaji zakládá podezření na kompromitaci (odst. 8 písm. c)); lékařka může současně požádat o zrušení (písm. d)). Nové údaje lze vydat až po zrušení dosavadních (odst. 4). Do té doby je k dispozici zákonná alternativa — prokázání totožnosti přes Národní bod pro identifikaci a autentizaci.

**5. Řešení.** Lékařka neprodleně oznámí Ústavu odcizení a požádá o zrušení a vydání nových údajů; ty budou platit u obou poskytovatelů (odst. 5). Mezitím může přistupovat přes Národní bod. Ztráta přístupových údajů sama o sobě není výslovně uvedena mezi technickými důvody v § 81f odst. 8 ZL; zda by odůvodnila listinný recept, je výkladovou otázkou, zejména je-li přístup přes Národní bod reálně dostupný.

**6. Varianty.** (a) Farmaceut změní zaměstnavatele — přístupové údaje si ponechává (odst. 5). (b) Pověřený pracovník zdravotní pojišťovny přejde k jiné pojišťovně — dosavadní údaje u nového subjektu použít nesmí (odst. 6); o zrušení má požádat původní pojišťovna (odst. 8 písm. d)) a o nové údaje nový subjekt (odst. 3).

#### G. Protiargumenty a rizika

- *„Sestra jen zadávala recepty pod mými údaji, podepisoval jsem já.“* — Odporuje nepřenosnosti (odst. 4); úkony v žurnálu činností se přičítají držiteli. Vyhláška sankci nestanoví, je však třeba posoudit skutkové podstaty ZL (např. § 108 odst. 1 písm. j) a l)).
- *Přístupový certifikát* — odst. 7 je třeba číst ve světle dnešního § 81a odst. 1 ZL a zákona o elektronizaci zdravotnictví; spoléhat jen na certifikát vydaný Ústavem je rizikové.
- *Okruh osob blízkých* u písm. b) se v jednotlivých předpisech liší (partner, registrovaný partner).

#### H. Praktický závěr

§ 2 upravuje „identitu“ uživatele systému eRecept: jedna osoba, jedny nepřenosné údaje; u zdravotníků vázané na osobu, u institucí na subjekt.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Do které skupiny podle odst. 1 žadatel patří a kdo podává žádost (odst. 2, 3)?
- [ ] Nemá osoba již vydány jiné přístupové údaje (odst. 4)?
- [ ] Nastal důvod zrušení podle odst. 8 a kdo je oprávněn o zrušení žádat?
- [ ] Je k dispozici přístup přes Národní bod pro identifikaci a autentizaci?
- [ ] Odpovídá používaný certifikát dnešnímu § 81a odst. 1 ZL?

**Typicky rozhodné podklady:** elektronický formulář nebo písemná žádost, oznámení o kompromitaci, záznamy žurnálu činností, doklad o pracovním zařazení pověřeného pracovníka.

### § 3 — Postup a podmínky pro komunikaci se systémem eRecept

> **§ 3 — Postup a podmínky pro komunikaci se systémem eRecept**
>
> (1) Komunikace mezi systémem eRecept a lékaři nebo farmaceuty probíhá prostřednictvím datového rozhraní systému eRecept a informačního systému využívaného lékaři nebo farmaceuty, přičemž komunikační kanál je šifrovaný.
>
> (2) Komunikace mezi systémem eRecept a lékaři nebo farmaceuty probíhá rovněž přímo prostřednictvím webové nebo mobilní aplikace systému eRecept podle § 81 odst. 1 písm. f) zákona o léčivech, přičemž komunikační kanál je šifrovaný.
>
> (3) Data odesílaná do systému eRecept jsou lékařem nebo farmaceutem vytvářena a do systému eRecept zasílána ve formě strukturovaných dat. Technické požadavky na podobu strukturovaných dat jsou uvedeny v provozní dokumentaci systému eRecept.
>
> (4) Data odesílaná podle odstavce 3 musí být podepsána uznávaným elektronickým podpisem podle právního předpisu upravujícího služby vytvářející důvěru pro elektronické transakce2). Tento postup se nepoužije, přistupuje-li lékař nebo farmaceut k systému eRecept prostřednictvím Národního bodu pro identifikaci a autentizaci.
>
> (5) Ústav v souladu s § 81 odst. 2 zákona o léčivech vytváří a zveřejňuje na svých internetových stránkách provozní dokumentaci systému eRecept. Tato dokumentace obsahuje
>
> - a) specifikaci formátu rozhraní včetně definičních schémat pro validaci dokumentů,
>
> - b) specifikaci identifikátorů včetně jejich formátu a technických parametrů pro jejich interpretaci,
>
> - c) podrobný technický popis komunikace předepisujícího lékaře a vydávajícího farmaceuta se systémem eRecept,
>
> - d) specifikaci zabezpečení přístupu a přenášených dat mezi informačním systémem využívaným předepisujícím lékařem nebo vydávajícím farmaceutem a systémem eRecept a
>
> - e) další technické specifikace nezbytné pro provoz systému eRecept.

**Výklad:**

#### Dva komunikační kanály (odst. 1 a 2)

Ustanovení provádí § 80 odst. 5 písm. a) ZL a navazuje na § 81a odst. 5 ZL, podle něhož lékař a farmaceut komunikuje se systémem eRecept přímo nebo prostřednictvím komunikačního rozhraní systému a svého informačního systému. Prvním kanálem je propojení informačního systému lékaře nebo lékárny s datovým rozhraním systému eRecept (odst. 1), druhým přímý přístup přes webovou nebo mobilní aplikaci systému eRecept podle § 81 odst. 1 písm. f) ZL (odst. 2). V obou případech musí být komunikační kanál šifrovaný.

#### Strukturovaná data a provozní dokumentace (odst. 3 a 5)

Data se do systému zasílají jako strukturovaná data; technické požadavky stanoví provozní dokumentace, kterou Ústav vytváří a zveřejňuje na svých internetových stránkách v souladu s § 81 odst. 2 ZL. Odst. 5 vymezuje její minimální obsah: specifikaci formátu rozhraní a definiční schémata pro validaci, specifikaci identifikátorů, technický popis komunikace předepisujícího lékaře a vydávajícího farmaceuta, zabezpečení přístupu a přenášených dat a další technické specifikace. Závaznost provozní dokumentace vůči uživatelům se opírá o § 81a odst. 6 ZL, podle něhož musí být informační systémy lékařů a farmaceutů plně kompatibilní se systémem eRecept a odpovídat jeho provozní dokumentaci. Provozní dokumentace není právním předpisem; může upřesňovat technické provedení, nemůže však zakládat nové právní povinnosti nad rámec zákona a vyhlášky.

#### Uznávaný elektronický podpis (odst. 4)

Zasílaná data musí být podepsána uznávaným elektronickým podpisem podle zákona č. 297/2016 Sb., o službách vytvářejících důvěru pro elektronické transakce (poznámka pod čarou č. 2); uznávaným elektronickým podpisem se podle § 6 odst. 2 tohoto zákona rozumí zaručený elektronický podpis založený na kvalifikovaném certifikátu pro elektronický podpis nebo kvalifikovaný elektronický podpis. Větu druhou doplnila vyhláška č. 522/2021 Sb. (čl. I bod 3; účinnost 1. 1. 2022): podpis se nevyžaduje, přistupuje-li lékař nebo farmaceut přes Národní bod pro identifikaci a autentizaci. Jde o promítnutí § 81a odst. 1 věty druhé ZL — identita je tu prokázána autentizací, nikoli podpisem. *Výkladová otázka:* zda požadavek uznávaného podpisu splní resortní podpisový certifikát pro zaručený elektronický podpis podle § 26 odst. 1 písm. c) zákona o elektronizaci zdravotnictví, závisí na tom, zda je založen na kvalifikovaném certifikátu; z místních zdrojů to nelze ověřit.

Důsledek nepodepsaných nebo nevalidních dat vyhláška výslovně neupravuje; podle § 80 odst. 3 ZL systém vytvoří elektronický recept, jen obsahuje-li požadavek všechny stanovené údaje, a technickou validaci provádí podle provozní dokumentace.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický ambulantní specialista přechází na nový ordinační software. Dodavatel nastaví odesílání požadavků bez elektronického podpisu s tím, že lékař se přihlašuje přístupovými údaji. Systém eRecept požadavky odmítá.

**2. Právní otázka.** Musí lékař komunikující přes vlastní informační systém data podepisovat a kdy podpis odpadá?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 3 odst. 1, 3 a 4.
- *Související ustanovení téhož předpisu:* § 2 (přístupové údaje).
- *Související předpisy:* § 81a odst. 1, 5 a 6 ZL; § 6 odst. 2 zákona č. 297/2016 Sb.

**4. Subsumpce.** Lékař nepřistupuje přes Národní bod, nýbrž přístupovými údaji a vlastním informačním systémem; výjimka podle odst. 4 věty druhé se neuplatní a data musí nést uznávaný elektronický podpis.

**5. Řešení.** Software je třeba upravit tak, aby data podepisoval uznávaným elektronickým podpisem lékaře a odpovídal provozní dokumentaci (§ 81a odst. 6 ZL). Odpovědnost za nekompatibilitu vůči systému nese uživatel informačního systému; vztah k dodavateli je soukromoprávní.

**6. Varianty.** (a) Lékař předepisuje přes webovou aplikaci s přihlášením přes Národní bod — podpis se nevyžaduje. (b) Systém je mimo provoz a nelze vystavit elektronický recept — přichází v úvahu listinný recept z prokazatelných technických důvodů (§ 81f odst. 7 a 8 ZL) s uvedením důvodu na receptu (§ 81f odst. 9 ZL).

#### G. Protiargumenty a rizika

- *„Provozní dokumentace není závazná, není ve Sbírce.“* — Závaznost technických požadavků plyne z § 81a odst. 6 ZL; dokumentace však nemůže rozšiřovat právní povinnosti.
- *Šifrování kanálu* je povinné v obou režimech; nešifrovaná integrace nevyhovuje odst. 1 a 2.
- *Slabé místo:* status resortních podpisových certifikátů vůči pojmu uznávaného podpisu.

#### H. Praktický závěr

§ 3 určuje technicko-právní „jak“ komunikace: šifrovaný kanál, strukturovaná data podle provozní dokumentace a uznávaný elektronický podpis, s výjimkou přístupu přes Národní bod.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jakým kanálem uživatel komunikoval (informační systém, nebo webová či mobilní aplikace)?
- [ ] Byl kanál šifrovaný?
- [ ] Odpovídala data provozní dokumentaci platné v rozhodné době?
- [ ] Byla data podepsána uznávaným elektronickým podpisem, nebo šlo o přístup přes Národní bod?

**Typicky rozhodné podklady:** provozní dokumentace systému eRecept, technická dokumentace informačního systému, údaje o certifikátu, záznamy žurnálu činností.

### § 4 — Identifikátor elektronického receptu

> **§ 4 — Identifikátor elektronického receptu**
>
> Identifikátor elektronického receptu je generován systémem eRecept, a to v alfanumerické podobě znakového identifikátoru, který je převoditelný do podoby dvoudimenziálního nebo jednodimenziálního čárového kódu.

**Výklad:**

§ 4 provádí § 80 odst. 5 písm. b) ZL. Identifikátor elektronického receptu je podle § 80 odst. 2 ZL identifikační znak, kterým je elektronický recept označen; generuje jej výhradně systém eRecept, nikoli informační systém lékaře. Vyhláška stanoví jen jeho formu — alfanumerický znakový identifikátor převoditelný do jednodimenzionálního nebo dvoudimenzionálního čárového kódu; formát a technické parametry určuje provozní dokumentace (§ 3 odst. 5 písm. b)). Znaková podoba umožňuje sdělení identifikátoru textovou zprávou, e-mailem či ústně, kódová podoba strojové načtení v lékárně.

Způsoby předání stanoví přímo zákon: pacient dostane identifikátor bezplatně, a nezvolí-li jinak, prostřednictvím listinného formuláře; může si zvolit zaslání e-mailem nebo textovou zprávou přes centrální úložiště, datovou zprávu přes aplikaci systému eRecept nebo — po dohodě s lékařem — zaslání přes informační systém lékaře (§ 80 odst. 4 ZL). Zvolený způsob je součástí požadavku na vytvoření receptu (§ 5 odst. 1 písm. b)). Předání nesmí zvýhodňovat konkrétní lékárnu a identifikátor nesmí být doprovázen sdělením reklamní povahy (§ 80 odst. 4 a 7 ZL). Nezajištění předání identifikátoru je přestupkem poskytovatele (§ 103 odst. 9 písm. e) ZL), předání za úplatu přestupkem lékaře (§ 108 odst. 1 písm. i) ZL).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický pacient předloží v lékárně vytištěný formulář s identifikátorem, čárový kód je však poškozený a nelze jej načíst.

**2. Právní otázka.** Lze výdej uskutečnit podle znakové podoby identifikátoru?

**3. Použitelné právo.** § 4; § 80 odst. 2 až 4 a § 81g odst. 2 písm. a) ZL (výdej na základě elektronického receptu ověřeného pomocí identifikátoru).

**4. Subsumpce.** Kód je jen převedenou podobou téhož alfanumerického identifikátoru; ověření receptu v systému eRecept lze provést i ručním zadáním znaků.

**5. Řešení.** Farmaceut zadá znakový identifikátor a recept ověří v systému; výdej je přípustný.

**6. Varianty.** (a) Pacient sdělí identifikátor z textové zprávy — postup je stejný. (b) Formulář nese reklamu konkrétní lékárny — porušení § 80 odst. 4 a 7 ZL, výdej však na platnost receptu nemá vliv.

#### G. Protiargumenty a rizika

- *„Bez čárového kódu nelze vydat.“* — Vyhláška chápe kód jen jako převoditelnou podobu identifikátoru.
- *Riziko:* sdílení identifikátoru třetí osobou umožní výdej jiné osobě; ZL připouští výdej i jiné osobě než pacientovi, farmaceut však při pochybnostech postupuje podle § 83 odst. 4 ZL.

#### H. Praktický závěr

Identifikátor je klíčem k receptu: generuje jej systém, má znakovou i kódovou podobu a předává se bezplatně zvoleným způsobem bez reklamy.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Byl identifikátor vygenerován systémem eRecept?
- [ ] Byl předán způsobem zvoleným pacientem a bezplatně?
- [ ] Neobsahovalo předání reklamní sdělení nebo zvýhodnění lékárny?

**Typicky rozhodné podklady:** potvrzení o vytvoření receptu (§ 6 odst. 3), formulář s identifikátorem, záznam o zvoleném způsobu doručení.

### § 5 — Rozsah údajů potřebných pro vytvoření elektronického receptu a jeho náležitosti

> **§ 5 — Rozsah údajů potřebných pro vytvoření elektronického receptu a jeho náležitosti**
>
> (1) V požadavku se o elektronickém receptu uvádí
>
> - a) doba platnosti elektronického receptu,
>
> - b) způsob doručení identifikátoru elektronického receptu pacientovi; je-li zvolen způsob zaslání identifikátoru prostřednictvím systému eRecept textovou zprávou nebo prostřednictvím elektronické pošty, pak musí požadavek obsahovat rovněž telefonní číslo nebo adresu elektronické pošty, kam má být identifikátor doručen,
>
> - c) příznak
>
> - 1. „opakovací recept“ s uvedením celkového počtu výdejů v případě, že jde o elektronický recept s předepsaným léčivým přípravkem, jehož výdej se má opakovat (dále jen „opakovací recept“); opakovaný výdej nelze použít u léčivých přípravků obsahujících návykovou látku podle právního předpisu upravujícího zacházení s návykovými látkami3), u léčivých přípravků označených příznakem „omezená dostupnost“ podle § 33b zákona o léčivech nebo u léčivých přípravků obsahujících látku kategorie 1 podle přímo použitelného předpisu Evropské unie upravujícího prekursory drog4),
>
> - 2. „neodkladná péče“, je-li léčivý přípravek předepsán na účet veřejného zdravotního pojištění nesmluvním lékařem5) v rámci jím poskytnuté neodkladné péče,
>
> - 3. „pohotovost“, jde-li o recept vystavený lékařskou pohotovostní službou nebo pohotovostní službou v oboru zubního lékařství,
>
> - 4. „ad usum proprium“ nebo „pro potřebu rodiny“ v případě, že jde o požadavek lékaře uvedeného v § 2 odst. 1 písm. b),
>
> - 5. „vysoce návyková látka“, jde-li o recept na léčivý přípravek s obsahem návykové látky uvedené v příloze č. 1 nebo 5 nařízení vlády o seznamech návykových látek, která současně není uvedena v příloze č. 8 nařízení vlády o seznamech návykových látek,
>
> - d) číslo schválené žádanky o schválení a výši schválené úhrady, jestliže je úhrada některého z předepsaných léčivých přípravků vázána na schválení revizním lékařem příslušné zdravotní pojišťovny.
>
> (2) V požadavku se ve vztahu k pacientovi, kterému je léčivý přípravek předepisován, uvádí
>
> - a) označení zdravotní pojišťovny pacienta číselným kódem, pokud má být léčivý přípravek hrazen z veřejného zdravotního pojištění5), nebo příznak, že úhrada léčivého přípravku vyplývá pro Ministerstvo zdravotnictví z mezinárodní smlouvy nebo z jiného právního předpisu6),
>
> - b) jméno, popřípadě jména, příjmení a adresa místa trvalého pobytu pacienta, a nemá-li trvalý pobyt, adresa bydliště pacienta,
>
> - c) telefonní číslo pacienta, nelze-li jej uvést, pak adresu místa, kde se pacient zdržuje,
>
> - d) číslo pojištěnce5), bylo-li přiděleno; pokud číslo pojištěnce pacientovi nebylo přiděleno, nebo nelze-li z čísla pojištěnce určit jeho věk, datum narození pacienta,
>
> - e) jde-li o pacienta mladšího 7 let věku, uvede lékař jeho hmotnost v kg v případě, že tato není přiměřená jeho věku,
>
> - f) adresa vazební věznice, do níž byla osoba vzata, jde-li o osobu ve výkonu vazby,
>
> - g) adresa věznice nebo ústavu zabezpečovací detence, do níž byla osoba umístěna, jde-li o osobu ve výkonu trestu odnětí svobody nebo zabezpečovací detence, a
>
> - h) identifikátor pacienta19).
>
> (3) V požadavku se ve vztahu k předepisovanému léčivému přípravku uvádí
>
> - a) identifikace léčivého přípravku
>
> - 1. kódem přiděleným Ústavem, pod nímž je léčivý přípravek registrován nebo který mu byl přidělen,
>
> - 2. chráněným názvem, pod nímž byl léčivý přípravek registrován7), lékovou formou, sílou a velikostí balení, nebo
>
> - 3. mezinárodním nechráněným názvem léčivé látky doporučeným Světovou zdravotnickou organizací s uvedením požadované lékové formy, síly a množství požadované lékové formy,
>
> - b) v případě připravovaného léčivého přípravku jeho identifikace lékopisným názvem nebo jeho synonymem nebo jeho zkratkou uvedenou v Českém lékopisu8) nebo názvem léčivé nebo pomocné látky uvedené v seznamu stanoveném jiným právním předpisem9) nebo názvem látky, k jejímuž použití bylo vydáno povolení Ministerstvem zdravotnictví podle zákona o léčivech, a to i pro jeho jednotlivé složky se současným uvedením požadovaného množství v gramech, v případě použití jiné jednotky se tato jednotka uvede,
>
> - c) hlavní diagnóza vážící se k předepisovanému léčivému přípravku, jestliže je předepisujícím lékařem požadována zvýšená úhrada nebo je předepisován vysoce inovativní přípravek nebo individuálně připravovaný léčivý přípravek s obsahem konopí pro léčebné použití, a to v podobě číselné diagnózy podle Mezinárodního statistického klasifikačního seznamu nemocí a přidružených zdravotních problémů,
>
> - d) počet balení nebo dávek; v případě předepisování léčivého přípravku na účet veřejného zdravotního pojištění může elektronický recept obsahovat více než jedno balení jednoho druhu léčivého přípravku pro zajištění léčby pacienta do jeho další kontrolní návštěvy u ošetřujícího lékaře, nejdéle však na dobu 3 měsíců,
>
> - e) pokyny k použití léčivého přípravku,
>
> - f) způsob úhrady léčivého přípravku, a to uvedením slov
>
> - 1. „hradí pacient“, jestliže léčivý přípravek nemá být hrazen z veřejného zdravotního pojištění5), nebo v případě, že předepisující lékař nemá smlouvu se zdravotní pojišťovnou pacienta5), pokud nejde o neodkladnou péči,
>
> - 2. „základní úhrada“, jestliže léčivý přípravek má být hrazen z veřejného zdravotního pojištění,
>
> - 3. „zvýšená úhrada“, jestliže je předepisujícím lékařem požadována u léčivého přípravku, který ji má stanovenou podle jiného právního předpisu5),
>
> - 4. „hradí zaměstnavatel pacienta“,
>
> - 5. „základní úhrada s doplatkem zaměstnavatele“, nebo
>
> - 6. „zvýšená úhrada s doplatkem zaměstnavatele“,
>
> - g) příznak
>
> - 1. „nezaměňovat“, jestliže předepisující lékař trvá na vydání předepsaného léčivého přípravku,
>
> - 2. „překročení“, jde-li o záměrné překročení dávkování stanoveného Českým lékopisem8) nebo dávkování nebo indikace uvedené v souhrnu údajů o přípravku10),
>
> - 3. „neregistrovaný LP“, jde-li o předepsání neregistrovaného léčivého přípravku.
>
> (4) V požadavku se ve vztahu k předepisujícímu lékaři a poskytovateli zdravotních služeb uvádí
>
> - a) identifikační údaje poskytovatele zdravotních služeb v rozsahu
>
> - 1. jméno, popřípadě jména, příjmení lékaře, adresa včetně telefonního čísla, místo poskytování zdravotních služeb, název pracoviště a identifikační číslo přidělené zdravotní pojišťovnou, bylo-li zdravotní pojišťovnou přiděleno, jde-li o fyzickou podnikající osobu, nebo
>
> - 2. název nebo obchodní firmu, sídlo včetně telefonního čísla, místo poskytování zdravotních služeb, název pracoviště a identifikační číslo přidělené zdravotní pojišťovnou, pokud má se zdravotní pojišťovnou uzavřenu smlouvu, jde-li o právnickou osobu,
>
> - b) jméno, popřípadě jména, a příjmení předepisujícího lékaře, jestliže zdravotní péče byla poskytnuta u poskytovatele zdravotních služeb, který je právnickou osobou nebo podnikající fyzickou osobou,
>
> - c) jméno, popřípadě jména, příjmení, adresa místa pobytu včetně telefonního čísla předepisujícího lékaře, jde-li o lékaře uvedeného v § 2 odst. 1 písm. b).
>
> (5) V případě požadavku na vytvoření elektronického receptu na léčivý přípravek, jehož úhrada z veřejného zdravotního pojištění je z hlediska odbornosti předepisujícího lékaře omezena5), a který je vystavený lékařem jiné odbornosti, obsahuje požadavek také jméno, popřípadě jména, příjmení, identifikační číslo přidělené zdravotní pojišťovnou a odbornost lékaře, který předpis léčivého přípravku doporučil; doporučení odborného lékaře musí být nejpozději v den předepsání léčivého přípravku založeno ve zdravotnické dokumentaci pacienta.
>
> (6) Požadavek na vytvoření elektronického receptu nesmí obsahovat více než 2 druhy léčivých přípravků. Požadavek na vytvoření elektronického receptu na léčivý přípravek s obsahem návykové látky uvedené v příloze č. 1 nebo 5 nařízení vlády o seznamech návykových látek, která současně není uvedena v příloze č. 8 nařízení vlády o seznamech návykových látek, nesmí obsahovat více než jeden druh léčivého přípravku.
>
> (7) Požadavek na vytvoření opakovacího receptu může obsahovat 2 druhy léčivých přípravků pouze v případě, pokud je počet opakování u obou druhů léčivých přípravků stejný.

**Výklad:**

#### Systematika a zákonný podklad

§ 5 je obsahovým jádrem elektronického předepisování a provádí § 80 odst. 5 písm. f) ZL (rozsah údajů a náležitosti elektronického receptu). Údaje jsou rozděleny do čtyř bloků — o receptu (odst. 1), o pacientovi (odst. 2), o léčivém přípravku (odst. 3), o lékaři a poskytovateli (odst. 4) — a doplněny zvláštním údajem při omezení úhrady podle odbornosti (odst. 5) a limity počtu druhů přípravků (odst. 6 a 7). Význam úplnosti plyne z § 80 odst. 3 ZL: systém eRecept vytvoří elektronický recept jen tehdy, obsahuje-li požadavek všechny stanovené údaje.

#### Údaje o receptu (odst. 1)

**Písm. a) a b).** Doba platnosti (navazuje na § 9) a způsob doručení identifikátoru; při zaslání textovou zprávou nebo e-mailem přes systém eRecept je třeba uvést telefonní číslo nebo e-mailovou adresu (srov. § 80 odst. 4 ZL).

**Písm. c) — příznaky.**
- *Bod 1 „opakovací recept“* s celkovým počtem výdejů. Opakovaný výdej je vyloučen u přípravků obsahujících návykovou látku (poznámka pod čarou č. 3 odkazuje na § 2 písm. a) NLZ; v místním znění NLZ je definice návykových látek v § 2 odst. 1 písm. a)), u přípravků s příznakem „omezená dostupnost“ podle § 33b ZL a u přípravků obsahujících látku kategorie 1 podle nařízení Evropského parlamentu a Rady (ES) č. 273/2004 o prekursorech drog (poznámka pod čarou č. 4; nařízení je v místní sbírce předpisů EU v anglickém znění, kategorie 1 je vymezena v jeho příloze I; komentář obsah seznamu nerozvádí). Vyloučení u návykových látek a látek kategorie 1 kopíruje zákonný zákaz v § 80 odst. 8 ZL. Vyloučení u přípravků s „omezenou dostupností“ doplnila vyhláška č. 458/2023 Sb. (čl. I bod 1; v místní sbírce s účinností od 1. 1. 2024) a v ZL výslovný protějšek nemá. *Výkladová otázka:* zda jde ještě o „náležitost“ elektronického receptu ve smyslu § 80 odst. 5 písm. f) ZL, nebo o věcné omezení předepisování vyžadující výslovný zákonný podklad; v prospěch souladu lze uvést účel § 33b ZL (ochrana dostupnosti přípravku) a navazující § 80 odst. 9 ZL.
- *Bod 2 „neodkladná péče“* — předepsání na účet veřejného zdravotního pojištění nesmluvním lékařem v rámci jím poskytnuté neodkladné péče (pojem neodkladné péče vymezuje § 5 odst. 1 písm. a) zákona č. 372/2011 Sb., o zdravotních službách).
- *Bod 3 „pohotovost“* — recept lékařské pohotovostní služby nebo pohotovostní služby v oboru zubního lékařství (srov. § 2 odst. 2 písm. j) zákona o zdravotních službách).
- *Bod 4 „ad usum proprium“ / „pro potřebu rodiny“* — u lékaře podle § 2 odst. 1 písm. b).
- *Bod 5 „vysoce návyková látka“* — přípravek s návykovou látkou z přílohy č. 1 nebo 5 nařízení vlády č. 463/2013 Sb., o seznamech návykových látek, která současně není v příloze č. 8; doplněn vyhláškou č. 522/2021 Sb. (čl. I bod 4; účinnost 1. 1. 2022). Příznak má důsledky pro dobu platnosti (§ 9 odst. 2) a počet druhů (odst. 6 věta druhá).

**Písm. d).** Je-li úhrada vázána na schválení revizním lékařem zdravotní pojišťovny, uvede se číslo schválené žádanky a výše schválené úhrady.

#### Údaje o pacientovi (odst. 2)

Uvádí se kód zdravotní pojišťovny, má-li být přípravek hrazen z veřejného zdravotního pojištění, nebo příznak, že úhrada vyplývá pro Ministerstvo zdravotnictví z mezinárodní smlouvy nebo jiného právního předpisu (písm. a)). Poznámka pod čarou č. 6 odkazuje na § 83 zákona č. 373/2011 Sb., o specifických zdravotních službách; v místní konsolidaci tohoto zákona (účinné od 1. 11. 2026) upravuje § 83 výkon ochranného léčení obecně, zatímco úhradu nákladů ochranného léčení u osob, které nejsou účastníky veřejného zdravotního pojištění, státem z kapitoly ministerstva upravuje § 89 odst. 1 — odkaz je třeba číst obsahově a jde o místo k ověření. Dále se uvádí jméno, příjmení a adresa trvalého pobytu (jinak bydliště), telefonní číslo (jinak adresa, kde se pacient zdržuje), číslo pojištěnce nebo datum narození, u dítěte mladšího 7 let hmotnost v kg, není-li přiměřená věku, adresa vazební věznice, věznice nebo ústavu zabezpečovací detence u osob ve výkonu vazby, trestu nebo detence (písm. b) až g)) a identifikátor pacienta (písm. h)) ve smyslu § 2 odst. 2 zákona o elektronizaci zdravotnictví (poznámka pod čarou č. 19). Písm. h) doplnila vyhláška č. 260/2024 Sb. (čl. I bod 2) s účinností od 1. 1. 2026.

#### Údaje o léčivém přípravku (odst. 3)

**Identifikace (písm. a) a b)).** Registrovaný přípravek se identifikuje kódem přiděleným Ústavem, chráněným názvem s lékovou formou, silou a velikostí balení (poznámka pod čarou č. 7 odkazuje na § 32 ZL o rozhodnutí o registraci), nebo mezinárodním nechráněným názvem léčivé látky doporučeným Světovou zdravotnickou organizací s lékovou formou, silou a množstvím; dnešní znění písm. a) stanovila vyhláška č. 458/2023 Sb. (čl. I bod 2). Při předepsání nechráněným názvem informuje lékárna pacienta o odpovídajících přípravcích (§ 83 odst. 2 ZL). Připravovaný přípravek se identifikuje lékopisným názvem, synonymem či zkratkou z Českého lékopisu (poznámka pod čarou č. 8 — § 11 písm. d) ZL), názvem látky ze seznamu podle vyhlášky č. 85/2008 Sb. (poznámka pod čarou č. 9; v místní sbírce platná, konsolidace účinná od 1. 1. 2026) nebo názvem látky, k jejímuž použití vydalo povolení ministerstvo (srov. § 11 písm. b) ZL), s množstvím v gramech, případně v jiné uvedené jednotce.

**Diagnóza (písm. c)).** Hlavní diagnóza v číselné podobě podle Mezinárodního statistického klasifikačního seznamu nemocí se uvádí jen při požadavku na zvýšenou úhradu, u vysoce inovativního přípravku a u individuálně připravovaného přípravku s obsahem konopí pro léčebné použití.

**Množství (písm. d)).** Počet balení nebo dávek; na účet veřejného zdravotního pojištění lze předepsat více balení jednoho druhu k zajištění léčby do další kontrolní návštěvy, nejdéle na 3 měsíce.

**Pokyny a úhrada (písm. e) a f)).** Pokyny k použití a způsob úhrady jedním ze šesti slovních vyjádření: „hradí pacient“, „základní úhrada“, „zvýšená úhrada“, „hradí zaměstnavatel pacienta“, „základní úhrada s doplatkem zaměstnavatele“, „zvýšená úhrada s doplatkem zaměstnavatele“. „Hradí pacient“ se uvede i tehdy, nemá-li lékař smlouvu se zdravotní pojišťovnou pacienta, nejde-li o neodkladnou péči. Varianty s úhradou zaměstnavatelem vyhláška blíže nevymezuje.

**Příznaky (písm. g)).** „Nezaměňovat“ — lékař trvá na vydání předepsaného přípravku, takže lékárna smí vydat jen jej (§ 83 odst. 2 ZL); „překročení“ — záměrné překročení dávkování podle Českého lékopisu nebo dávkování či indikace podle souhrnu údajů o přípravku (poznámka pod čarou č. 10 — § 3 odst. 1 ZL); „neregistrovaný LP“.

#### Údaje o lékaři a poskytovateli (odst. 4)

Identifikační údaje poskytovatele se liší podle toho, zda jde o podnikající fyzickou osobu (jméno lékaře, adresa s telefonem, místo poskytování, název pracoviště, identifikační číslo přidělené zdravotní pojišťovnou), nebo o právnickou osobu (název či obchodní firma, sídlo s telefonem, místo poskytování, název pracoviště, identifikační číslo při smlouvě se zdravotní pojišťovnou). U právnické osoby a podnikající fyzické osoby se uvádí i jméno předepisujícího lékaře (písm. b)), u lékaře podle § 2 odst. 1 písm. b) jeho jméno a adresa pobytu s telefonem (písm. c)). Písm. d) bylo zrušeno vyhláškou č. 522/2021 Sb. (čl. I bod 5); na zrušené písmeno přesto dosud odkazuje § 14 odst. 1 písm. d) („elektronický podpis předepisujícího lékaře podle § 5 odst. 4 písm. d)“) — odkaz na neexistující ustanovení je třeba číst obsahově (podpis elektronických dat upravuje § 3 odst. 4).

#### Doporučení odborného lékaře (odst. 5)

Je-li úhrada přípravku z veřejného zdravotního pojištění omezena odborností předepisujícího lékaře a předepisuje jej lékař jiné odbornosti, uvede se jméno, identifikační číslo a odbornost doporučujícího lékaře; doporučení musí být nejpozději v den předepsání založeno ve zdravotnické dokumentaci pacienta. Jde o hmotněprávní podmínku hrazeného předepsání, jejíž splnění lze ověřit jen ze zdravotnické dokumentace (§ 53 zákona o zdravotních službách; srov. vyhlášku č. 444/2024 Sb., o zdravotnické dokumentaci).

#### Limity počtu druhů (odst. 6 a 7)

Požadavek smí obsahovat nejvýše 2 druhy léčivých přípravků; původní limit jednoho druhu nahradila vyhláška č. 53/2020 Sb. (čl. I bod 1; účinnost 1. 3. 2020). Recept s „vysoce návykovou látkou“ smí obsahovat jen jeden druh (věta druhá doplněná vyhláškou č. 522/2021 Sb., čl. I bod 6). Opakovací recept smí obsahovat 2 druhy jen při stejném počtu opakování u obou (odst. 7 doplněný vyhláškou č. 53/2020 Sb., čl. I bod 2). Pro listinný recept platí od 1. 6. 2020 limit jednoho druhu (§ 13 odst. 1).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický praktický lékař chce chronickému pacientovi předepsat na jeden elektronický recept antihypertenzivum jako opakovací recept se 3 výdeji, statin se 2 výdeji a třetí přípravek k jednorázovému výdeji; vše na účet veřejného zdravotního pojištění.

**2. Právní otázka.** Lze vše předepsat jedním požadavkem a jak správně nastavit příznaky?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 5 odst. 1 písm. c) bod 1, odst. 3 písm. d), odst. 6 a 7.
- *Související ustanovení téhož předpisu:* § 9 odst. 3 (platnost opakovacího receptu).
- *Související předpisy:* § 80 odst. 3 a 8 ZL; § 33b ZL.

**4. Subsumpce.** Tři druhy překračují limit 2 druhů (odst. 6). Kombinace dvou přípravků na opakovacím receptu s rozdílným počtem výdejů odporuje odst. 7.

**5. Řešení.** Lékař vystaví samostatné recepty — např. opakovací recept s jedním druhem a 3 výdeji, další opakovací recept se 2 výdeji a samostatný recept na třetí přípravek; případně sjednotí počet opakování. Neúplný či odporující požadavek nevede k vytvoření receptu (§ 80 odst. 3 ZL).

**6. Varianty.** (a) Jeden přípravek obsahuje vysoce návykovou látku — opakovací recept je vyloučen, recept smí obsahovat jen tento jeden druh a nese příznak „vysoce návyková látka“. (b) Antihypertenzivum je označeno příznakem „omezená dostupnost“ — opakovaný výdej je vyloučen a systém eRecept lékaři předá údaje o dostupnosti přípravku v lékárnách (§ 80 odst. 9 ZL). (c) Přípravek je hrazen jen při předepsání specialistou — praktik musí uvést údaje doporučujícího lékaře a doporučení založit do dokumentace nejpozději v den předepsání (odst. 5).

#### G. Protiargumenty a rizika

- *Zákaz opakovaného výdeje u „omezené dostupnosti“* nemá v ZL výslovný protějšek — výkladová otázka mezí zmocnění (viz výše).
- *Odkazy na posunutá nebo zrušená ustanovení* (poznámka pod čarou č. 6, § 14 odst. 1 písm. d) ve vztahu ke zrušenému odst. 4 písm. d)) je nutno číst obsahově.
- *Doporučení specialisty* založené do dokumentace až po dni předepsání podmínku odst. 5 nesplňuje; podmínka hrazeného předepsání pak není splněna.
- *Varianty úhrady zaměstnavatelem* nejsou ve vyhlášce blíže vymezeny; jejich podklad je třeba hledat mimo vyhlášku.

#### H. Praktický závěr

§ 5 definuje úplný požadavek; chybějící nebo rozporný údaj znamená, že elektronický recept nevznikne. Pozornost vyžadují zejména příznaky a limity druhů.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Obsahuje požadavek všechny údaje odst. 1 až 4 (včetně identifikátoru pacienta od 1. 1. 2026)?
- [ ] Je správně zvolen příznak a není opakovací recept vyloučen?
- [ ] Je dodržen limit 2 druhů, u vysoce návykové látky 1 druhu, a u opakovacího receptu stejný počet opakování?
- [ ] U více balení — nepřesahuje léčba 3 měsíce?
- [ ] Je doloženo doporučení odborného lékaře (odst. 5)?

**Typicky rozhodné podklady:** požadavek a potvrzení ze systému eRecept, zdravotnická dokumentace, rozhodnutí o úhradě, schválená žádanka revizního lékaře.

### § 6 — Způsob zasílání požadavků na vytvoření elektronického receptu

> **§ 6 — Způsob zasílání požadavků na vytvoření elektronického receptu**
>
> (1) Požadavek na vytvoření elektronického receptu zasílá předepisující lékař systému eRecept s uvedením údajů podle § 5, a to způsobem podle § 3.
>
> (2) Systém eRecept po přijetí souboru dat nezbytných pro vytvoření elektronického receptu vytvoří elektronický recept a přidělí mu identifikátor elektronického receptu.
>
> (3) Systém eRecept obratem zašle předepisujícímu lékaři prostřednictvím jeho informačního systému, webové nebo mobilní aplikace potvrzení o vytvoření elektronického receptu, jeho zpracování a uložení. Součástí zaslaného potvrzení je identifikátor přidělený danému elektronickému receptu podle odstavce 2 a informace o tom, zda došlo k úspěšnému ztotožnění pacienta vůči registru obyvatel.

**Výklad:**

§ 6 provádí § 80 odst. 5 písm. c) ZL a popisuje životní cyklus vzniku elektronického receptu ve třech krocích: (1) předepisující lékař zašle požadavek s údaji podle § 5 způsobem podle § 3; (2) systém eRecept po přijetí dat vytvoří elektronický recept a přidělí mu identifikátor; (3) systém „obratem“ zašle lékaři potvrzení o vytvoření, zpracování a uložení receptu, jehož součástí je identifikátor a informace, zda došlo k úspěšnému ztotožnění pacienta vůči registru obyvatel. Ustanovení odpovídá § 80 odst. 2 a 3 ZL, podle něhož systém obratem a bezplatně sdělí lékaři identifikátor, a požaduje-li to pacient, i jemu.

Potvrzení má pro lékaře důkazní význam: teprve jím je doloženo, že recept vznikl. Bez něj lékař nemůže pacientovi identifikátor předat. Z toho, že potvrzení obsahuje informaci o (ne)úspěšném ztotožnění, lze dovodit, že úspěšné ztotožnění vůči registru obyvatel podle zákona č. 111/2009 Sb., o základních registrech, není podmínkou vytvoření receptu (typicky cizinci); má však význam pro následné propojení s lékovým záznamem pacienta. Lhůtu „obratem“ vyhláška nekvantifikuje; jde o technický požadavek na okamžitou odezvu systému.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický lékař odešle požadavek na elektronický recept pro turistu ze třetího státu ošetřeného jako samoplátce. Potvrzení dorazí s informací, že ztotožnění vůči registru obyvatel neproběhlo. Při dalším pokusu u jiného pacienta potvrzení nedorazí vůbec, protože systém eRecept je nedostupný.

**2. Právní otázka.** Vznikl recept v prvním případě? Jak postupovat ve druhém?

**3. Použitelné právo.** § 6 odst. 2 a 3; § 80 odst. 3 ZL; § 81f odst. 7 až 9 ZL.

**4. Subsumpce.** V prvním případě systém recept vytvořil a identifikátor přidělil; neúspěšné ztotožnění vznik receptu nevylučuje. Ve druhém případě potvrzení chybí, recept tedy nevznikl a identifikátor nelze předat.

**5. Řešení.** Turista obdrží identifikátor obvyklým způsobem. U druhého pacienta, vyžaduje-li to jeho zdravotní stav, lze vystavit recept v listinné podobě z prokazatelných technických důvodů (výpadek služeb webového rozhraní centrálního úložiště, § 81f odst. 8 písm. d) ZL) a na receptu uvést důvod (§ 81f odst. 9 ZL).

**6. Varianty.** (a) Potvrzení dorazí se zpožděním po vystavení listinného receptu — hrozí duplicitní předpis; lékař by měl elektronický recept zrušit podle § 8 (chybné zaslání dat). (b) Pacient zvolil zaslání identifikátoru textovou zprávou — systém jej zašle i pacientovi (§ 80 odst. 3 ZL).

#### G. Protiargumenty a rizika

- *„Odeslal jsem požadavek, recept tedy existuje.“* — Rozhodující je vytvoření systémem a potvrzení; samotné odeslání nestačí.
- *Riziko duplicit* při výpadcích a opakovaném odesílání; je vhodné uchovávat potvrzení a identifikátory.

#### H. Praktický závěr

Elektronický recept vzniká vytvořením v systému eRecept, které je doloženo potvrzením s identifikátorem.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Byl požadavek zaslán s údaji podle § 5 a způsobem podle § 3?
- [ ] Bylo doručeno potvrzení s identifikátorem?
- [ ] Jaký byl výsledek ztotožnění pacienta?
- [ ] Nevznikl při výpadku duplicitní listinný recept?

**Typicky rozhodné podklady:** potvrzení o vytvoření receptu, záznamy žurnálu činností, doklad o výpadku systému.

### § 7 — Změna elektronického receptu

> **§ 7 — Změna elektronického receptu**
>
> (1) Předepisující lékař může za účelem opravy údajů na elektronickém receptu provést změnu elektronického receptu uloženého v do systému eRecept, u něhož bylo systémem eRecept potvrzeno jeho vytvoření, pokud nebyl do systému eRecept zaslán záznam o výdeji léčivého přípravku, o zahájení přípravy nebo o zahájení výdeje léčivého přípravku nebo neuplynula doba platnosti elektronického receptu.
>
> (2) Požadavek na změnu elektronického receptu zasílá předepisující lékař systému eRecept s uvedením identifikátoru elektronického receptu, ke kterému se změna vztahuje, a údaje, který je měněn; v případě změny týkající se předepsaného léčivého přípravku je součástí požadavku informace o provedení změny. V případě změny týkající se předepsaného léčivého přípravku, o které nebyl pacient předepisujícím lékařem informován, uvede lékař odůvodnění pro potřeby vydávajícího farmaceuta. Po vytvoření elektronického receptu nelze v elektronickém receptu změnit identifikaci předepisujícího lékaře, poskytovatele zdravotních služeb a datum jeho vystavení.
>
> (3) Informace o změně údajů elektronického receptu systém eRecept uloží a obratem zašle předepisujícímu lékaři prostřednictvím jeho informačního systému, webové nebo mobilní aplikace potvrzení o provedení požadované změny elektronického receptu.

**Výklad:**

#### Podmínky změny (odst. 1)

Změnu může provést jen předepisující lékař a jen „za účelem opravy údajů“ — nejde o nástroj k novému předepsání. Recept musí být uložen v systému a jeho vytvoření potvrzeno (§ 6 odst. 3). Vyhláška č. 522/2021 Sb. (čl. I bod 7) nahradila slovo „zaslaného“ slovy „uloženého v“ a slovo „přijetí“ slovem „vytvoření“; v citovaném znění tak vzniklo spojení „uloženého v do systému eRecept“, které je legislativně technickou vadou, smysl (recept uložený v systému eRecept) je však zřejmý.

Časové podmínky: změna je možná, „pokud nebyl do systému eRecept zaslán záznam o výdeji léčivého přípravku, o zahájení přípravy nebo o zahájení výdeje léčivého přípravku nebo neuplynula doba platnosti“. *Výkladová otázka:* doslovně by spojka „nebo“ připouštěla změnu i po výdeji, dokud trvá platnost. Účelu ustanovení i vazbě na výdej odpovídá výklad, podle něhož musí být obě podmínky splněny kumulativně — dosud nebyl zaslán žádný z uvedených záznamů a současně neuplynula doba platnosti.

#### Obsah požadavku (odst. 2)

Požadavek obsahuje identifikátor receptu a měněný údaj; týká-li se změna předepsaného přípravku, je jeho součástí informace o provedení změny. Nebyl-li pacient o změně přípravku informován, uvede lékař odůvodnění pro vydávajícího farmaceuta. Nezměnitelné jsou identifikace předepisujícího lékaře, poskytovatele a datum vystavení — tyto údaje fixují původce a časový počátek platnosti (§ 9). Změnu identity pacienta vyhláška výslovně nevylučuje; protože však nejde o „opravu“, ale o jiný předpis, je namístě zrušení podle § 8 a nový recept.

#### Potvrzení (odst. 3) a vztah k opravám farmaceutem

Systém změnu uloží a obratem ji potvrdí. Od změny lékařem je třeba odlišit doplnění či opravu údajů vydávajícím farmaceutem podle § 81g odst. 4 ZL (zejména v souvislosti se záměnou přípravku, číslem pojištěnce a kódem zdravotní pojišťovny).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický lékař po odchodu pacienta zjistí, že na elektronickém receptu uvedl sílu 10 mg místo 5 mg. Pacient do lékárny dosud nedošel.

**2. Právní otázka.** Může lékař recept opravit a co musí sdělit farmaceutovi?

**3. Použitelné právo.** § 7 odst. 1 až 3; § 6 odst. 3; § 81g odst. 4 ZL.

**4. Subsumpce.** Jde o opravu údaje o přípravku; vytvoření bylo potvrzeno, žádný záznam o výdeji či zahájení přípravy nebo výdeje nebyl zaslán a platnost trvá.

**5. Řešení.** Lékař zašle požadavek se změnou síly a informací o provedení změny. Protože pacienta o změně neinformoval, uvede odůvodnění pro farmaceuta. Identifikátor se nemění, pacient jej uplatní beze změny.

**6. Varianty.** (a) Lékárna již zaslala záznam o zahájení výdeje — změna (i zrušení podle § 8) není možná; lékař kontaktuje lékárnu, farmaceut má při pochybnostech o věrohodnosti postupovat podle § 83 odst. 4 ZL. (b) Lékař chce změnit datum vystavení, aby prodloužil platnost — vyloučeno (odst. 2 věta třetí); dobu platnosti lze nastavit jen v rámci § 9.

#### G. Protiargumenty a rizika

- *Doslovný výklad „nebo“* v odst. 1 by umožnil měnit už vydaný recept; takový výklad odporuje účelu a evidenční funkci systému.
- *Změna místo nového předpisu* — zásadní změny (jiný přípravek, jiný pacient) je bezpečnější řešit zrušením a novým receptem.
- *Chybějící odůvodnění* pro farmaceuta při neinformovaném pacientovi může vést k pochybnostem při výdeji.

#### H. Praktický závěr

Změna slouží k opravě údajů na receptu, který dosud nebyl vydán a je platný; původce a datum vystavení měnit nelze.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jde o opravu údajů, nikoli nové předepsání?
- [ ] Bylo vytvoření potvrzeno a nebyl zaslán záznam o výdeji, zahájení přípravy či výdeje?
- [ ] Trvá doba platnosti?
- [ ] Obsahuje požadavek identifikátor, měněný údaj a případně odůvodnění pro farmaceuta?

**Typicky rozhodné podklady:** požadavek na změnu a potvrzení, záznamy o stavu receptu, zdravotnická dokumentace.

### § 8 — Zrušení elektronického receptu

> **§ 8 — Zrušení elektronického receptu**
>
> (1) Elektronický recept vytvořený v systému eRecept může předepisující lékař zrušit v případě zjištění nových skutečností neznámých v době předepisování nebo v případě chybného zaslání strukturovaných dat za účelem vytvoření elektronického receptu do systému eRecept, pokud nebyl do systému eRecept zaslán záznam o výdeji léčivého přípravku, o zahájení přípravy a o zahájení výdeje nebo neuplynula doba platnosti elektronického receptu.
>
> (2) Požadavek na zrušení elektronického receptu zasílá předepisující lékař systému eRecept, a to s identifikátorem elektronického receptu, který je rušen.
>
> (3) Elektronický recept, u kterého byl zaslán požadavek na zrušení, systém eRecept označí za zrušený a nelze na jeho základě uskutečnit výdej v lékárně.
>
> (4) Systém eRecept obratem zašle předepisujícímu lékaři prostřednictvím jeho informačního systému, webové nebo mobilní aplikace potvrzení o provedení zrušení elektronického receptu.

**Výklad:**

#### Důvody a podmínky zrušení (odst. 1)

Zrušit elektronický recept může jen předepisující lékař a jen ze dvou důvodů: (1) zjištění nových skutečností neznámých v době předepisování (např. dodatečně zjištěná alergie, interakce či výsledek vyšetření) a (2) chybné zaslání strukturovaných dat. Zákonný podklad má zrušení v § 80 odst. 2 ZL (elektronický recept je rušen v systému eRecept na základě požadavku lékaře) a v § 80 odst. 5 písm. c) a f) ZL.

Časová podmínka je formulována obdobně jako u změny, avšak se spojkou „a“ uvnitř výčtu: zrušení je možné, „pokud nebyl … zaslán záznam o výdeji léčivého přípravku, o zahájení přípravy a o zahájení výdeje nebo neuplynula doba platnosti“. *Výkladová otázka:* doslovně by zrušení bránil až souhrn všech tří záznamů a spojka „nebo“ by připouštěla zrušení i po výdeji. Účelu odpovídá výklad, že zrušení brání kterýkoli z uvedených záznamů a že musí současně trvat doba platnosti; vydaný přípravek zrušení receptu nevrátí.

#### Postup a účinky (odst. 2 až 4)

Požadavek obsahuje identifikátor rušeného receptu. Systém recept označí za zrušený a výdej na jeho základě již není možný; lékaři obratem zašle potvrzení. Informace o zrušení se promítá do ověřeného výstupu (§ 11 odst. 2 písm. c) bod 4) a pacient má k receptům přístup přes aplikaci (§ 81 odst. 3 písm. g) ZL). Povinnost lékaře pacienta o zrušení vyrozumět vyhláška výslovně nestanoví; s ohledem na důvody zrušení ji lze doporučit a zaznamenat do zdravotnické dokumentace.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická pediatrička předepíše dítěti antibiotikum. Druhý den jí laboratoř sdělí výsledek kultivace, z něhož plyne rezistence na předepsanou látku. Rodiče s receptem dosud v lékárně nebyli.

**2. Právní otázka.** Lze recept zrušit a jak zajistit nový předpis?

**3. Použitelné právo.** § 8 odst. 1 až 4; § 6 (nový recept); § 80 odst. 2 ZL.

**4. Subsumpce.** Výsledek kultivace je novou skutečností neznámou v době předepisování; žádný záznam o výdeji či zahájení výdeje nebyl zaslán a platnost trvá.

**5. Řešení.** Lékařka recept zruší, vystaví nový s vhodným přípravkem a rodičům předá nový identifikátor; o zrušení je informuje.

**6. Varianty.** (a) Rodiče už přípravek vyzvedli — zrušení není možné; lékařka je poučí o ukončení léčby a vystaví nový recept. (b) Jde o opakovací recept, na který již proběhl první výdej, a následně se objeví závažný nežádoucí účinek — doslovně zrušení zbývajících výdejů brání již zaslaný záznam o výdeji; jde o výkladovou otázku s praktickým bezpečnostním rozměrem (viz G).

#### G. Protiargumenty a rizika

- *Opakovací recept* — vyhláška nerozlišuje mezi prvním a dalšími výdeji; ochrana pacienta před dalším výdejem po nové skutečnosti tak závisí na výkladu „záznamu o výdeji“ (zda se vztahuje k jednotlivému výdeji, nebo ke všem). Do vyjasnění je vhodné kontaktovat pacienta i lékárnu.
- *Zrušení „preventivně“* bez nové skutečnosti či chyby v datech vyhláška nepřipouští; lze však zvážit změnu podle § 7.
- *Neinformovaný pacient* se o zrušení dozví až v lékárně.

#### H. Praktický závěr

Zrušení je vyhrazeno novým skutečnostem a chybám v datech a je možné jen do prvního záznamu o výdeji či zahájení přípravy nebo výdeje a za trvání platnosti.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je dán důvod zrušení (nová skutečnost, nebo chybně zaslaná data)?
- [ ] Nebyl zaslán záznam o výdeji, zahájení přípravy nebo výdeje a trvá platnost?
- [ ] Obsahoval požadavek identifikátor a bylo doručeno potvrzení?
- [ ] Byl pacient vyrozuměn a je postup zaznamenán v dokumentaci?

**Typicky rozhodné podklady:** potvrzení o zrušení, stav receptu v systému, výsledky vyšetření, zdravotnická dokumentace.

### § 9 — Doba platnosti elektronického receptu

> **§ 9 — Doba platnosti elektronického receptu**
>
> (1) Elektronický recept má platnost 14 kalendářních dnů počínaje dnem následujícím po dni jeho vystavení, neurčí-li předepisující lékař jinak, nejdéle však 1 rok.
>
> (2) Elektronický recept, který obsahuje příznak „vysoce návyková látka“, má platnost 14 kalendářních dnů počínaje dnem následujícím po dni jeho vystavení, neurčí-li předepisující lékař jinak, nejdéle však 30 kalendářních dnů.
>
> (3) Elektronický recept, který obsahuje příznak „opakovací recept“, má platnost 6 měsíců počínaje dnem po dni jeho vystavení, neurčí-li předepisující lékař jinak, nejdéle však 1 rok.
>
> (4) Elektronický recept, který obsahuje příznak „Neodkladná péče“ podle § 5 odst. 1 písm. c) bodu 2 nebo příznak „Pohotovost“ podle § 5 odst. 1 písm. c) bodu 3, má platnost nejdéle do konce prvního dne následujícího po dni jeho vystavení.
>
> (5) Není-li v lékárně k dispozici předepsaný počet balení léčivého přípravku a ani nemůže být urychleně obstarán, může farmaceut na základě požadavku zaslaného do systému eRecept prodloužit dobu platnosti elektronického receptu až o 14 kalendářních dnů.

**Výklad:**

#### Zákonný podklad a systematika

§ 9 provádí § 80 odst. 5 písm. f) ZL (doba platnosti elektronického receptu). Obecné pravidlo odst. 1 je modifikováno pro tři zvláštní příznaky (odst. 2 až 4); odst. 5 upravuje prodloužení platnosti farmaceutem. Před výdejem farmaceut dobu platnosti ověřuje (§ 82 odst. 1 ZL) a na neplatný předpis nelze vydat (§ 81g odst. 1 ZL: výdej na „platný lékařský předpis“). Pro listinný recept platí § 9 odst. 1 a 4 obdobně (§ 13 odst. 2).

#### Počítání lhůty

Platnost běží „počínaje dnem následujícím po dni jeho vystavení“ (u opakovacího receptu „počínaje dnem po dni jeho vystavení“ — věcně totéž). Recept vystavený 1. 3. bez určení jiné doby je tak platný od 2. 3. do 15. 3. včetně (14 kalendářních dnů). U šestiměsíční lhůty opakovacího receptu vyhláška způsob určení posledního dne výslovně nestanoví; v praxi jej určuje systém eRecept a v hraničních případech je to výkladovou otázkou.

#### Jednotlivé doby platnosti

- **Obecně (odst. 1):** 14 kalendářních dnů, neurčí-li lékař jinak, nejdéle 1 rok. Slovo „jinak“ směr odchylky neomezuje; strop je stanoven jen směrem nahoru, takže lze dovodit i možnost platnost zkrátit.
- **„Vysoce návyková látka“ (odst. 2):** 14 kalendářních dnů, neurčí-li lékař jinak, nejdéle 30 kalendářních dnů; odstavec vložila vyhláška č. 522/2021 Sb. (čl. I bod 8; účinnost 1. 1. 2022) a dosavadní odst. 2 až 4 přeznačila na 3 až 5.
- **„Opakovací recept“ (odst. 3):** 6 měsíců, neurčí-li lékař jinak, nejdéle 1 rok (dnešní formulace podle čl. I bodu 9 vyhlášky č. 522/2021 Sb.). Kombinace s vysoce návykovou látkou nepřichází v úvahu, neboť opakovaný výdej je u návykových látek vyloučen (§ 5 odst. 1 písm. c) bod 1).
- **„Neodkladná péče“ a „pohotovost“ (odst. 4):** nejdéle do konce prvního dne následujícího po dni vystavení; lékař platnost prodloužit nemůže („nejdéle“). Krátká platnost odpovídá povaze akutního ošetření mimo běžnou péči.

#### Antibiotika

Vyhláška nemá zvláštní dobu platnosti pro antibiotika. Původní znění vyhlášky č. 54/2008 Sb. v místní sbírce v § 14 odst. 1 písm. a) stanovilo pro recepty s antibiotiky a antimikrobiálními chemoterapeutiky (mimo přípravky pro místní použití) platnost nejdéle 5 kalendářních dnů; tento § 14 byl součástí části druhé vyhlášky č. 54/2008 Sb. a část druhá vyhlášky č. 54/2008 Sb. byla zrušena § 25 bodem 1 vyhlášky č. 329/2019 Sb. Dnes proto platí obecných 14 dnů, ledaže lékař určí jinak.

#### Prodloužení farmaceutem (odst. 5)

Není-li v lékárně předepsaný počet balení a nelze jej urychleně obstarat, může farmaceut požadavkem do systému eRecept prodloužit platnost až o 14 kalendářních dnů. *Výkladové otázky:* (a) zda lze prodloužit i recept s příznakem „neodkladná péče“ či „pohotovost“, jehož platnost je stanovena jako nejzazší („nejdéle“), a (b) zda může prodloužení u vysoce návykové látky překročit strop 30 dnů podle odst. 2. Text odst. 5 výjimky nečiní; strop v odst. 2 je formulován v návaznosti na určení lékařem, lze jej však číst i jako absolutní hranici platnosti.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický praktický lékař pro děti a dorost vystaví 3. 2. elektronický recept na antibiotikum (perorální suspenze) a dobu platnosti neurčí. Rodič přijde do lékárny 18. 2.

**2. Právní otázka.** Je recept platný a mohl lékař platnost zkrátit nebo prodloužit?

**3. Použitelné právo.** § 9 odst. 1 a 5; § 5 odst. 1 písm. a); § 82 odst. 1 a § 81g odst. 1 ZL.

**4. Subsumpce.** Platnost běží od 4. 2. a končí 17. 2.; 18. 2. je recept neplatný. Zvláštní pětidenní lhůta pro antibiotika již neplatí (zrušená část druhá vyhlášky č. 54/2008 Sb.).

**5. Řešení.** Farmaceut po ověření platnosti přípravek nevydá; rodič se musí obrátit na lékaře. Lékař mohl při předepsání dobu platnosti určit jinak (odst. 1) — kratší, má-li léčba začít ihned, nebo delší, nejdéle 1 rok.

**6. Varianty.** (a) Rodič přijde 16. 2., lékárna přípravek nemá a nemůže jej urychleně obstarat — farmaceut může platnost prodloužit až o 14 dnů (odst. 5). (b) Recept vystavila lékařská pohotovostní služba v sobotu ve 22 hodin s příznakem „pohotovost“ — platí nejdéle do konce neděle (odst. 4). (c) Recept nese příznak „vysoce návyková látka“ a lékař určil 45 dnů — přípustné je nejvýše 30 kalendářních dnů (odst. 2).

#### G. Protiargumenty a rizika

- *„Antibiotika platí 5 dnů.“* — Pravidlo pocházelo ze zrušené části vyhlášky č. 54/2008 Sb.; dnešní vyhláška je neobsahuje.
- *Zkrácení platnosti lékařem* — z textu odst. 1 výslovně neplyne, ale ani se nevylučuje; slovo „jinak“ je neutrální.
- *Prodloužení farmaceutem* u receptů s nejzazší platností (odst. 2 a 4) je výkladovou otázkou; jde o riziko pro lékárnu při kontrole.
- *Počítání měsíční lhůty* u opakovacího receptu není ve vyhlášce výslovně upraveno.

#### H. Praktický závěr

Základem je 14 dnů od následujícího dne po vystavení s možností jiného určení do 1 roku; zvláštní režimy platí pro vysoce návykové látky (nejdéle 30 dnů), opakovací recepty (6 měsíců, nejdéle 1 rok) a neodkladnou péči či pohotovost (do konce následujícího dne).

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jaké datum vystavení a jakou dobu platnosti recept nese?
- [ ] Nese recept příznak, který dobu platnosti modifikuje (odst. 2 až 4)?
- [ ] Nepřekračuje lékařem určená doba strop 1 roku, resp. 30 dnů?
- [ ] Bylo provedeno prodloužení farmaceutem a byly splněny jeho podmínky (odst. 5)?
- [ ] Ověřil farmaceut platnost před výdejem (§ 82 odst. 1 ZL)?

**Typicky rozhodné podklady:** data vystavení a platnosti v systému eRecept, záznam o prodloužení, doklad o nedostupnosti přípravku.

### § 10 — Údaje zpracovávané prostřednictvím systému eRecept

> **§ 10 — Údaje zpracovávané prostřednictvím systému eRecept**
>
> Ústav prostřednictvím systému eRecept zpracovává kontaktní údaje předepisujícího lékaře a vydávajícího farmaceuta v rozsahu
>
> - a) identifikátor datové schránky, má-li datovou schránku zřízenou,
>
> - b) doručovací adresa,
>
> - c) telefonní číslo,
>
> - d) adresa elektronické pošty.

**Výklad:**

§ 10 provádí § 81 odst. 4 písm. a) a b) ZL, podle něhož Ústav prostřednictvím systému eRecept zpracovává mj. kontaktní údaje lékaře (výslovně „včetně jeho telefonu“) a farmaceuta „stanovené prováděcím právním předpisem“. Vyhláška tyto kontaktní údaje vymezuje taxativně: identifikátor datové schránky (má-li ji osoba zřízenu), doručovací adresu, telefonní číslo a adresu elektronické pošty. Jméno, datum narození, adresa místa pobytu a identifikační údaje poskytovatele vyplývají přímo ze zákona a § 10 je nerozšiřuje.

Účelem je komunikace Ústavu s uživateli systému (např. ve věcech přístupových údajů podle § 2) a zobrazení kontaktu na předepisujícího lékaře v lékovém záznamu pacienta (§ 81d odst. 3 písm. c) ZL: „kontaktní údaje lékaře, včetně jeho telefonu“); u farmaceuta zobrazuje lékový záznam kontaktní údaje lékárny, nikoli osobní kontakt farmaceuta (§ 81d odst. 3 písm. d) ZL). Údaje Ústav uchovává po dobu podle § 81 odst. 6 ZL; systém eRecept není veřejně přístupný (§ 81a odst. 8 ZL). Zpracování podléhá též obecnému nařízení o ochraně osobních údajů (nařízení (EU) 2016/679, v místní sbírce předpisů EU v anglickém znění); komentář jeho obsah nerozvádí. Povinnost a postup aktualizace kontaktních údajů vyhláška neupravuje — § 2 odst. 5 a 6 jen stanoví, že změna údajů v žádosti nemá vliv na přístupové údaje.

#### F. Kazuistika

**1. Modelová situace.** Ústav zjistí podezření na kompromitaci přístupových údajů hypotetického farmaceuta a potřebuje jej neprodleně kontaktovat. Farmaceut mezitím změnil telefonní číslo a Ústavu je nesdělil.

**2. Právní otázka.** Jaké kontaktní údaje Ústav vede a kdo odpovídá za jejich aktuálnost?

**3. Použitelné právo.** § 10; § 2 odst. 5 a odst. 8 písm. c); § 81 odst. 4 písm. b) ZL.

**4. Subsumpce.** Ústav vede datovou schránku (je-li zřízena), doručovací adresu, telefon a e-mail. Výslovná povinnost farmaceuta změny hlásit ve vyhlášce není.

**5. Řešení.** Ústav využije ostatní vedené kontakty (datová schránka, doručovací adresa, e-mail) a přístupové údaje do vyjasnění zruší (§ 2 odst. 8 písm. c)). Farmaceutovi lze doporučit průběžnou aktualizaci kontaktů, neboť nedoručitelnost jde fakticky k jeho tíži.

**6. Varianty.** (a) Lékař nemá zřízenu datovou schránku — písm. a) se neuplatní („má-li“). (b) Pacient v lékovém záznamu vidí telefon lékaře, nikoli farmaceuta — odpovídá § 81d odst. 3 ZL.

#### G. Protiargumenty a rizika

- *Rozsah zpracování* je dán zákonem a § 10 taxativně; zpracování dalších kontaktních údajů prostřednictvím systému by postrádalo podklad.
- *Neaktuální údaje* — chybí výslovná povinnost aktualizace; jde o praktické riziko pro uživatele.

#### H. Praktický závěr

§ 10 uzavírá výčet kontaktních údajů lékaře a farmaceuta, které Ústav prostřednictvím systému eRecept zpracovává.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Spadá zpracovávaný údaj pod písm. a) až d)?
- [ ] Je zpracování v souladu s účelem systému eRecept a dobou uchovávání podle § 81 odst. 6 ZL?
- [ ] Jsou kontaktní údaje aktuální?

**Typicky rozhodné podklady:** žádost o přístupové údaje, evidence kontaktních údajů u Ústavu, korespondence Ústavu.

### § 11 — Ověřený výstup ze systému eRecept

> **§ 11 — Ověřený výstup ze systému eRecept**
>
> (1) Pacient při žádosti o vydání ověřeného výstupu ze systému eRecept zvolí v případě ověřeného výstupu obsahujícího údaje vztahující se ke každému
>
> - a) pacientovi předepsanému elektronickému receptu nebo elektronickému poukazu, který byl vytvořen v pacientem zvoleném období, období, za které požaduje ověřený výstup vytvořit, a to s uvedením dne, měsíce a roku počátku a konce tohoto období, a zda má ověřený výstup obsahovat údaje pouze o elektronických receptech, pouze o elektronických poukazech, nebo o obou; ověřený výstup ze systému eRecept rovněž obsahuje údaje z receptů vystavených pacientovi v listinné podobě, u kterých došlo v pacientem zvoleném období k převedení do elektronické podoby11), nebo
>
> - b) záznamu o očkování pacienta, který byl vytvořen v pacientem zvoleném období, období, za které požaduje ověřený výstup vytvořit, uvedením dne, měsíce a roku počátku a konce tohoto období.
>
> (2) Ověřený výstup ze systému eRecept podle odstavce 1 písm. a) obsahuje
>
> - a) jméno, popřípadě jména, příjmení a datum narození pacienta,
>
> - b) zvolené období, za které byl ověřený výstup vytvořen,
>
> - c) údaje o elektronickém receptu a elektronickém záznamu v rozsahu
>
> - 1. datum vytvoření, identifikátor, příznak podle § 5 odst. 1 písm. c) a počet opakování v případě, že jde o opakovací recept,
>
> - 2. jméno, popřípadě jména, a příjmení předepisujícího lékaře, název poskytovatele zdravotních služeb,
>
> - 3. název, typ, lékovou formu, sílu, velikost balení, množství a pokyny k užívání předepsaného léčivého přípravku,
>
> - 4. údaj o tom, zda byl na elektronický recept již proveden výdej, případně zda byl elektronický recept zrušen,
>
> - 5. datum výdeje předepsaného léčivého přípravku, název a adresa lékárny, kde byl proveden výdej, množství vydaného léčivého přípravku a jeho název, liší-li se vydaný léčivý přípravek od předepsaného,
>
> - d) údaje o elektronickém poukazu v rozsahu
>
> - 1. datum vytvoření a identifikátor,
>
> - 2. jméno, popřípadě jména, a příjmení předepisujícího, název poskytovatele zdravotních služeb,
>
> - 3. kód, název, skupina, typ a množství, případně další informace vztahující se ke skupině předepsaného zdravotnického prostředku,
>
> - 4. údaj o tom, zda byl na elektronický poukaz již proveden výdej, případně zda byl elektronický poukaz zrušen,
>
> - 5. datum výdeje předepsaného zdravotnického prostředku, název a adresa výdejce, u kterého byl proveden výdej, množství vydaného zdravotnického prostředku a jeho název, liší-li se vydaný zdravotnický prostředek od předepsaného.
>
> (3) Ověřený výstup ze systému eRecept podle odstavce 1 písm. b) obsahuje
>
> - a) jméno, popřípadě jména, příjmení a datum narození pacienta, číslo pojištěnce, bylo-li mu přiděleno, a číslo a druh elektronicky čitelných identifikačních dokladů pacienta,
>
> - b) zvolené období, za které byl ověřený výstup vytvořen,
>
> - c) jedinečné alfanumerické označení záznamu o očkování a datum jeho vytvoření,
>
> - d) jméno, popřípadě jména, a příjmení lékaře a identifikaci poskytovatele zdravotních služeb,
>
> - e) název aplikovaného humánního imunologického léčivého přípravku, včetně uvedení nemoci, proti které je přípravek určen, šarže a pořadí aplikované dávky,
>
> - f) datum aplikace humánního imunologického léčivého přípravku, případně též plánované datum podání následující dávky, jde-li o humánní imunologický léčivý přípravek, který je podáván ve více dávkách.

**Výklad:**

#### Zákonný podklad a časová vrstva

§ 11 provádí § 81a odst. 4 ZL: kontaktní místo veřejné správy (podle zákona č. 365/2000 Sb., o informačních systémech veřejné správy) vydá pacientovi na žádost ověřený výstup ze systému eRecept v rozsahu stanoveném prováděcím předpisem; jde o ověřený výstup informačního systému veřejné správy. Ustanovení nabylo účinnosti 1. 4. 2020 (§ 26); dnešní znění stanovila vyhláška č. 522/2021 Sb. (čl. I bod 10; účinnost 1. 1. 2022), která doplnila elektronické poukazy a záznamy o očkování.

#### Volba pacienta (odst. 1)

Pacient volí jeden ze dvou typů výstupu: (a) o elektronických receptech a elektronických poukazech vytvořených ve zvoleném období (počátek a konec dnem, měsícem a rokem) s volbou, zda jen recepty, jen poukazy, nebo obojí; nebo (b) o záznamech o očkování vytvořených ve zvoleném období. Výstup typu (a) zahrnuje i recepty vystavené v listinné podobě, které byly ve zvoleném období převedeny do elektronické podoby. Elektronické poukazy jsou vedeny v centrálním úložišti elektronických poukazů podle zákona o zdravotnických prostředcích (§ 81 odst. 1 písm. h) ZL).

Poznámka pod čarou č. 11 odkazuje k převedení listinného receptu na § 81g odst. 5 ZL. V místní konsolidaci ZL účinné od 1. 11. 2026 upravuje § 81g odst. 5 záznam o výdeji na elektronický recept, kdežto převedení údajů z listinného receptu do elektronické podoby (a zmocnění ke stanovení jeho způsobu) obsahuje § 81g odst. 6. Na § 81g odst. 5 přitom dosud odkazují i § 114 odst. 1 a § 108 odst. 1 písm. k) ZL. Odkaz je třeba číst obsahově jako odkaz na úpravu převedení listinného receptu.

#### Obsah výstupu o receptech a poukazech (odst. 2)

Výstup obsahuje identifikaci pacienta, zvolené období a u každého elektronického receptu či elektronického záznamu (převedeného listinného receptu, srov. § 81b odst. 1 písm. c) ZL): datum vytvoření, identifikátor, příznak podle § 5 odst. 1 písm. c) a počet opakování; jméno lékaře a název poskytovatele; název, typ, lékovou formu, sílu, velikost balení, množství a pokyny; údaj o výdeji či zrušení; datum výdeje, název a adresu lékárny, vydané množství a název vydaného přípravku, liší-li se od předepsaného. Obdobné údaje se uvádějí u elektronického poukazu (kód, název, skupina, typ a množství zdravotnického prostředku, údaje o výdejci).

#### Obsah výstupu o očkování (odst. 3)

Výstup obsahuje jméno, datum narození, číslo pojištěnce a číslo a druh elektronicky čitelných identifikačních dokladů pacienta, zvolené období, jedinečné alfanumerické označení záznamu o očkování a datum jeho vytvoření, jméno lékaře a identifikaci poskytovatele, název přípravku s nemocí, šarží a pořadím dávky a datum aplikace, případně plánované datum další dávky. Vyhláška č. 421/2022 Sb. (čl. I body 4 a 5) změnila obdobné údaje ve výpisu provedených očkování v § 12e odst. 3 a 4 (místo jména lékaře jen „identifikace“ poskytovatele; „název nebo kód“ přípravku, „číslo šarže nebo datum expirace, jsou-li … známy“, pořadí dávky jen při primovakcinaci), § 11 odst. 3 však ponechala beze změny. Oba výstupy se tak formulačně rozcházejí; výstup podle § 11 může obsahovat jen ty údaje, které záznam o očkování vytvořený podle § 12a skutečně obsahuje.

Od ověřeného výstupu je třeba odlišit výpis provedených očkování, který vydává lékař nebo farmaceut, popř. sám systém přes webovou aplikaci pro pacienty (§ 81fb odst. 3 a 4 ZL; § 12e vyhlášky), a přímý přístup pacienta k údajům přes aplikaci (§ 81 odst. 3 písm. g) ZL). Ověřený výstup má oproti nim povahu ověřeného výstupu informačního systému veřejné správy (§ 81a odst. 4 věta druhá ZL).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická pacientka potřebuje pro spor se soukromou pojišťovnou doložit, jaké léčivé přípravky jí byly v období 1. 1. až 30. 6. předepsány a vydány. Část léčby proběhla na listinný recept vystavený při výpadku systému, který lékárna při výdeji převedla do elektronické podoby. Současně potřebuje doklad o očkování pro zaměstnavatele.

**2. Právní otázka.** Jaký výstup může získat, co bude obsahovat a jak doložit očkování?

**3. Použitelné právo.** § 11 odst. 1 až 3; § 12e; § 81a odst. 4, § 81fb odst. 3 a 4 a § 81g odst. 6 ZL.

**4. Subsumpce.** Na kontaktním místě veřejné správy zvolí výstup podle odst. 1 písm. a) za období 1. 1. – 30. 6. s volbou „pouze elektronické recepty“. Výstup zahrne i převedený listinný recept, byl-li převeden ve zvoleném období. Pro očkování je nutno požádat o samostatný výstup podle odst. 1 písm. b).

**5. Řešení.** Pacientka získá ověřený výstup s údaji podle odst. 2 (včetně data výdeje, lékárny a případně odlišného vydaného přípravku). Pro zaměstnavatele postačí podle povahy požadavku buď ověřený výstup podle odst. 1 písm. b), nebo výpis provedených očkování podle § 12e vydaný lékařem, farmaceutem či aplikací.

**6. Varianty.** (a) Listinný recept byl vystaven v červnu, ale převeden až v červenci — do výstupu za leden až červen nespadne; rozhoduje okamžik převedení. (b) Žádá zákonný zástupce za nezletilého nebo zmocněnec — vyhláška zastoupení neupravuje, postup se řídí obecnými pravidly pro kontaktní místa veřejné správy; jde o výkladovou otázku. (c) Pacientka žádá o období starší než doba uchovávání údajů (§ 81 odst. 6 ZL: 5 let) — údaje již nemusí být v systému k dispozici.

#### G. Protiargumenty a rizika

- *Odkaz na § 81g odst. 5 ZL* (poznámka pod čarou č. 11) neodpovídá dnešnímu číslování; obsahově jde o § 81g odst. 6.
- *Rozpor formulací § 11 odst. 3 a § 12e* — ověřený výstup o očkování může obsahovat jen údaje, které záznam o očkování skutečně nese; chybějící jméno lékaře nebo šarže nejsou vadou výstupu.
- *Ověřený výstup prokazuje stav údajů v systému eRecept*, nikoli skutečné užití přípravku pacientem.

#### H. Praktický závěr

Ověřený výstup je veřejnou listinou (§ 9 odst. 3 a 5 zákona č. 365/2000 Sb.) dokládající předepsané a vydané léčivé přípravky, elektronické poukazy nebo záznamy o očkování za pacientem zvolené období.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jaký typ výstupu pacient zvolil (recepty a poukazy, nebo očkování)?
- [ ] Je období vymezeno dnem, měsícem a rokem a spadá do doby uchovávání údajů?
- [ ] Zahrnuje výstup převedené listinné recepty podle data převedení?
- [ ] Není pro účel vhodnější výpis provedených očkování podle § 12e?

**Typicky rozhodné podklady:** ověřený výstup z kontaktního místa veřejné správy, výpis provedených očkování, údaje o výdeji v lékárně.
