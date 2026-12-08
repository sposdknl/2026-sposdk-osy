# 27. 11. 2026 – Git a instalace Zabbixu

- Předmět: Operační systémy (SPOŠ DK)
- Zdroj: Plaud, ID záznamu f_01a21c3925fc7ccdada4259ce9d784b7

## Co se řešilo

- Odevzdání práce přes Git: add, commit, push, odkaz na repozitář a doložení funkční instalace.
- Kontrola repozitářů, řešení oprávnění a možnost použít vlastní repozitář při technických potížích.
- Instalace Zabbixu podle dokumentace, ověřování příkazů a nastavení zabbix.conf.php ve Vagrantu.
- Debian jako doporučený systém; probíraly se také AlmaLinux, Rocky Linux a Ubuntu.

## Co si odnést do další hodiny

- Uložit alespoň rozpracovanou práci do repozitáře a doplnit důkaz, že Zabbix běží.
- Při problému se školním repozitářem poslat vyučujícímu odkaz na vlastní repozitář.

## Přepis hodiny

> Automaticky upravený přepis z Plaudu. Může obsahovat chyby v rozpoznání řeči, názvů a mluvčích; časové značky jsou od začátku nahrávky.

### 00:00:00–00:10:00

- **00:00:03 · Speaker 1:** Takže já bych vás chtěl teda přivítat v další hodině. A tématem naší hodiny samozřejmě bude zase další práce, na který budete pracovat. Ale jak než začnete pracovat, tak se ke mně dostalo takové nějaké zvěstí, že jste nějak zespokojený. Nelíbí se mi, že to řešíte s někým jiným a ne se mnou, takže příště, jestli něco bude mít nějakou výhradu, to řešte se mnou. Až pak teprve to budeme řešit jako na nějaký úrovni, že jedna paní povídala, já si to budu po kouty dozvířat od kolegů, jo, to je jen tak, aby jsme si narovnali.
- **00:00:38 · Speaker 1:** Jestli taktovýmto způsobem budete komunikovat budoucnu ve svým zaměstnání, asi úplně to nebude v pořádku, jo. Tak jenom pro příště, jestli máte se o nějaký problém, tak to řešme, chápu, že o vás mám nějaký nároky, že se vám to možná neví, nebo o vás to nebaví, já nevím. Ale prostě jsem tady o to, abychom vás s něčím proved, abychom se něco naučili, rozhodně není mým zájemem vás nějak pustit, abychom si to dostávali pětky.
- **00:01:09 · Speaker 1:** Tento předmět prostě do jaké míry se projeví v maturitě, já nevím, Jirka vám to prý osvětlil, tak doufám, že je to nějak vyřešený. Jirka mi dá na neříct detaily, ale já to nehodlám pítovat. Máte nějaký problém? Máte nějaký dotaz? Ptejte se, už jsme to, jo? Rozumíme všichni? Dobrá, to jsem moc rád. Takže, já jsem vám odnávkoval ty vaše práce.
- **00:01:39 · Speaker 1:** Jsou tam asi tři lidi, kteří dostali N-ko. To N-ko dostali, protože tady byl nějaký problém. Repozitáře jsem neviděl, nebyli založený. Tady byl nějaký problém s tím, že se... Nešlo prostě tam vkládat, byly tam takový problémy s permissionama. Je to vyřešený? Není to vyřešený?
- **00:01:58 · Speaker 2:** Jako jině, já jsem si znatěji už to dělal. Já jsem si jim kompletně všechny takové nedal pryč.
- **00:02:04 · Speaker 1:** Takže už to jde. Opravně nic to nepíše, permission denied, už to jde. Takže ti, co já se to ještě zkouknu, ti, co dostali N-ko, hluku nahoru. Tak jsem jim vám říkal, možná jsem to říkal na chvíli z hodiny, že bych rád, abyste to nějak odezdali, Řešením, jak to odezdat, je založit svý vlastní repozitář, poslat mi ho do chatu nebo do Teamsu, Ale takovéhle problémy může nás nasypat i dneska, já to nevylučuju, jo.
- **00:02:35 · Speaker 1:** Každopádně já od vás chci odezdanou práci, jo. V nejhorším, to můžete poslat v zipu, ale to fakt podvítám, já chci, abyste pracovali s Gitem, Abyste se naučili prostě... Pracovat tím, že dáte git add, git commit, git push, bla. Jo, tyhlety věci prostě, možná se vám to zdá složitý, ale myslím si, že byste to mohli zdát. Je to zase rozšíření vašich znalostí o tom, jak se pracuje s gitem. Proto vás trápím s gitem. Jestli to vnímáte jako, že to je zbytečný, já si to nemyslím, proto to po vás chci a vyžaduju.
- **00:03:11 · Speaker 1:** Jo, musím?
- **00:03:12 · Speaker 2:** Já bych se pálil, že znáte to asi. Já to mám teď 4 soubory, jak jsem to teď zkoušel, jak jsem to šel z toho na jistého, ale to udělám dneska doma.
- **00:03:18 · Speaker 1:** Jo, v úřadku, já vám dám prostor do příštího týdne. Přiznamuji, Pokra, nebo Smrnese. Prosím.
- **00:03:29 · Speaker 1:** Jo, super, tak jsem to chtěl, tam jsem dneska poslouchal stejný problém, Že chci vám repozitáty nějak vypořít, jak to budou tam změnit. Můžete to zkoušet i na hračách, kde si tady repozitáty vypoříte, uděláte si plot. Uděláte si náležitý jedno podmínění, jenom zpět jednu větu, nebo dostáváte na praktičku. Tím si uvěřte hned na začátku, že vám to funguje, že jste schopni dělat COVID. Na základě toho, protože vidíte, že tenhle postav máte riz, tak můžete v plnu pracovat. O čem je dnešní práce? My jsme tu dvakrát si ručně instalovali Zabbix.
- **00:04:04 · Speaker 1:** Myslím si, že vám to docela šlo, že jste se v tom vůbec netopili. Je to o tom, Že Zabbix se skládá z několika komponentů, tak je potřeba dostat MySQLku, do ní naimportovat schéma a tak dále ten postup. Myslím si, že máte nějakým způsobem zdokumentovaný pod Zabbixu. Když lezete na stránku, ukazujeme si na kterou, tak tam dáte download, vyberete si jakou chcete distribuci a ten soused příkazů, který potřebujete, tam máte.
- **00:04:34 · Speaker 1:** Teď mě bliklo, jenom když jsem opravoval tu práci, myslím, že tady Markéta. Tady to bylo nějaký stejný, byla sobou, prostě dali jste aport install, ale bez parametru "-y". Prostě to nebude fungovat automaticky, to se vám zastaví, bude to čekat, až dáte ten y. Je to blbina, ale je klíčová, v tomhle by to fungovalo. Takže na to si dejte pozor, ty příkazy, které tam jsou, přímo od Zabbixu, když je 1.1.MMT, nemusí to fungovat,
- **00:05:04 · Speaker 1:** Protože je tam interaktivní potvrzení třeba toho yes. Takže se snažte si to pustit, ten skript, dřív než prostě to budete chtít pustit jako v celku, jo? Můžete se tam přinlásit, můžete si ten příklad zkusit jednorázově a tak dále. Nevím, co k tomu dál nic dodat, jestli máte ještě k tomu minulému zadání nějaký dotazy, Já myslím, že to nebylo nic těžkýho, ten agent, v pohodě, ten server bude trošku složitější, Já věřím, že se s tím popadete, to nebude tak těžký.
- **00:05:36 · Speaker 1:** Opět to zase budu nějak zártovat, snažte se. Zase tam máte nějaký vzor, ze kterého můžete vycházet. Já jsem vám tam dal nějaký odkaz, já jsem si to cvičení udělal s vámi, Ale zase záměrně jsem ho nedělal s Linuxem, dělal jsem ho s FreeBSD. Je to ještě úplně jiný UNIXový systém, má úplně jiný balíčky, všechno jsem musel řešit jinak, Složitěji a co tak dále, to je nepodstatné. Jíložité, abyste viděli tu formu, jakou vám to předávám. Stejným způsobem bych chtěl zase tu formu od vás.
- **00:06:06 · Speaker 1:** Nemusíte generovat nějaký obrázky, to je na takový pohládko, ale musíte samozřejmě mět pod sebe, protože já se pobavím, možná taky.
- **00:06:15 · Speaker 1:** Ten Jensen, viděl jste ten autor? Dobrý, jo? Bylo to vtipný, líbilo se mi to. Fakt jsem se paměl, když jsem to viděl. Takže dobrý, s takovými vtípkami, abyste nepřešli přes hradu, tak pozor. Tohle to bylo lehce na hraně, ale jako v pořádku, v kontextu doby, Vtipný, opravdu, uznávám. Jo, takže já vás nechci zdržovat, pracujte na tom. Já tady asi pod školním videobovým půjčtem svým.
- **00:06:46 · Speaker 1:** Si to asi ucvičeníkám sám, ale záměrně ho nebudu dělat na Debianu, Záměrně si ho zkusím třeba na nějaký redditi distribuci. Jo, jinak já už jsem si to vypracoval s tím výjezdničkem, Tu ukázku jste tam měli. Jo, takže... Pracujte, máte na to dvě hodiny. Jestli by byly nějaký technický problémy, zase asi jsem tolerantní v tom, vás to nechat do děla doma, nebo něco takového. Já to fakt nebudu známkovat zejtra nebo přes víkend, takže vždycky máte prostor, jak pořád v tom pracovat a já opravdu nebudu kontrolovat, jestli jste nějaký kvomy, nějaký změny dělali prostě.
- **00:07:22 · Speaker 1:** Do víkendu. Chlapci to jako rozhodně do víkendu známkovat nebudu, nebudu s tím krasit víkend, jo. Jinak... Abych si to zjednodušil, tak samozřejmě jsem do toho zapojil ČGPT, nebo jsem tam půjštěl Cloda, nevím, prostě jsem se s tím nechtěl úplně jako procházet, Tak jsem řekl, tak mi to nějakým způsobem kontroluj, tak jsem mu dal seznam vašich účtů A tak nějak jsem si to zjednodušil, on mi připravil nějaký náhled, kterým já jsem pak určitě procházel,
- **00:07:56 · Speaker 1:** Nechci se někde nepustit, takže tak. Ale to je jenom způsob toho, že si tu práci zase nějakým způsobem zjednodušuju, ale prostě to, co tam máte, odezdat to po vás. Požaduju, hlavně se tam myslete nad tím, že prostě není to o tom, že najednou stojete za base a já potřebuji nějak vidět, že vám fakt fungoval. Takže zase to dokazování toho, že vám to běželo, já vám ty vaše repozitáře nebudu s ní stavovat a každý si pouštět, měl by, ale na to nemám prostor.
- **00:08:28 · Speaker 1:** Takže prostě je na vás, abyste si to prostě říkali. To chcete rozumně dokázat, tak prostě rozumně vyfotit. Jestli to vyfotíte stejně jako já nebo jinak, Prostě chci vidět důkaz toho, že jste to i nainstalovali, jo. Jaký ten důkaz vymyslíte, je mi úplně jedno. Dějte nějakou extra jedinečnost, Dejte tam skvělík navíc nebo něco, Prostě přesvědčitě o tom, že jste to opravdu nainstalovali, jo. Tak prosím, nebudu vás víc držovat.
### 00:10:00–00:20:00

- **00:10:01 · Speaker 3:** Thank you.
- **00:15:08 · Speaker 3:** Cool.
- **00:16:16 · Speaker 3:** Thank you.
- **00:16:48 · Speaker 3:** Oh.
- **00:18:36 · Speaker 3:** Thank you.
### 00:20:00–00:30:00

- **00:21:11 · Speaker 3:** We'll be right back.
- **00:22:34 · Speaker 3:** Hei hei.
- **00:24:45 · Speaker 3:** Thank You.
- **00:26:29 · Speaker 2:** Gracias.
- **00:27:56 · Speaker 2:** Thank.
- **00:28:06 · Speaker 3:** You.
- **00:29:06 · Speaker 2:** Köszönöm, hogy.
- **00:29:41 · Speaker 2:** Megnéztétek! Nenávodně bych měl mladý důlehle Hlavník, který mi Narazil skoro domů, takže to bylo vlastně strašné.
### 00:30:00–00:40:00

- **00:30:10 · Speaker 2:** Schaust.
- **00:30:11 · Speaker 3:** Du das Video.
- **00:30:17 · Speaker 2:** Oder schaust du die Kommandos? Ich weiß es nicht.
- **00:30:41 · Speaker 1:** Máte hotovo? Nějak zvoníte.
- **00:30:48 · Speaker 1:** Má někdo hotovo?
- **00:30:51 · Speaker 1:** Tak pracujte.
- **00:31:11 · Speaker 3:** Takk for att du så på!
- **00:32:31 · Speaker 3:** Hi, I'm Kamran,
- **00:32:51 · Speaker 1:** I'm from Uruguay.
- **00:33:01 · Speaker 2:** Thank you.
- **00:34:19 · Speaker 2:** Grazie.
- **00:34:59 · Speaker 2:** Thank you.
- **00:36:41 · Speaker 3:** Продолжение следует...
- **00:37:16 · Speaker 3:** Субтитры.
- **00:37:30 · Speaker 2:** Сделал.
- **00:37:35 · Speaker 3:** DimaTorzok.
- **00:37:45 · Speaker 2:** Era quando eu virei aqui no Porto do Norte, na Dubaica.
- **00:37:58 · Speaker 2:** Eu também virei até Porto do Norte, aqui na Puxa e no Norte. Eu também virei até o Porto do Norte.
- **00:38:08 · Speaker 2:** Eu também virei até o Porto do Norte.
### 00:40:00–00:50:00

- **00:40:37 · Speaker 2:** Thank you, God.
- **00:41:07 · Speaker 2:** Kiitos.
- **00:41:37 · Speaker 2:** Obrigado.
- **00:42:08 · Speaker 2:** Návštěvá způsobů.
- **00:42:37 · Speaker 3:** I didn't Quite hear you.
- **00:43:49 · Speaker 2:** Thank you very much.
- **00:44:23 · Speaker 2:** Gra Zie.
- **00:44:58 · Speaker 2:** Yes.
- **00:45:23 · Speaker 2:** Tack så mycket.
- **00:46:00 · Speaker 2:** Kiitos.
- **00:46:34 · Speaker 2:** Grazie.
- **00:47:08 · Speaker 2:** Kdy to píše, že máš to servisní, tak to mám na pořádku. Jo, to chci říct. Já si myslím, že to takhle dělalo, co bych se věděl.
- **00:47:26 · Speaker 2:** Můžeš si to návštěvit mnoho taky? Jo. To není dobrý nápad.
- **00:47:53 · Speaker 2:** Dziękuje.
- **00:49:05 · Speaker 3:** Co.
- **00:49:06 · Speaker 1:** To? To Je Dobře. Gratuluji.
### 00:50:00–01:00:00

- **00:50:08 · Speaker 2:** Продолжение следует...
- **00:50:52 · Speaker 2:** Gracias.
- **00:51:10 · Speaker 2:** Субтитры.
- **00:51:30 · Speaker 3:** Подогнал «Симон», Спасибо.
- **00:52:39 · Speaker 3:** Obrigado.
- **00:53:09 · Speaker 3:** Thank You.
- **00:53:54 · Speaker 2:** Продолжение следует...
- **00:54:54 · Speaker 3:** Субтитры подогнал «Симон».
- **00:55:59 · Speaker 2:** Ja.
- **00:58:38 · Speaker 2:** Thank you.
### 01:00:00–01:10:00

- **01:00:32 · Speaker 1:** Driba hotovo.
- **01:00:35 · Speaker 1:** Má to najcetovnejšia mix. Aušterm dokumentujete. Tři lidi, super.
- **01:01:25 · Speaker 2:** Vielen Dank.
- **01:01:58 · Speaker 2:** Thank you.
- **01:02:23 · Speaker 1:** Máte vyřešeno i to, že za bixconf.php se vám tam nějakým způsobem dostane, nebo počítáte s tím, že pustíte to a pak to dokonfigurováváte na konci, jakože si pustíte ten setup a tím se vám ten soubor vytvoří. Jo, co na to tady řeším já, dá se použít provision file, normálně se používá shell.
- **01:02:49 · Speaker 1:** Když si to v tom šelo, můžete nějak zajištit, abyste ten soubor si tam vytvořili nebo něco, to je taky řešení. Tady je řešení takový, nebo já jsem si našel řešení, že prostě si ten soubor připravím dopředu A umístím si ho přesně tam, kam potřebuju, takže si ho umístím do Homeu u Vagrantu, A potom si zavolám tady v tom servru, tady prostě si dám nějakej přesun nebo kopírování toho souboru na místo, kde ho Zabbix očekává, což je, ETC ZABIX lmenou www Nastavím tomu nějaké oprávnění.
- **01:03:20 · Speaker 1:** Tady ještě možná koukám, že mám špatně Uživatele pod kterým běží Apache Protože zase na Debianu je to wwwdata Na tom Centosu To bude, nebo na tom Alma Linuxu To bude asi jinej uživatel Tady ještě bude asi chyba To ještě opravím až to pustím znovu Tak jenom jestli to máte vyřešený i s tímhle, Bylo by dobrý, abyste to prostě pustili a ten zabej se vám prostě rozběhl, jo? Jako, nebudu vám za to trhat hlavu, i mi to jedno, klidně si tam ten setup poklikejte, ale prostě není to úplně top, no.
- **01:03:57 · Speaker 1:** Jak jste to řešili? Vy co to máte hotový? Prosím? Pytham jste to tam nějakým způsobem udělali tak, aby to udělalo to, co potřebujete. OK, v pořádku.
- **01:04:19 · Speaker 1:** Python script použili všichni tři, co to mají nainstalovaný, nebo má někdo jiný řešení, jak tam ten soubor připravit, aby to fungovalo.
- **01:04:32 · Speaker 1:** Z těch tří, co mají Zabbix nainstalovaný, halo, jste tady, jeden řekl, že použil Python script, zbylí dva, předpokládám, že to udělali jinak, nebo tak, jak to je v examplu. A jak to bylo v exzampu, já už to nepamatuji, popiš mi to. Jsou to Zetka, teda jak říkáš. Jo, jakože, Zetkat, počkej, Zetkat mi rozbalí schéma, to ne.
- **01:05:05 · Speaker 1:** Jak jsem to tam měl já, já už nevím, připomíň mi to. Já se můžu podívat, ale se nechce. Tak, cože? No jo, ale možná, že v tom příkladu právě tam bude chybka, Protože sice tam je cp v tom skriptu, ale ten soubor tam není. Takže budete muset do toho Vagrant filu přidat to nakopírování toho souboru.
- **01:05:36 · Speaker 1:** To, jak tam dostat ten soubor, je několik. Je tam ten provision jako sins folder, že to sinsuje celý adresář, Nebo se tam... Direktivně zkopíruje ten jeden soubor. To, že to potom se s ním počítá, že se to kopíruje, to neznamená, že to zda funguje, jo? Ten soubor tam musí být. Ale je možný, že to tam jsem já neměl úplně do toho řešený.
- **01:06:01 · Speaker 1:** To je malá chybka v zadání. Ale jak říkám, to zprovoznění, já vám za to hlavu neutrhnu. Prostě...
- **01:06:12 · Speaker 1:** Ježiš, to je zase sračka.
- **01:06:17 · Speaker 1:** To už nefunguje ty vole, tady si nesedl. Paráda ty vole. No nic, tak tam použijeme to.
- **01:07:45 · Speaker 2:** Страшные кольца.
- **01:08:21 · Speaker 1:** نحن في أبطاء القرية نرى.
- **01:09:05 · Speaker 2:** Já vám řeknu takový nějaký svůj postup, já teďka s.
- **01:09:11 · Speaker 1:** Tím Alma Linuxem jsem postupoval tak, že jsem si vzal Alma Linux čistý VirtualBox, ten jsem si pustil, přidal jsem do něj řádek, abym to nastavilo port forward a v podstatě... V podstatě jsem do té běžící distribuce si ověřoval ty příkazy, Takže jsem vlastně přepisoval to, co bylo pro Debian, tak jsem přepisoval pro Red Hat,
- **01:09:42 · Speaker 1:** Takže jsem používal ne Aptotl, ale Denufl. Jednotlivý příkazy toho postupu jsem si takto jako testoval, co to funguje. To je můj postup, jak já jsem postupoval. Mám k tomu, že vygenerovat celý AI, budete pak těšit problémy s tím, Budete s tím pálit část, to je na vás. Budete, že to je jedno. Já jenom řeknu. Technicky, jak jsem to dělal. Ty skripty nemám odladěný, jak tam popisuju, že byste mohli pustit ten Vagrant Provision, který vlastně Byděl, bejt opakovatelný, spustitelný, To po vás nechci, nemusí to bejt,
### 01:10:00–01:20:00

- **01:10:14 · Speaker 1:** Já po vás chci prostě, Aby to na první spuštění fungovalo. Jo, takže žádný nějaký složitý skripty, S milionama podmínek, když vám je AIko vyrobí, proč ne, Nechci to po vás, abyste to psali vy, jo. Jde mi o to, aby ten skript, když se jednorázově pustí a zrovna tam teda nastane žádná chyba, tak aby to prostě doběhlo, jo. No, mě tady ten Alma Linux nějak začíná srát, protože prostě před chvílou to nabíhlo, a když to nenabíhá, ta image je nějaká podivná.
- **01:10:48 · Speaker 1:** Použil jsem Alma Linux 10.1, ta mi nezafungovala, samotná desítka se mi poprvé pustila, teď už se nepustí, paráda. Ta image je asi nějaká koruptlá, prostě mohl bych použít jinou distribuci. Tím, že to mám na Red Hatu, tak si dovolím tvrdit, že ty moje úpravy, který jsem tam dělal, můžu aplikovat na jakoukoliv jinou neplnou distribuci. Takže pěkně můžu zkusit Rocky Linux a v podstatě bez úpravy jenom změním název imidže. To je to, co teďka zkusím, protože komizoruna nefunguje.
- **01:11:20 · Speaker 1:** Takže i já řeším nějaký problémy, samozřejmě vy, pokud jste neskočili do jiných distribuce, tak to máte strašně jednoduchý. Protože ten Debian máme po šáne, na tom jsme to zkoušeli několikrát, pokud chcete Ubuntu, přeskočení do Ubuntu je zase triviální. Názvy balíčků jsou stejný, prostě jenom ta image bude jiná, budou tam minimální rozdíly mezi Ubuntu a Debianem. Já po vás nechci jinou distribuci, trénovali jsme Debian, použijte Debian. Pokud budete mít jinou distribuci, je to jenom plus na víc, který samozřejmě se musí něco dohlednit, bez nápkování.
- **01:11:53 · Speaker 1:** Ten tak jako... Poznámka.
- **01:12:03 · Speaker 1:** Tak, zkusíme něco jinýho.
- **01:12:14 · Speaker 1:** Torek, co jsme tady zkoušeli? Centostream 10 zkusím.
- **01:12:28 · Speaker 1:** No, už jsem ho tady jednou měl, takže jen Vyměním imeční cvíc, Kterou tady ještě mám celý.
- **01:13:05 · Speaker 1:** Tyhle distribuce mě tam zlepily vždycky, už i minule jsem to zkoušel, tak prostě některý šli, některý ne, nevím, ale ten Debian šlapal vždycky jak hodinky, aspoň ty problémy, které tady řeším teďka já, tak ty jsem s Debianem neřešil, takže opět opakuju.
- **01:13:57 · Speaker 1:** Nevím jestli to postupuje něco jinak, to jsem nevšak nevěděl.
- **01:14:08 · Speaker 1:** Palma, máme blbé cesta ještě. 180, já sním.
- **01:14:39 · Speaker 2:** Vamos ver isso.
- **01:15:12 · Speaker 2:** Merci.
- **01:15:41 · Speaker 2:** Vielen.
- **01:15:45 · Speaker 3:** Dank.
- **01:16:21 · Speaker 2:** Продолжение.
- **01:17:01 · Speaker 3:** Следует... Oh!
- **01:17:40 · Speaker 2:** Субтитры.
- **01:18:10 · Speaker 2:** Подогнал «Симон».
- **01:18:10 · Speaker 3:** Oh.
- **01:19:01 · Speaker 3:** Thank you.
### 01:20:00–01:30:00

- **01:20:15 · Speaker 2:** お待ちしております.
- **01:20:55 · Speaker 2:** On peut faire ce qu'on veut.
- **01:21:28 · Speaker 2:** Obrigado.
- **01:22:49 · Speaker 3:** Thank you.
- **01:23:20 · Speaker 3:** Am I good?
- **01:23:50 · Speaker 2:** 以上で終わります。
- **01:24:22 · Speaker 2:** Thank you.
- **01:25:01 · Speaker 3:** Děkujeme.
- **01:26:06 · Speaker 1:** Altyazı M.K. 1.29, kdo to nemá třeba hotový, tak rozhodně si udělejte commit, ať tam něco máte.
- **01:26:43 · Speaker 1:** Doporučuju, jo? Aspoň to rozpracovaný, vydělat to můžete doma, atd. Není dobrý, abyste měli repozitář prázdnej. Tam vzadu předposlední modrá mikina. Ty jsi měl minulé kouly, nevím, co jsi měl, ale toho prosím tě, commit-ni aspoň to, co máš, jo? Prázdný repozitář rovná se pět. Podotýkám ty, co mají N. Chci vidět váš repozitář někde. Z minulého.
- **01:27:15 · Speaker 2:** Zadání, jinak bude pět. No, tak to docela jde.
- **01:27:35 · Speaker 2:** Obrigado.
- **01:28:06 · Speaker 2:** Já bych chtěl s těmi člověky opravit nejlepší vzpomínky, které jsme si dělali dál. Když máš tvojí žádnou cvíčenou? Tvojí žádnou cvíčenou třeba. Když si tam máš nádejnou, ne? Já bych tvojí žádnou cvíčenou, ne?
- **01:28:38 · Speaker 2:** Субтитры сделал DimaTorzok.
- **01:29:09 · Speaker 2:** Děkujeme.
- **01:29:44 · Speaker 2:** Teksting Av Nicolai Winther.
### 01:30:00–01:40:00

- **01:30:15 · Speaker 2:** Legenda Adriana Zanotto, Altyazı M.K.
- **01:31:15 · Speaker 2:** 으 으.
- **01:31:48 · Speaker 2:** Děkujeme.
- **01:32:20 · Speaker 1:** Máte to hotový!
- **01:32:39 · Speaker 2:** Já jsem minulou hodinu měl ten problém, ten error 43, a jsem vám poslal odkaz na můj veřejný repozitář a dostal jsem N.
- **01:32:49 · Speaker 1:** A jakoby, poslal jsi to kam? Na Teamsy to zadání. Jestli je možný, jestli je možný mi to poslat do chatu na to, na Teamsy. Já to opravím potom, teď to dělat nebudu, jo. Jo, klidně, klidně, jenom mi to pošli, já si to ještě tak dohledám, Já to budu procházet, ty NK, takže si to asi dohledám, jo. Kdyby ne, tak kdyby zůstal kůlek, jste o zvy. Jo, není zač. Kdybyste to zadání nastavilo, že mě uvěděli ze dý včera, ne dneska.
- **01:33:21 · Speaker 1:** Jo, no tak sorry. Můžete nám to vědět, jo? Jo, děkuju za informaci. To byla mé chyba. Takže, paní, díky za info. A bez nic se z nějakého budu nahrát, prostě ty soubory. Tak si je dej někam do zipu. Můžu tady odeznání, včera do půl desátý. Jasný, jasný. Můžete mě vědět, jo? Jo, děkuju. Dej si to do nějakého zipu a dodělej to doma. A když to nejde do tohohle repozitáře, založ si svůj repozitář, nebo jo, prostě...
- **01:33:52 · Speaker 1:** Chci vidět něco, co odevzdáš, prostě.
- **01:34:42 · Speaker 2:** Titulky.
- **01:34:56 · Speaker 1:** Vytvořil.
- **01:35:01 · Speaker 2:** JohnyX. Når der er en affald, kan man.
- **01:35:32 · Speaker 2:** Prøve at støtte, og det er det, som er vigtigst at gøre.
- **01:35:53 · Speaker 2:** Obrigado.
- **01:36:33 · Speaker 1:** Está aqui.
- **01:37:24 · Speaker 2:** Našlo je nějak...
- **01:37:28 · Speaker 1:** Ano?
- **01:37:30 · Speaker 2:** Všechno to tam máte pošlu, i ten starý repozitář do toho starého, nebo chcete to někam jinam doslat?
- **01:37:36 · Speaker 1:** Já to budu procházet, takže si to dohledám.
- **01:37:38 · Speaker 2:** Takže když jsem to tam všechno pušlil i do toho starého, ten starý projekt do toho starého...
- **01:37:42 · Speaker 1:** Já si to dohledám, jo? Já si pod tvým účtem najdu všechny repozitáře a takovou, v pohodě.
- **01:37:50 · Speaker 1:** Tak jo, na shledaně.
