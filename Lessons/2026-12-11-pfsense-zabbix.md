# 11. 12. 2026 – Propojení Zabbixu s pfSense

![11. 12. 2026 – Propojení Zabbixu s pfSense](images/2026-12-11-pfsense-zabbix.svg)

> Původní souhrn vytvořený Plaud AI. Grafický náhled je místní ilustrace tématu, nikoli obrázek z Plaudu.

**Výklad pro studenty o přípravě virtuálního firewallu a jeho monitorování v Zabbixu** navázal na předchozí instalaci Zabbixu. Hlavním cílem bylo propojit obě virtuální zařízení, ověřit síťové spojení a rozběhnout sběr dat přes ICMP a SNMP.

## Volba instalační cesty a firewallu

Studenti budou moci pro další zadání použít připravenou appliance, nebo vlastní instalaci vytvořenou pomocí svých skriptů. Zvolenou variantu mají zapsat do souboru, aby ji vyučující mohl při hodnocení rozlišit.

- **OPNsense**: Vyučující připustil jeho použití jako alternativy k pfSense a označil je za bonus, který může při úspěšném dokončení přinést lepší známku. Oba produkty stojí na FreeBSD; liší se hlavně webovým rozhraním, zatímco některé servisní nabídky a základní postupy zůstávají podobné.
- **Další firewally**: Zmínil linuxové alternativy, například VyOS, a připustil, že mohou fungovat na fyzickém hardwaru i v cloudu. Podrobné srovnání s pfSense však neplánoval.
- **Komunitní a komerční verze**: pfSense Community Edition je volně dostupná pro nekomerční použití. pfSense Plus nabízí společnost Netgate, mimo jiné pro svůj hardware; podmínky komunitní verze podle vyučujícího nedovolují prodávat hardware s předinstalovaným pfSense.
- **Instalační obraz**: Při vlastní instalaci se vybírá verze a typ obrazu. Stažení instalačního ISO vyžaduje účet a výběr přes obchod výrobce; samotné stažení nic nestojí. Instalátor nabízí volbu souborového systému, například UFS nebo ZFS, a další možnosti. Vyučující poznamenal, že instalace je oproti dřívějšku složitější.
- **Výkon**: pfSense je softwarový firewall nad FreeBSD, zatímco některé drahé firewally využívají specializovanou hardwarovou akceleraci síťového provozu. Vyučující ukázal také podporu AES-NI pro šifrovací operace a uvedl, že vhodný hardware může zrychlit například VPN a IPsec.

## Vlastní appliance pfSense a zdroj boxů

Stávající sdílený box pfSense ve verzi 2.7.2 už podle vyučujícího nebyl dále vyvíjen, proto připravil vlastní.

- **Ukončování katalogu**: Vagrant jako program nekončí; změny se týkají infrastruktury kolem něj. Přidávání nových obrazů do používaného portálu bylo pozastaveno a vyučující očekává, že portál po přechodném provozu vypnou. Mohou tak přestat být dostupné obrazy používané ve školních skriptech, včetně obrazů Debianu.
- **Příprava firewallu**: Vyučující vytvořil čistou instalaci pfSense ve VirtualBoxu. Kvůli ZFS musel přidělit přibližně 16 GB disku. Pro výukové účely vypnul část filtrování a nechal firewall otevřený, aby zařízení při úvodním testování neblokovalo provoz. Upozornil, že takové nastavení není vhodné pro běžné nasazení.
- **Box a vydání**: Z virtuálního stroje vytvořil box a zveřejnil jej jako binární release, protože soubor o velikosti několika gigabajtů nelze pohodlně ukládat jako běžný soubor v repozitáři. K vydávání lze použít webové rozhraní nebo příkazový nástroj GH.
- **Číslování verzí**: Vlastní vydání boxu označil jako **2.9.3**, protože potřeboval opravit chybu a vydat novou variantu. Toto číslo je verzí boxu a nemusí odpovídat verzi pfSense. Vyučující rozlišil box 2.9.3 od verze pfSense Community Edition 2.9.2, kterou uváděl jako aktualizovanou verzi systému.
- **Nastavení Vagrantu**: Projekt obsahuje Vagrantfile a soubor JSON s názvem boxu, architekturou, URL ke stažení a kontrolním součtem. Vagrantfile umožňuje určit vlastní zdroj boxu a nastavit typ síťového rozhraní VirtualBoxu. Kontrolní součet slouží k ověření staženého souboru.
- **Podporované počítače**: Box používá architekturu AMD64, takže podle vyučujícího funguje ve Windows a Linuxu, ale ne na Macu s jiným typem procesoru.
- **Stažení boxu**: Vyučující zdůraznil, že box se stahuje přímo z jeho projektu, nikoli z katalogu Vagrantu. Příkaz `vagrant up` může chvíli trvat, protože box se musí nejprve stáhnout.
- **První spuštění**: Na Windows se při prvním startu objevovaly rozsáhlé chyby v logu, po restartu však virtuální stroj naběhl. Vyučující příčinu neznal a označil nastavení za nedoladěné; připustil, že by později mohl upravit box nebo připravit variantu pro OPNsense.
- **Přístup do webového rozhraní**: Přihlášení vede na `https://localhost:8443`. Prohlížeč upozorní na certifikát podepsaný samotným pfSense; výjimku je třeba při prvním přístupu schválit. Vyučující doporučil výchozí certifikát nepoužívat a místo něj nasadit vlastní certifikát nebo certifikát od jiné autority, například Let's Encrypt.

## Propojení Zabbixu a firewallu

Pro propojení je potřeba druhé síťové rozhraní na Zabbixu a rozhraní LAN na pfSense. Předchozí instalace Zabbixu měla první kartu připojenou do virtualizační sítě a druhou zatím bez adresy.

- **Adresy rozhraní**: Ve výsledném nastavení má pfSense na LAN statickou adresu **192.168.42.1** a Zabbix **192.168.42.2**. WAN pfSense dostává adresu přes DHCP od VirtualBoxu; vyučující ukázal adresu 10.0.2.15.
- **Důvod statické adresy**: pfSense poskytuje DHCP pro svou síť, proto má jeho LAN rozhraní pevně nastavenou adresu. Vyučující zvolil síť 192.168.42.0 s odkazem na číslo 42 z knihy *Stopařův průvodce po Galaxii*. Upozornil, že stejná síť může u některých studentů kolidovat s jinou používanou sítí.
- **Appliance Zabbixu**: Vyučující sdílel text síťové konfigurace a ukázal, jak se přihlásit do systému jako root. V prostředí bylo potřeba nastavit druhou síťovou kartu; pro vložení textu použil SSH přes port forwarding, protože práce přímo v konzoli byla nepohodlná. Pro SSH vytvořil uživatele s běžným účtem a poté přešel na root pomocí `su -`.
- **Oprava pokynů k síťové konfiguraci**: Vyučující nejprve hledal konfiguraci v cestě určené pro Alma Linux 8, ale adresář tam nebyl. Později zjistil, že appliance ve skutečnosti používá **Rocky Linux 10.2** a že dokumentace Zabbixu je v tomto bodě zastaralá. Síť se proto nastavuje pomocí `nmcli`; vyučující omluvil původní nesprávné navedení.
- **Ověření spojení**: Po nastavení adresy **192.168.42.2** vyučující ověřil ping na **192.168.42.1**. Spojení mezi Zabbixem a pfSense fungovalo.
- **Alternativní instalace Zabbixu**: Studenti mohou použít připravenou appliance, nebo doplnit druhé síťové rozhraní do vlastní instalace Zabbixu pomocí Vagrantfile. Vyučující uvedl, že ruční konfigurace v appliance vyžaduje hledání správného postupu; vlastní instalace může být jednodušší, pokud její skripty již připravili.

## Základní kontrola provozu přes ICMP

Vyučující přidal pfSense jako hosta v Zabbixu a přiřadil mu ICMP šablonu. Ta zatím kontroluje dostupnost, ztrátu paketů a dobu odezvy.

- **Kontrola paketů**: Pro zachycení provozu použil `tcpdump` na rozhraní ETH 1 Zabbixu. Nástroj v minimalistické instalaci chyběl, proto jej doinstaloval pomocí `dnf`. Zachycený ICMP provoz potvrzoval, že Zabbix posílá pakety na firewall.
- **Interval kontroly**: Výchozí interval ICMP šablony byl jedna minuta. Vyučující ukázal, že jej lze změnit například na 10 sekund; změna se v Zabbixu projeví až po načtení upravené konfigurace.
- **Výsledek testu**: Při předvedení Zabbixu nebyla zaznamenána ztráta paketů. Ukázané hodnoty zahrnovaly průměrnou odezvu **3,72 ms**, minimum **1,54 ms** a jednu odpověď kolem 5 ms. Při samostatném lokálním pingu byly odezvy přibližně 1,95 až 3 ms; při pingu na Seznam přibližně 8 až 10 ms.
- **Význam ICMP**: Vyučující vysvětlil, že ICMP slouží k diagnostickým a chybovým zprávám v sítích IP a nepoužívá porty jako TCP nebo UDP. Příkaz `ping` tento protokol využívá; Zabbix používá F-Ping, který nabízí více parametrů.
- **Zachytávání provozu**: Ukázal také Wireshark jako grafický nástroj pro výběr síťové karty, zachytávání a filtrování paketů. SSH provoz je šifrovaný, na rozdíl od Telnetu, takže zachycený obsah nelze jednoduše číst jako běžný text. Pro ukázku spojení mezi virtuálními zařízeními ale použil příkazovou řádku a `tcpdump`.
- **Rozšíření testu**: Vyučující připomněl, že při pingu cíle na internetu paket prochází více routery, takže odezva bývá vyšší než v místní síti. K určení cesty lze použít `traceroute`.

## SNMP na pfSense a kontrola pomocí SNMP Walk

Dalším krokem bylo zapnutí SNMP na pfSense a ověření, že zařízení vrací systémové údaje. Vyučující použil vestavěný démon BSNMP a uvedl, že lze vyzkoušet také jinou implementaci.

- **Nastavení služby**: Služba naslouchá na výchozím portu **161**. Vyučující vyplnil lokaci a kontakt a pro školní účely ponechal komunitu `public`. Ukázal také možnost omezit rozhraní, na kterém se SNMP binduje, a nastavil LAN.
- **SNMP Walk**: Pro kontrolu je potřeba doinstalovat nástroj SNMP Walk. Vyučující jej doplnil do Zabbixové appliance pomocí `dnf`; chyběly v ní také některé balíčky a manuálové stránky. Po doinstalování manuálového nástroje použil stránku příkazu jako nápovědu k parametrům.
- **Systémové údaje**: Dotaz s parametrem pro systémové informace vrátil například kontakt a lokaci zadané na pfSense. Bez omezení výpisu SNMP Walk vracel podstatně více údajů o systému; vyučující napočítal **6 301 řádků**.
- **Varianty démona**: Vyučující uvedl, že šablona Zabbixu odkazuje na vestavěný BSNMP démon. Existuje také balíček Net-SNMP, který lze doinstalovat a použít místo něj, ale jeho přínos v tomto cvičení neporovnával.
- **OPNsense**: Zabbix má podle vyučujícího také šablonu pro OPNsense. Předpokládal, že základní SNMP nastavení bude podobné, ale vlastní postup pro OPNsense v hodině neověřoval. Šablony nepředem porovnal; jejich souběžné použití by mohlo způsobit duplicitní či rušivý sběr stejných údajů.

## Zobrazení SNMP dat v Zabbixu

Po zapnutí služby lze pfSense monitorovat podrobněji než pouhou kontrolou dostupnosti. Vyučující přidal SNMP rozhraní a přiřadil šablonu pro pfSense.

- **Dvě kontroly**: Host v Zabbixu měl vedle agentového rozhraní také SNMP rozhraní. ICMP šablona ověřovala dostupnost; po přiřazení pfSense šablony začal Zabbix sbírat SNMP údaje.
- **Grafy**: Ukázaná šablona nabízela grafy filtrování paketů a síťového provozu. Vyučující dále otevřel nejnovější data, kde byly vidět jednotlivé monitorované položky včetně typu rozhraní a přenesených paketů.
- **Další možnosti**: Vyučující poznamenal, že lze do firewallu doplnit Zabbix agenta a sbírat další údaje. Tento postup však v hodině neprováděl.

## Zadání, hodnocení a další výuka

Vyučující oznámil, že zadání bude vyžadovat ověření SNMP na pfSense i jeho monitorování v Zabbixu.

- **Doklad SNMP**: Studenti mají nainstalovat SNMP Walk, zobrazit systémové údaje firewallu a odevzdat snímek obrazovky s příkazem. V kontaktní položce má být jejich jméno a příjmení.
- **Doklad monitorování**: Další část zadání má ověřit, že Zabbix monitoruje pfSense přes SNMP. Vyučující požadoval také snímek obrazovky s grafem; každý student má dodat vlastní, nikoli kopii od spolužáka.
- **Hodnocení**: Některé práce už předběžně ohodnotila AI, ale vyučující je ještě musí ručně projít. Plánoval zkontrolovat také případy s N a prázdné odevzdání; pokud se práce změnila, měl známku upravit. Opravu některých pětek slíbil projít během následujícího týdne.
- **Rozvrh**: Vyučující očekával ještě jednu hodinu, ale možnost jejího zrušení ověřoval se studenty. Bezprostředně po Novém roce s další hodinou nepočítal a předpokládal návrat ve druhém lednovém týdnu. Později uvedl, že 8. ledna nebude přítomen kvůli cestě na Javorku. O přesném průběhu prvních lednových hodin ještě rozhodnuto nebylo.

## Action Items
**@studenti**
- [ ] Odevzdat snímek obrazovky s výpisem SNMP Walk ze systému pfSense; uvést v kontaktní položce vlastní jméno a příjmení
- [ ] Nakonfigurovat v Zabbixu monitorování pfSense přes SNMP a odevzdat vlastní snímek obrazovky s grafem

**@vyučující**
- [ ] Upravit pokyny k síťové konfiguraci appliance tak, aby uváděly Rocky Linux 10.2 a postup přes NMCLI
- [ ] Ručně projít dosud nezkontrolované známky a během následujícího týdne upravit známky u změněných odevzdání

---

Zdroj: Plaud, ID záznamu `f_01a26450f1147215a7d7250099cb1fbd`. Mimo Plaud byly odstraněny nefunkční interní odkazy na přepis.

