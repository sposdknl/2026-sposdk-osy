# 18. 12. 2026 – Monitoring pfSense a testování provozu

![18. 12. 2026 – Monitoring pfSense a testování provozu](images/2026-12-18-pfsense-zabbix-provoz.svg)

> Původní souhrn vytvořený Plaud AI. Grafický náhled je místní ilustrace tématu, nikoli obrázek z Plaudu.

**Výuka pro studenty zaměřená na pfSense a Zabbix** navázala na předchozí monitorování pomocí SNMP. Hlavním cílem bylo zprovoznit prostředí, upravit sběr dat a ověřit měření generovaným provozem.

## Prostředí pfSense — zprovoznění přes Vagrant

Pro práci se znovu připraví pfSense a Zabbix. Studenti mají postup zprovoznění zvládnout tak, aby prostředí později dokázali nastavit a zdokumentovat pro svou práci.

- **pfSense**: Vnitřní síť je nastavená na `192.168.42.1`. Studenti mohou použít vlastní instalaci Zabbixu nebo připravenou appliance.
- **Appliance**: Dokumentace ji označuje jako AlmaOS, ale používá CentOS Stream. Nastavení sítě se mezi verzemi liší; ve verzi 10 se konfiguruje jinak než ve verzi 8. Minule se potřebnou konfiguraci podařilo nastavit pomocí příkazového řádku.
- **Aktualizace**: Zabbix 8.0.1 je zatím ve druhé release candidate verzi, proto učitel nedoporučil appliance nahrazovat novou verzí. Vlastní instalace může automatizovat kroky a získat poslední verzi.
- **Přístup**: Appliance po startu zobrazí rozhraní a jednoduché menu pro ovládání firewallu. WAN získává veřejnou adresu přes DHCP; další počítač ve vnitřní síti může také získat adresu přes DHCP. U webového rozhraní prohlížeč varuje před certifikátem od výrobce. Přihlašovací údaje nejsou výchozí údaje běžné instalace.
- **Chyba při startu**: Na Windows se někdy objeví chybová hlášení jádra a appliance se spustí až po dalším restartu. Učitel problém nevyřešil; po restartu se systém obvykle spustí správně.

## SNMP — zabezpečení a nastavení v Zabbixu

Čistá appliance nemá SNMP nakonfigurované, takže samotné přiřazení šablony ke sběru dat nestačí. Je třeba nastavit SNMP na pfSense i odpovídající makro v Zabbixu.

- **Komunita**: Ve výchozím stavu se používá `public`. Učitel ji změnil na jinou hodnotu a stejnou hodnotu pak nastavil v makru hosta v Zabbixu. Konkrétní novou hodnotu nelze z nahrávky spolehlivě určit.
- **Nešifrovaná komunikace**: SNMP verze 2c komunikaci nešifruje; komunita je jediným nastavením tohoto typu, které učitel ukázal.
- **Rozhraní**: SNMP má běžet pouze na LAN, ne na WAN. Učitel to označil za bezpečnostní opatření, protože povolení SNMP na internetu a ponechání komunity `public` by umožnilo cizím lidem získávat informace o routeru.
- **Makra**: Hodnotu komunity lze převzít ze šablony nebo globálního makra a přepsat ji na hostu. Makro hosta má přednost před globálním makrem; v ukázce se u hosta zobrazily obě hodnoty.
- **Kontrola dat**: Po nastavení se v Zabbixu objevila data v „Latest data“ a provoz také na dashboardu. Učitel ukázal možnost přidat šablonu pro kontrolu certifikátu; ta může upozornit, že certifikát není důvěryhodný, protože jeho kořenový certifikát není v prohlížeči uložený.
- **Kolize šablon**: Obecná SNMP šablona se může překrývat se šablonou pfSense, například u ICMP pingu a dalších stejných klíčů. V takovém případě je třeba pfSense šablonu odebrat nebo jednu ze šablon upravit a duplicitní položky odstranit.

## Zabbix — intervaly sběru a úpravy šablon

Při testování se ukázalo, že výchozí interval sběru je pro laboratorní měření příliš dlouhý. Učitel upravil šablonu pfSense tak, aby se vybrané hodnoty sbíraly častěji.

- **Výchozí interval**: Vybrané síťové položky se aktualizovaly jednou za minutu. Proto mohl Zabbix při krátkých testech zachytit jen část provozu.
- **Změna intervalu**: Učitel hromadnou úpravou změnil interval vybraných položek na 10 sekund. Změna se týkala položek s minutovým intervalem, nikoli všech položek v šabloně. Po uložení může chvíli trvat, než změnu převezme server a aktualizuje cache.
- **Úprava šablon**: Pro školní ukázku učitel upravil přímo dodanou šablonu pfSense. V praxi doporučil vytvořit její klon, aby pozdější aktualizace nepřepsala vlastní změny.

## Zabbix agent na pfSense — další zdroj systémových dat

Vedle SNMP učitel předvedl instalaci Zabbix agenta přímo na pfSense. Agent má doplnit informace, které samotná šablona pfSense nezobrazuje.

- **Instalace**: Balíček se instaluje v grafickém rozhraní pfSense přes správce balíčků. Zabbix Agent 8 ještě není pro FreeBSD v balíčcích dostupný; jako nejbližší možnost učitel ukázal verzi 7.4.
- **Konfigurace**: V nastavení služby se zapne agent, uvede adresa serveru `192.168.42.2` a nastaví stejný název hosta jako v Zabbixu. Port zůstává `10050`; ostatní volby lze ponechat výchozí. Šifrování je dostupné, ale v ukázce ho učitel nenastavil.
- **Šablona FreeBSD**: Protože pfSense běží na FreeBSD, učitel přiřadil šablonu FreeBSD pro Zabbix agenta. Dashboard pak zobrazil další systémové informace, včetně vytížení procesoru.
- **Duplicitní položky**: Síťová rozhraní se sbírají přes SNMP i agenta. Učitel upozornil, že některé údaje se tak mohou zobrazovat dvakrát.
- **Zabbix proxy**: Učitel popsal možnost doinstalovat na pfSense také proxy. Ta by sbírala data od agentů ve vzdálené vnitřní síti a předávala je serveru. Proxy nemá webové rozhraní; učitel uvedl, že jich ve svém prostředí používá desítky.

## iperf3 — generování provozu a ověření grafů

Učitel vytvořil síťový provoz, aby ověřil, zda se jeho změny projeví v grafech Zabbixu i ve vytížení pfSense. Testy také ukázaly omezení výchozího intervalu sběru.

- **Test přes příkazový řádek**: Učitel nainstaloval iperf3 na pfSense a spustil test proti serveru v síti `192.168.42.0/24`. Ukázal příklad s 10 paralelními spojeními po dobu 60 sekund a poté generoval provoz o rychlosti 500 Mbit/s. Na straně příjemce musel běžet iperf3 v režimu serveru.
- **Výsledek testu**: Při dvou spuštěních testu se v grafu Zabbixu projevil jen omezený nárůst, protože některé položky měly minutový interval. Provoz se zároveň projevil ve vytížení procesoru virtuálního firewallu.
- **Interval sběru**: Po změně intervalu na 10 sekund učitel ukázal, že se měření aktualizuje častěji. Na následném testu, při kterém poslal 800 Mbit/s, vzrostlo vytížení procesoru a v grafu se objevil odpovídající nárůst. Učitel později spustil také test s rychlostí 1 Gbit/s; chtěl v grafech sledovat delší špičku.
- **Výkon appliance**: Virtuální stroj měl 2 jádra a 2 GB paměti. Učitel uvedl, že při testech lze zkoumat, jaký provoz stroj zvládne, případně mu přidělit více prostředků.
- **Ovládání iperf3**: Učitel zkoušel také grafické rozhraní v pfSense, ale nepodařilo se mu z něj test správně spustit. Příkazový řádek mu připadal jednodušší; postup pro grafické rozhraní slíbil do zadání nedávat.
- **TCP a UDP**: Učitel zopakoval, že TCP ověřuje doručení dat pomocí navázání spojení a je spolehlivější. UDP data odešle, ale neověřuje, zda dorazila. Rozdíl uvedl jako možnou otázku u maturity.

## Vytížení procesoru — systémový čas a přerušení

Graf agenta umožnil sledovat, jak test síťové propustnosti zatěžuje procesor. Učitel vysvětlil rozdíl mezi systémovým a uživatelským vytížením a podal stručný výklad přerušení.

- **Systém a uživatel**: Síťový provoz zvýšil systémový čas procesoru. Učitel vysvětlil, že systémový čas souvisí s prací operačního systému a zařízením; vytížení aplikacemi by se projevilo v uživatelském čase.
- **Přerušení**: Učitel popsal IRQ jako signál, který přeruší aktuální činnost procesoru, aby mohl obsloužit jiný úkol. Propojil je s přepínáním kontextu, registry a souběžným během procesů. Výklad označil za zjednodušený a poznamenal, že architektura se liší mezi Intelem a Apple.
- **Vícejádrové procesory**: Uvedl, že současné procesory mohou mít více jader a že virtuálnímu stroji lze přidělit určitý počet virtuálních jader. Pro příklad zmínil starší server v kanceláři s 80 jádry.

## Film *Piráti ze Silicon Valley* — historie Apple a Microsoftu

V části mimo praktickou výuku učitel doporučil film *Piráti ze Silicon Valley* jako přístupné zpracování historie IT. Považoval ho za starší, ale stále zajímavý pohled na ranou historii Apple a Microsoftu.

- **Historie firem**: Film podle učitele zachycuje vznik Apple, jeho počátky v garáži a soupeření s Microsoftem. Zmiňuje také, jak Microsoft získal DOS od jeho autora.
- **Xerox a grafické rozhraní**: Učitel popsal scénu, v níž se Apple seznamuje s technologií Xeroxu. Xerox podle něj vyvíjel myš a prvky grafického rozhraní ve spolupráci s vysokými školami; Apple je rychle převzal a použil v počítači Lisa.
- **Steve Jobs**: Film podle učitele ukazuje také Jobsovo tvrdé jednání s lidmi a jeho osobní život.
- **Hodnocení**: Učitel uvedl, že film z roku 1999 má na ČSFD 75 %. Zmínil také pozdější film o Jobsovi a ukázku na YouTube.

## Výukové nástroje a generování 3D modelů

Na závěr učitel ukázal webový simulátor operačních systémů a vlastní pokusy s generováním 3D modelů pomocí AI. Šlo o ukázky možností, nikoli o součást úkolu s monitoringem.

- **OS Simlab**: Simulátor, který připisoval Láďovi, nabízí prostředí Linuxu i Windows, strukturu adresářů, příkazy jako `ls` a `dir` i úlohy se soubory a složkami. Některé příkazy podle učitele nefungovaly přesně, protože jde o emulátor. Doporučil ho k procvičování bez instalace.
- **Porovnání modelů**: Učitel nechal několika AI nástroji vytvořit model domečku podle krátkého zadání. Claude vytvořil jednoduchý model, Codex dopadl podle něj nejlépe a Copilot nejhůře. Výsledky bylo možné stáhnout pro Blender a jako soubory STL; některé části by se musely tisknout zvlášť.
- **Fotka na 3D model**: Zmínil službu, která podle fotografie vytvoří 3D model, a příklad svatebního zasedacího pořádku s vytištěnými hlavami hostů. Sám podobný pokus s fotografií kamarádky označil za komický. Zmínil také možnost propojit Blender s nástroji přes MCP server.

## Action Items

**@studenti**
- [ ] Zprovoznit prostředí pfSense a Zabbix, nakonfigurovat ho a zdokumentovat pro práci

---

Zdroj: Plaud, ID záznamu `f_01a2884fe50f7a06993e6fbfd2ce0460`. Mimo Plaud byly odstraněny nefunkční interní odkazy na přepis.

