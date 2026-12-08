# 4. 12. 2026 – SNMP a monitoring v Zabbixu

![4. 12. 2026 – SNMP a monitoring v Zabbixu](images/2026-12-04-snmp-zabbix.svg)

> Původní souhrn vytvořený Plaud AI. Grafický náhled je místní ilustrace tématu, nikoli obrázek z Plaudu.

**Výuková hodina učitele se třídou** se věnovala monitorování síťových zařízení a práci se Zabbixem; hlavním tématem bylo získávání údajů přes SNMP tam, kde nelze použít agenta. Součástí hodiny byla instalace Zabbix Appliance, připomínky k odevzdaným pracím a ukázka využití AI při tvorbě 3D modelů.

## Odevzdané práce — AI je povolená, výsledek musí fungovat

Učitel práce zatím neoznámkoval; automatické hodnocení AI chce ještě projít ručně. Zdůraznil, že AI nezakazuje, ale studenti musí rozumět tomu, co odevzdávají, a doložit funkční výsledek.

- **Použití AI**: Je povolené a učitel ho podporuje. Pokud práce působí jako výrazně vytvořená AI, může chtít, aby ji student předvedl a vysvětlil. Když nebude fungovat, známku sníží.
- **Termín hodnocení**: Známkování očekává přibližně během příštího týdne. Studenti mohou práci ještě dodělat; kdo usiluje o jedničku, měl by doložit, že řešení opravdu funguje.
- **Odevzdání v repozitáři**: U jednoho studenta učitel zjistil, že repozitáře obsahují pouze původní zadání a žádné provedené změny. Požadoval upravený README, odstranění starých materiálů a odevzdání funkčního Vagrant souboru s popisem práce.
- **Náhradní odevzdání**: Pokud student nedokáže použít školní repozitář, může využít vlastní repozitář. Učitel připustil i odevzdání ZIPem nebo jiným způsobem, pokud v něm uvidí funkční výsledek; slíbil, že podle něj může známku změnit.
- **Oprava známky**: Kdo dostal pětku kvůli chybějícím změnám nebo potížím s repozitářem, může se učiteli ozvat v chatu a předložit výsledek. Učitel řekl, že známky opraví, pokud byla pětka neoprávněná a student práci doplnil.

## pfSense a SNMP — monitoring zařízení bez agenta

Další praktická část navazuje na dosavadní práci se Zabbix agenty. Studenti si mají v dalších hodinách zprovoznit pfSense a použít ho k monitorování síťového zařízení.

- **pfSense a OPNsense**: Učitel je popsal jako podobné routerové systémy postavené na FreeBSD s webovým rozhraním pro konfiguraci. OPNsense označil za evropský sesterský projekt pfSense, který je podle něj americký; uvedl také, že se projekty dříve vyvíjely společně a později se rozdělily.
- **Proč SNMP**: Agent Zabbixu se instaluje na monitorovaný server. U zařízení, kam agenta instalovat nelze, lze informace získávat přes SNMP.
- **Údaje ze zařízení**: SNMP může poskytovat stav portů, jejich rychlost a počitadla provozu, například počty přijatých a odeslaných paketů nebo informace o ztrátách. Když se port odpojí, změní se jeho stav; Zabbix může tento stav zachytit.
- **Automatické zjišťování portů**: Zabbix umí pomocí šablon automaticky zjistit počet portů a vytvořit pro ně sledované položky. Učitel uvedl, že ve starších verzích bylo nutné definovat položku pro každý port zvlášť.
- **Implementace**: Net-SNMP je dlouhodobě vyvíjený open-source projekt, který používá řada zařízení. pfSense a OPNsense podle učitele používají také vlastní démona BSNMP; u linuxových zařízení, například produktů UniFi, může být součástí systému Net-SNMP.
- **Školní síť**: Učitel uvedl, že školní přepínače a přístupové body jsou monitorovány přes SNMP. Na správě se podle něj podílí Dan Záruba; zmínil několik běžících instancí Zabbixu, jejichž přesný počet si nebyl jistý.
- **Přenos na školních přepínačích**: Ukázal grafy provozu na portech a automaticky zjištěné porty. Některé agregované porty nebyly odfiltrované, takže zobrazení nebylo všude přehledné.
- **MIB**: Soubory MIB popisují, co jednotlivé hodnoty SNMP znamenají. U pfSense učitel vyzdvihl knihovnu poskytující údaje o paketovém filtru, tedy firewallovém mechanismu z OpenBSD používaném také v OPNsense.
- **Porty SNMP**: Učitel uvedl port 161 pro dotazování a port 162 pro SNMP trapy. Zařízení lze nastavit i na jiném portu, ale doporučil držet se standardu, protože nestandardní nastavení se hůře dohledává.
- **Paketový filtr a firewally**: V návaznosti na MIB zmínil, že firewall je dnes běžnou součástí operačních systémů. V Linuxu uvedl starší iptables a novější nftables; pravidla lze používat na jednotlivých serverech a omezovat komunikaci také na přepínačích.

## Verze SNMP, zabezpečení a komunikace

Učitel vysvětlil rozdíly mezi verzemi SNMP a mezi UDP a TCP. Pro cvičení plánuje použít SNMP v1 nebo v2c, nikoli v3.

- **Komunitní řetězec**: U SNMP v1 a v2c přístup řídí komunitní řetězec; výchozí hodnota bývá `public`. Učitel upozornil, že se tento řetězec nemá ponechávat na běžném zařízení, protože SNMP v1 a v2c ho po síti nešifrují.
- **Komunita `public` při testování**: Ve výukovém prostředí je podle učitele vhodná, protože ji není třeba nastavovat. Zmínil, že nástroje v Metasploitu mohou přes ni získat informace, které zařízení poskytuje.
- **SNMP v3**: Přidává šifrování a konfiguraci uživatelů, ale její nastavení je složitější na straně monitorovaného zařízení i systému, který ho sleduje. Šifrování ztěžuje odposlech dat; učitel neřekl, že ho znemožňuje.
- **Volba pro cvičení**: Pro praktickou práci se mají použít SNMP v1 nebo v2c. Učitel řekl, že v rámci cvičení nebudou zapínat SNMP v3, ačkoli ho lze zvolit při potřebě vyšší bezpečnosti.
- **Dotazování a trapy**: Zabbix může zařízení pravidelně dotazovat, případně přijímat SNMP trapy, které zařízení samo odešle při události. Jako příklad učitel uvedl diskové pole, které může poslat zprávu o vadném disku, i když na něm nejde použít běžné dotazování.
- **Příjem trapů**: Zabbix umí trapy přijímat prostřednictvím služby SNMP Trap Daemon. Učitel uvedl, že trapy běží přes UDP na portu 162.
- **UDP a TCP**: UDP odešle data bez potvrzení, takže odesílatel neví, zda dorazila. TCP používá potvrzení doručení a může znovu poslat chybějící pakety; učitel ho proto označil za spolehlivější. Samotnou rychlost jako rozdíl mezi protokoly odmítl.
- **Možné ztráty**: SNMP používá UDP, takže při přetížené síti se mohou pakety ztrácet. To může způsobit problémy nebo falešné indikace v monitoringu.
- **Hromadné požadavky**: Zabbix může v jednom požadavku získávat více hodnot; podle učitele tím omezuje část problémů spojených s dotazováním přes SNMP.
- **Nástroje Net-SNMP**: Učitel zmínil `snmpget` pro získání jednotlivých hodnot a `snmpwalk` pro procházení stromu hodnot. Správný výpis závisí na funkčním SNMP, správné komunitě a cílovém zařízení.

## Zprovoznění pfSense a propojení virtuálních strojů

PfSense lze spustit ve VirtualBoxu nebo pomocí Vagrantu. Starší Vagrant konfigurace v zadání odpovídá pfSense 2.7.2; u verze 2.9 se způsob instalace změnil.

- **Instalace pfSense**: Komunitní verze se stahuje přes obchod pfSense a stažení vyžaduje registraci. Pro cvičení se hodí ISO; učitel řekl, že soubor může stáhnout a poskytnout. pfSense Plus popsal jako verzi obvykle dodávanou na hardwaru firmy Netgate.
- **Vagrant**: Připravený Vagrant soubor zatím není upravený pro novější verzi pfSense. Učitel uvedl, že zadání aktualizuje.
- **Verze Zabbixu**: Starší zadání počítá se Zabbixem 7, zatímco třída má pracovat se Zabbixem 8.
- **Síť mezi stroji**: Virtuální stroj s pfSense a virtuální stroj se Zabbixem potřebují společnou síťovou adresaci, aby spolu komunikovaly. Bez další konfigurace se neuvidí.
- **Druhé rozhraní**: Učitel připravil konfiguraci pro druhou síťovou kartu linuxového stroje. Studenti ji mají přidat do příslušného adresáře a nastavit jí pevnou adresu; pfSense má dostat adresu ze stejného rozsahu.
- **SNMP na zařízení**: Před monitorováním je třeba SNMP na zařízení zapnout a nakonfigurovat. V pfSense se služba nastavuje v části Services; port musí být vyplněný, další údaje, například umístění a systémový kontakt, povinné nejsou, ale učitel doporučil je uvést.
- **Ověření nastavení**: Funkčnost lze ověřit nástroji Net-SNMP. Výpis může ukázat systémové údaje, verzi systému či jádra, název zařízení a hodnoty nastavené v kontaktním a lokalizačním poli.
- **Alternativa k SNMP**: Do pfSense a OPNsense lze podle učitele nainstalovat Zabbix agenta, případně proxy. Agent může sledovat router podobně jako běžný operační systém; proxy umožňuje monitorovat zařízení uvnitř sítě ze Zabbix serveru mimo ni.
- **Ukázka proxy**: Učitel předvedl vlastní infrastrukturu, v níž pfSense routery provozují Zabbix proxy. Přes jednu z nich monitoruje zařízení v jiné síti, včetně přístupových bodů, přepínače, syslog serveru a platebního terminálu.
- **Přístup agenta a SNMP**: Na pfSense lze podle učitele použít Zabbix agenta instalovaného z balíčku, nebo SNMP. V článku, který zmínil, popsal nastavení a údaje jako verzi agenta, CPU a síťový provoz.
- **Grafy provozu**: Na ukázce Starlinku zobrazil příchozí a odchozí provoz. Zelená křivka představovala downlink a modrá uplink; barvy lze změnit.

## Zabbix Appliance — instalace a druhá síťová karta

Učitel doporučil pro společnou práci Zabbix Appliance, protože poskytuje jednotné předpřipravené prostředí. Alternativou zůstává vlastní instalace přes Vagrant.

- **Dostupnost**: Appliance ve formátu OVF si mají studenti stáhnout samostatně ze stránky Zabbixu pro verzi 8. Učitel chtěl soubor umístit na sdílený disk, ale neměl k němu potřebná práva.
- **Systém appliance**: Učitel uvedl, že připravená instalace používá AlmaLinux 8. Starší verze distribuce podle něj pro tuto práci nevadí.
- **Import a první spuštění**: Archiv je třeba rozbalit, OVF importovat do VirtualBoxu a nechat virtuální stroj dokončit počáteční nastavení. Učitel varoval, že předčasné vypnutí může instalaci přerušit.
- **Ověření běhu**: Doporučil sledovat start v terminálu a kontrolovat log Zabbix serveru. Ukázal také kontrolu tabulek databáze Zabbix.
- **Přístup přes web**: V síťovém nastavení VirtualBoxu je třeba nastavit port forwarding z localhostu na port 80 ve virtuálním stroji. Jako příklad uvedl přístup přes `127.0.0.1:8080`; podle potřeby lze nastavit i přesměrování pro SSH.
- **Druhá síťová karta**: Pro pozdější propojení s pfSense se má ve VirtualBoxu povolit druhá síťová karta a nastavit jako vnitřní síť s názvem `inet net`. Učitel předvedl, že appliance pak může mít rozhraní `eth0` a `eth1`.
- **Konfigurace v systému**: Síťové nastavení se liší podle distribuce. Pro Red Hat-like systém učitel připravil soubor `ifcfg-eth0:1` s konfigurací rozhraní; po jeho vložení do uvedeného adresáře je třeba restartovat síťovou službu.
- **Podmínka zadání**: Studenti mohou použít vlastní instalaci Zabbixu, pokud bude funkční a její kompletní konfigurace bude součástí odevzdaného zadání. Appliance označil pro tento případ za jednodušší variantu.

## Praktická ukázka 3D modelování pomocí AI a MCP

V samostatné ukázce učitel předvedl propojení AI s Blenderem a FreeCADem přes MCP servery. Zdůraznil, že vytvořené výkresy nejsou dost přesné pro bezvýhradné použití.

- **MCP**: Popsal ho jako standardizovaný protokol, kterým může AI komunikovat s aplikací nebo službou. Zmínil také MCP server pro Zabbix, který přes API může odpovídat na dotazy o hostech a šablonách.
- **Model hospody**: Učitel nechal pomocí dronu pořídit snímky objektu, z nichž fotogrammetrie vytvořila 3D model. Model obsahoval i okolní prvky, a proto ho bylo třeba oříznout, aby šel vytisknout.
- **Blender a FreeCAD**: MCP server v Blenderu vytvořil z modelu pohledy a další podklady. Druhý server, napojený na FreeCAD, z těchto dat připravil souřadnice a překreslený model budovy.
- **Přesnost a čas**: Výsledek nebyl přesný; některé detaily zachycené na fotografiích se do modelu promítly chybně nebo se musely odstranit. Samotné vytvoření výkresu podle učitele trvalo asi **5 minut**, zatímco nastavení MCP serverů mu zabralo více času.
- **Další generované modely**: Učitel ukázal model domu se sedlovou střechou, obytného vozu s kolem a kajakem a hasičského auta ve stylu LEGO. Některé části by před tiskem vyžadovaly úpravy.
- **Úprava existujícího modelu**: Předvedl také úpravu jednoduché figurky anděla podle textového pokynu. Uvedl, že výstupy lze exportovat ve formátech vhodných pro 3D tisk.
- **Vlastní zkoušení**: Doporučil studentům vyzkoušet MCP servery, pokud je tato práce baví. Zmínil i placený Codex, který při svých pokusech používal.

## Další možnosti Zabbixu — MCP a mobilní aplikace

Učitel uvažoval o praktické ukázce MCP serveru pro Zabbix, ale zatím ji neměl ověřenou. Zmínil také oficiální mobilní aplikaci dostupnou se Zabbixem 8.

- **MCP pro Zabbix ve škole**: Učitel chce vyzkoušet napojení MCP serveru na Zabbix a případně školní Copilot. Výsledek zatím nemá otestovaný.
- **Školní Copilot**: V hodině zaznělo, že dostupné školní prostředí umožňuje používat chat; možnost přímého nasazení Copilotu na desktop učitel teprve chtěl prověřit.
- **Mobilní aplikace**: Zabbix 8 podle učitele přinesl oficiální aplikaci pro Apple i Google. K jejímu propojení se Zabbixem je potřeba také bridge, který zajišťuje komunikaci.
- **Stav ukázky**: Učitel aplikaci nainstaloval, ale propojení ještě nezprovoznil. Popsal, že aplikace může zobrazovat stav, upozornění a dashboardy a umožnit některé operace.

## Action Items

**@studenti**
- [ ] Stáhnout a importovat Zabbix Appliance pro verzi 8 do VirtualBoxu a ověřit, že instalace doběhla a Zabbix běží, do konce hodiny

**@student**
- [ ] Doplnit odevzdávanou práci tak, aby obsahovala vlastní změny a funkční výsledek; odevzdat ji v repozitáři nebo jiným dohodnutým způsobem

**@učitel**
- [ ] Ohodnotit práce po ruční kontrole, přibližně během příštího týdne
- [ ] Otestovat napojení MCP serveru na Zabbix a prověřit možnost využít školní Copilot

---

Zdroj: Plaud, ID záznamu `f_01a24032086b7edd9f5e1991981dc93d`. Mimo Plaud byly odstraněny nefunkční interní odkazy na přepis.
