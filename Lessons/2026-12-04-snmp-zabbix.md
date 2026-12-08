# 4. 12. 2026 – SNMP a monitoring v Zabbixu

![SNMP, pfSense a Zabbix Appliance](images/2026-12-04-snmp-zabbix.svg)

**Předmět:** Operační systémy (SPOŠ DK) · **Zdroj:** souhrn nahrávky Plaud `f_01a24032086b7edd9f5e1991981dc93d`

## Souhrn

Hlavním tématem bylo sledování síťových zařízení v Zabbixu pomocí SNMP. Na příkladu pfSense se probíralo, jak získat údaje ze zařízení bez Zabbix agenta, jak propojit virtuální stroje a jak připravit Zabbix Appliance 8. Vyučující se také vrátil k odevzdaným pracím a požadavku na funkční výsledek.

## SNMP a monitoring zařízení

- Zabbix agent se instaluje přímo na sledovaný systém. U přepínačů, routerů a dalších zařízení lze často místo něj použít **SNMP**.
- Přes SNMP lze sledovat například stav portů, rychlost rozhraní a počitadla síťového provozu. Zabbix umí porty automaticky objevit pomocí šablon.
- Hodnoty SNMP popisují soubory **MIB**. Pro ruční ověření odpovědi zařízení se hodí nástroje `snmpget` a `snmpwalk`.
- Ve cvičení se mají použít SNMP v1 nebo v2c. Komunitní řetězec `public` je vhodný jen pro testovací prostředí: tyto verze jej přenášejí bez šifrování. SNMP v3 přidává zabezpečení, ale nastavuje se složitěji.
- Dotazy běžně míří na port **UDP 161**. Zařízení může samo posílat události jako **SNMP trapy** na port **UDP 162**. U UDP může při ztrátě paketů chybět odpověď, což se může projevit v monitoringu.

## pfSense a síť virtuálních strojů

- Jako monitorované zařízení poslouží pfSense. SNMP je v něm potřeba zapnout, nastavit komunitu a ověřit, že odpovídá na dotazy.
- Virtuální stroje s pfSense a Zabbixem musí mít společnou síť a adresy ze stejného rozsahu. Bez propojení se neuvidí.
- Vyučující ukázal i další možnost: na pfSense lze nainstalovat Zabbix agenta nebo proxy. Proxy může sbírat údaje ze sítě, do které samotný Zabbix server přímo nevidí.

## Zabbix Appliance 8

- Pro společnou práci byla doporučena předpřipravená **Zabbix Appliance 8**. Studenti si ji mají stáhnout a importovat do VirtualBoxu.
- Po prvním spuštění nechte dokončit úvodní nastavení a ověřte běh Zabbix serveru. Pro webové rozhraní lze nastavit přesměrování portu z hostitele na port 80 virtuálního stroje.
- Pro pozdější spojení s pfSense přidejte druhou síťovou kartu a nastavte vnitřní síť. Následně nakonfigurujte adresu druhého rozhraní.
- Vlastní instalace Zabbixu zůstává možná, pokud je funkční a celý postup i konfigurace jsou součástí odevzdané práce.

## Odevzdané práce

- Použití AI při přípravě řešení je dovolené. Student však musí rozumět tomu, co odevzdal, a umět předvést funkční výsledek.
- Repozitář musí obsahovat vlastní změny, upravený popis a potřebné soubory. Pokud školní repozitář nefunguje, domluvte s vyučujícím jiný způsob odevzdání.
- Vyučující plánoval práce ještě ručně zkontrolovat; při chybějící nebo nesprávně zapsané známce ho mají studenti kontaktovat.

## Co udělat po hodině

1. Stáhněte a spusťte Zabbix Appliance 8 ve VirtualBoxu. Ověřte, že běží server i webové rozhraní.
2. Připravte druhé síťové rozhraní pro propojení s pfSense a ověřte komunikaci.
3. Doplňte odevzdaný repozitář o vlastní změny, popis a důkaz funkčnosti.

> Tento přehled vychází z automaticky vytvořených poznámek Plaudu. Technické detaily a termíny si při práci ověřte v aktuálním zadání předmětu.
