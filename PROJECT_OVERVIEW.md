# BORAT GOLD SYSTEM — projekto darbų ir raidos apžvalga

Ši apžvalga paaiškina BORAT GOLD SYSTEM kūrimo, integravimo, taisymo ir tikrinimo darbus pagal išsaugotus leidimų aprašus bei jų įrodymus. Ji apima Radar, AutoTrader, Research Bot Centrum ir nuo CP59 atsiradusį Brain Office. Tai dokumentuota programinės įrangos raida: atskirai aprašomi įgyvendinti pakeitimai, izoliuoti bandymai, nustatytos problemos ir dar neatliktas gyvas priėmimas.

Istorijoje yra **41 paskelbtas privatus leidimas**, o naujausias pilnas paketas yra **V1.2.50**. Kiekvienam leidimui pateikiamas atskiras išsamus lietuviškas viešas įrašas. Privačioje pusėje saugomas pilnas paketas, jo kontrolinės sumos, išsamesnė techninė analizė ir pirminiai įrodymai. Versijų numerių tarpai neužpildomi išgalvotais leidimais: aprašoma tai, kas iš tikrųjų paskelbta.

## Projekto paskirtis ir atsakomybės

Radar pateikia rinkos bei sistemos konteksto informaciją, AutoTrader apima vykdymo ir naudotojo valdymo dalį, Research Bot Centrum nagrinėja tyrimų duomenis ir demonstracinius rezultatus, o Brain Office suteikia katalogo, būsenų ir analitikos vaizdą. Viešas aprašas paaiškina šių darbo sričių paskirtį neatskleisdamas privačių realizavimo mechanizmų ar strategijų formulių.

Vienas nuolatinių projekto darbų — teisingai atskirti skirtingų rūšių rezultatus. Tyrimo signalas savaime nėra brokerio įvykdytas sandoris. Katalogo įrašas nėra įrodymas, kad botas aktyvus ar priimtas gyvai prekybai. Sėkmingas izoliuotas scenarijus nepatvirtina visos prijungtos sistemos veikimo. Šios ribos išlaikomos ir tada, kai leidime pateikiama daug funkcijų ar sėkmingų patikrų.

Projektas apima ir ankstesnių bei savininko pateiktų komponentų integravimą. Todėl atliktas integravimo, kilmės sutikrinimo ar suderinamumo atkūrimo darbas nėra pristatomas kaip visų įtrauktų strategijų sukūrimas nuo nulio. Kilmės išsaugojimas padeda tiksliai parodyti, kas pridėta, kas pataisyta ir kokį ankstesnį elgesį reikėjo išlaikyti.

## Pagrindiniai raidos etapai

| Etapas | Dokumentuota darbų kryptis | Praktinė reikšmė |
|---|---|---|
| CP58 R2–R3 | Pilnas perdavimo paketas, diegimo rinkinio atskyrimas, turinio ir diegiklio sutarties patikros. | Galima identifikuoti konkrečią perduotą versiją ir atskirti diegiamus failus nuo didesnės istorijos bei įrodymų rinkinio. |
| CP58 R4 | Siauro pradinės tuščios būsenos atkūrimo atvejo pataisa. | Vieno teisėto atvejo sutvarkymas nepaverčiamas leidimu priimti bet kokią sugadintą ar nežinomą būseną. |
| CP58 R5 | Nustatymai, patvarios rizikos būsenos, vykdymo įvykių apskaita, tyrimų eksportas ir atkūrimo patikros. | Darbas apima duomenų išsaugojimą ir saugų veiklos tęsimą, o ne vien signalų skaičiavimą. |
| CP58 R6 | Tyrimų integracija, būsenų tikslumas, originalių ir virtualių rezultatų skirtis, išėjimų tyrimai. | Plečiant aprėptį išsaugomos kilmės ir nežinomų rezultatų ribos; savininko išimtys lieka aiškios. |
| CP58 R7 | Aiškesnis vykdymo ir nevykdančių tyrimų darbų atskyrimas bei atkūrimo scenarijai. | Tyrimo duomenų apdorojimas nesupainiojamas su teise pateikti brokerio pavedimą. |
| CP58 R8–R8.1 | Rizikos ir atkūrimo apsaugos, duomenų kokybė, sveikatos rodymas, pradinis istorijos paruošimas ir diegimo planas. | Aiškiau matoma parengtis, tikri trūkiai ir dar neįvykdytos priėmimo sąlygos. |
| CP59 / V1.2.0 | Brain Office pagrindas: katalogas, analitika, palyginimai, eksportas ir istorinių duomenų tikrinimas. | Atsiranda papildomas tyrimų bei operatoriaus analizės sluoksnis, nesutapatinant katalogo dydžio su pelningumu. |
| CP59.1 / V1.2.1 ir HF12 | Gyvavimo ciklas, sąsaja, katalogo detalės, būsenų eilė, kilmės ir delsų diagnostika. | Tikslinami naudotojo paaiškinimai bei atsekamumas; likę versijų ir našumo klausimai neištrinami. |
| V1.2.23–V1.2.26 | Pradinių ir pasikartojančių darbų paskirstymas, išsaugojimas, atkūrimas, įvesties tikrinimas ir tikslesnis būsenų rodymas. | Taisomi duomenų praradimo, pasikartojimo ir klaidinančios diagnostikos atvejai neišgalvojant trūkstamų istorinių rezultatų. |
| V1.2.27 HF1–V1.2.31 | Diegiklio ir pranešimų pataisos, komponentų priežiūra, istorijos bei užlaikymų tyrimas. | Atskiri mažos apimties pataisymai išlaiko savo ribas ir nėra pristatomi kaip visos sistemos naujas priėmimas. |
| V1.2.32–V1.2.38 | Istorijos skaitymas ir įrašymas, būsenų išsaugojimas, kalendoriaus ir langų tęstinumas. | Mažinamas pasikartojantis darbas ir tikslinamas naudotojui matomas paaiškinimas. |
| V1.2.39–V1.2.46 | Signalų ir istorijos tęstinumas, atkūrimo patikimumas, sesijos būsena, profilis ir pagalbiniai langai. | Sėkmingai perduotas ar atkurtas įvykis atskiriamas nuo nežinomo rezultato ir dar nepatvirtintos aplinkos. |
| V1.2.47–V1.2.50 | Priežiūros bei paleidimo užlaikymai, duomenų istorijos taisymas, langai, uždarymas ir vėluojantys makro duomenys. | Dokumentuojamos ir tikslinių pataisų sėkmės, ir nepasiekti bendri laiko tikslai. |

## Patikimumo darbai, kurių neparodo vien funkcijų sąrašas

### Išsaugojimas ir tęsinys po pertraukimo

Leidimų istorijoje daug dėmesio skiriama tam, ar priimti duomenys išlieka nutrūkus procesui, ar juos galima teisingai pratęsti ir ar pakartojimas nesukuria dublikato. Neužtenka, kad vieną kartą ekrane pasirodytų laukiamas rezultatas. Reikia patikrinti, ką sistema matys po uždarymo, kokį darbą laikys užbaigtu ir kas nutiks nesėkmingo bandymo metu.

Vėlesnės pataisos taip pat nagrinėja dalinai užbaigtą darbą: viena jo dalis gali būti išsaugota, o kita dar neatnaujinta. Toks atvejis turi būti suderintas pagal turimus įrodymus. Nepastebėtas uždarymas negali būti tyliai paverstas žinomu išėjimu, jo kaina ar sąnaudomis. Viešai aprašoma šio darbo paskirtis ir rezultatas; tikslūs atkūrimo protokolai bei vidinių duomenų formatų sutartys lieka privačiai.

### Istoriniai duomenys ir nežinomi rezultatai

Projektas skiria tikrą užbaigtą neigiamą rezultatą nuo trūkstamos įvesties, neužbaigto pradinio paruošimo, nepavykusio įrašymo ar dalinio vertinimo. Šių aplinkybių negalima sutraukti į vieną įprastą laimėjimų ir pralaimėjimų skaitiklį. Jei reikalingas duomuo nepatvirtintas, jo nežinomumas yra svarbi informacija, kuri turi išlikti matoma.

Tas pats taikoma sąnaudoms. Bruto taškų rezultatas dar neįrodo piniginio neto rezultato, jei trūksta dydžio, valiutos, komisinių ar kitų būtinų faktų. Tyrimų, demonstraciniai ir brokerio rezultatai išlaiko atskirą kilmę. Viešai nepateikiama savininko privati sandorių istorija, sąskaitos duomenys ar iš jų išvestos asmeninės finansinės suvestinės.

### Naudotojo sąsaja ir būsenų paaiškinimai

Darbas apima ne vien rodinių piešimą. Tikrinta, ar pagrindinis ir papildomas langas atsidaro be dublikatų, ar išlaikoma naudotojo pasirinkta padėtis, ar paleidimo metu neatimamas fokusas jau pradėjus dirbti kitur. Tikrinta ir tai, ar papildomas paaiškinimas atspindi tikrą klaidos priežastį, o ne tik parodo bendrą neigiamą žodį.

Paleidimas, uždaryta rinkos sesija, nepakankama istorija ir tikras gedimas turi skirtingą prasmę. Sveikatos skydelio ramumas nėra savaiminis kokybės įrodymas: svarbu, kad patvirtinta problema nebūtų paslėpta. Todėl tinkamas teigiamas scenarijus lyginamas ir su neigiamais atvejais, kuriuose klaida turi likti matoma.

### Diegimas ir parengties patikros

Leidimuose atskiriami paketo patikrinimas, planuojamų pakeitimų parodymas, failų nukopijavimas, programos paleidimas ir veikimo priėmimas. Šie žingsniai nėra vienas ir tas pats. Sėkmingas diegimo planas neįrodo, kad planas pritaikytas. Nukopijuoti failai neįrodo, kad grafikas pradėjo tinkamai veikti. Izoliuota patikra neįrodo prijungto brokerio atsako.

Atsarginės kopijos ir atkūrimo kvitai taip pat vertinami pagal faktinę apimtį. Dalinis atkūrimas negali būti pavadintas pilnai sėkmingu. Neatpažinta aplinka neturi būti laikoma patikrinta vien dėl panašaus jos vardo. Viešas aprašas pateikia šias vartotojui svarbias ribas, o konkrečias privačios aplinkos tapatybes ir techninius leidimų parametrus palieka privačiai.

## Dokumentuotų patikrų pavyzdžiai

Žemiau pateikti skaičiai turi konkrečią kilmę ir apimtį. Jie nesudedami į vieną bendrą projekto testų skaičių, nes ataskaitos gali apimti paveldėtus arba pasikartojančius scenarijus.

| Leidimas | Dokumentuotas įrodymas | Ką būtina atskirti |
|---|---|---|
| CP58 R2 | 32 leidimo surinkimo ir 10 diegiklio sutarties patikrų; papildomi izoliuoti programų bei duomenų bandymai. | Tai kontroliuojama paketo ir integracijos patikra, ne pilnas brokerio priėmimas. |
| CP58 R3 | 48 paketo patikros ir diegiklio bandymas laikiname kataloge. | Savininko terminalas šiuo bandymu nepakeistas. |
| CP58 R4 | 57 sutarties ir 27 izoliuotos programos patikros bei tikslinė peržiūra. | Tai siauro atkūrimo atvejo įrodymai, ne pilna rinkos istorijos ar ilgalaikės apkrovos patikra. |
| CP58 R5 | 116 automatinių atvejų ir 229 natyvių bandymų patikros. | Nurodytoje priėmimo ataskaitoje paketas liko neįdiegtas. |
| CP58 R7 | Atkūrimo scenarijuje perduoti 9 379 įrašai; 136 sėkmingos patikros iš 141 įrašo. | Penkios pasenusios patikros nepriskirtos sėkmei; bendri užlaikymo tikslai nepasiekti. |
| CP59.1 HF12 | Tikslinės būsenų, įvesties ir sąsajos regresijos. | Tyrimų programos kompiliacijoje likęs įspėjimas nepavadintas visuotinai švaria kompiliacija. |
| V1.2.24 | 187 failų lenktynių atvejai ir atskiros 10 pradinio paruošimo bei 269 atkūrimo patikros. | Atskiras apkrovos bandymas neįvykdė trijų kriterijų ir lieka nesėkmingas. |
| V1.2.47 | Priežiūros, perkrovimo, kvietimų tvarkos ir būsenų scenarijai. | Tikslinis pagerėjimas nepatvirtina viso gyvo terminalo laiko ribų. |
| V1.2.48 | Istorijos ribų, pakartojimo, originalo suderinamumo ir sąsajos patikros. | Izoliuotos duomenų pataisos nėra gyvos prekybos pelningumo įrodymas. |
| V1.2.49–V1.2.50 | Tikslinės paleidimo, langų, išsaugojimo, uždarymo ir būsenų patikros. | Bendri paleidimo laiko ir gyvos aplinkos priėmimo tikslai ne visi pasiekti. |

Kontrolinio ankstesnės versijos nesėkmingo scenarijaus ir pataisyto varianto palyginimas padeda parodyti pataisos poveikį. Jis nepanaikina ankstesnių nepraėjusių bendrų stebėjimų. Pavyzdžiui, V1.2.25 viso demonstracinio stebėjimo rezultatas išliko neigiamas; vėlesnė tikslinė sėkmė jo neperrašo atgaline data.

## Naujausias pilnas paketas — V1.2.50

[Išsamus V1.2.50 pakeitimų aprašas](releases/v1.2.50-cp59.1-demo-candidate.md) nagrinėja pirmo Radar ciklo darbą, signalų išsaugojimą, uždarymą ir atkūrimą, dalinių rezultatų interpretaciją, istorinių šaltinių sveikatą bei vėluojančius makro duomenis. Tekste atskirai nurodyta, kurios tikslinės patikros praėjo ir kurie bendri laiko tikslai liko nepasiekti.

Pakete yra 958 diegimo failai. Palyginti su V1.2.49, pilname manifeste pridėta 30 ir pakeisti 64 failai, pašalintų nėra. Diegimo dalyje pridėti 4 ir pakeisti 44 failai. Prieš ankstesnį publikavimą patikrinta ZIP CRC ir visi 29 828 manifesto įrašai; įkelto priedo dydis bei kontrolinė suma sutikrinti su originalu. Šie skaičiai aprašo failų rinkinį, o ne naujų funkcijų, strategijų ar dirbtų valandų kiekį.

Dokumentacijos sutvarkymas nepaleidžia produkto, nekompiliuoja programų ir nesuteikia naujo gyvo priėmimo. Privačios Git šaltinių atskaitos versija išlieka V1.2.26, o naujesnio pilno paketo turinys saugomas atitinkamame privačiame ZIP. Naujausia dokumentacija ir istorinis šaltinių atskaitos taškas sąmoningai įvardijami atskirai, kad jų nebūtų galima supainioti.

## Archyvo tikrinimo istorija ir jos ribos

2026-11-22 patikra apėmė tuo metu rekomenduotus 16 leidimų ZIP. Vėlesni paketai turi atskiras datuotas patikras. Pilno ZIP kontrolinė suma ir CRC leidžia sutikrinti išorinį failo vientisumą. Manifestas patikrina jame išvardytų vidaus failų dydžius ir sumas; jo aprėptis turi būti nurodyta atskirai.

CP58 R2 atveju vidinis manifestas apėmė 141 diegimo failą, todėl jis neįrodo tokios pačios likusio istorinio archyvo aprėpties kaip pilnas paketo manifestas. Likusiai archyvo daliai išlieka išorinio ZIP vientisumo patikra. Ši išimtis nepaslepiama bendru teiginiu, kad visi paketai tikrinti vienodu vidaus manifestu.

Istorinėje CP59 / V1.2.0 patikroje aptikta 13 pasenusių manifesto dydžių bei sumų įrašų po ankstesnio privatumo redagavimo. Tuomet atskirai pavadinta pataisyta kopija pakeitė tik manifestą; likusio turinio tapatybė patikrinta atskirai. Ši senesnė pakavimo pataisa nėra naujas šio dokumentacijos darbo metu perkurtas ZIP. Dabartiniai priedai išsaugomi.

V1.2.47–V1.2.49 pakartotiniame audite iš GitHub iš naujo parsisiųsti visi trys ZIP ir patikrinti 89 303 manifesto įrašai, jų dokumentai bei nuorodos. Tokio rezultato negalima pervadinti nauju visos ankstesnės sistemos programinio elgesio auditu. Produkto testai ir istorinės kompiliacijos šiame dokumentų tvarkyme nekartojami.

## Kas lieka atvira

Leidimų istorija nepatvirtina visuotinio gyvo priėmimo, garantuotos prekybos grąžos ar visų brokerio scenarijų. Vėlesni tiksliniai bandymai taip pat neįrodo visų ankstesnių strategijų ar kiekvienos galimos apkrovos. Neatliktos ilgalaikės sesijos, tinklo ir naudotojo aplinkos patikros išlaiko savo būseną tol, kol atsiranda konkretus patvirtinantis įrodymas.

Negalima iš failų ar katalogo įrašų skaičiaus nustatyti unikalių naujų strategijų, bendro darbo valandų kiekio ar asmeninio indėlio kiekviename istoriniame šaltinyje. Dokumentacija parodo įrašytą darbą: integravimą, tyrimą, pataisų ciklus, peržiūrą ir patikrų ribas. Ji neturi papildyti istorijos patraukliais, bet nepatvirtintais skaičiais.

## Viešo ir privataus aprašo riba

Viešai pateikiami išsamūs problemų, pakeisto elgesio, tikrinimo apimties ir likusių klausimų paaiškinimai. Pilni ZIP, kodas, vykdomieji failai, prisijungimo duomenys, sąskaitų tapatybės, privatūs failų keliai, strategijų formulės ir pirminiai privatūs žurnalai neviešinami. Tikslūs realizavimo mechanizmai paliekami privačiame leidimo apraše bei jo įrodymuose.

Dokumentacijos kalba ir forma gali būti taisoma, tačiau tai savaime neištrina senesnių Git kopijų. Dabartinės viešos istorijos įrašai naudoja GitHub „noreply“ adresą. Senų kopijų pašalinimas iš GitHub saugomų rodinių yra atskiras klausimas; teksto pataisa nepateikiama kaip visų ankstesnių kopijų panaikinimas.

[Visų leidimų lietuviška rodyklė](README.md#leidimų-istorija).
