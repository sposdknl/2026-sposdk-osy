# 27. 11. 2026 – Git a instalace Zabbixu

![27. 11. 2026 – Git a instalace Zabbixu](images/2026-11-27-git-zabbix.svg)

> Původní souhrn vytvořený Plaud AI. Grafický náhled je místní ilustrace tématu, nikoli obrázek z Plaudu.

**Výklad učitele studentům v hodině odborného předmětu** se zaměřil na odevzdání práce a instalaci Zabbixu. Učitel trvá na práci s Gitem a na důkazu, že instalace skutečně proběhla.

## Komunikace o předmětu a hodnocení — problémy řešit přímo

Učitel požádal studenty, aby případné výhrady a problémy probírali nejprve přímo s ním, ne přes jiné lidi. Nároky na studenty mají sloužit k tomu, aby je předmětem provedl a něco se naučili, ne k tomu, aby dostávali pětky.

- **Maturita**: Učitel neví, do jaké míry se předmět projeví u maturity; Jirka to studentům podle něj vysvětlil.
- **Hodnocení N**: Několik studentů dostalo N kvůli potížím s repozitáři, které nebyly založené nebo do nich nešlo vkládat kvůli oprávněním. Jeden student uvedl, že oprávnění upravil. Učitel se ujistil, že už chyba „permission denied“ nevyskakuje, a řekl, že práce s N ještě projde.

## Odevzdání práce — Git je požadovaný způsob

Učitel chce odevzdanou práci v repozitáři, aby si studenti osvojili základní práci s Gitem. **Přednost má vlastní repozitář a odevzdání jeho odkazu v chatu nebo přes Teams**; ZIP připustil jako krajní možnost.

- **Git**: Studenti mají pracovat s příkazy `git add`, `git commit` a `git push`. Učitel nepovažuje práci s Gitem za zbytečnou; patří podle něj k tomu, co se mají naučit.
- **Čas na dokončení**: Učitel studentům poskytl čas do příštího týdne. Práci nebude známkovat hned zítra ani přes víkend a připustil, že ji při technických potížích mohou dodělat doma.
- **Rozpracovaná práce**: Učitel doporučil studentům, zejména těm s N, aby commitnuli alespoň to, co už mají. Prázdný repozitář podle něj znamená pětku.
- **Kontrola**: Učitel uvedl, že využil ChatGPT nebo Claude k přípravě přehledu účtů a k usnadnění kontroly, ale práci požaduje od studentů samotných. Repozitáře nebude sám sestavovat a spouštět jeden po druhém.
- **Doklad instalace**: Student má doložit, že Zabbix nainstaloval. Může použít fotografii nebo jiný důkaz; konkrétní podobu učitel neurčil. Zvláštní doplněk může pomoci přesvědčit, že instalace skutečně proběhla.
- **Odevzdání v případě potíží**: Pokud nefunguje původní repozitář, student si může založit vlastní, případně poslat práci v ZIPu.
- **Čtyři soubory**: Jeden student řekl, že má připravené čtyři soubory a dodělá to doma. Učitel mu na práci poskytl čas do příštího týdne.

## Instalace Zabbixu — ověřit příkazy před spuštěním

Úloha navazuje na předchozí ruční instalaci Zabbixu. Učitel připomněl, že instalace zahrnuje několik komponent, včetně MySQL a importu schématu, a studentům doporučil vycházet z dokumentace Zabbixu pro zvolenou distribuci.

- **Instalační příkazy**: Dokumentace po výběru distribuce uvádí potřebné příkazy. Příkaz `apt install` bez parametru `-y` může čekat na interaktivní potvrzení, takže automatické spuštění se zastaví.
- **Ověření skriptu**: Před spuštěním celého postupu mají studenti příkazy nebo skript vyzkoušet po částech, případně příklad spustit jednorázově.
- **Náročnost úlohy**: Učitel považuje práci s agentem za zvládnutelnou; server bude podle něj o něco složitější, ale věří, že si s ním studenti poradí.
- **Dokumentace postupu**: Učitel studentům předal vzor a odkaz a ukázal postup na FreeBSD, aby předvedl požadovanou formu práce. Nevyžaduje obrázky; chce, aby studenti předali postup ve srovnatelné formě.
- **Rozsah skriptu**: Učitel nepožaduje složité, opakovaně spustitelné skripty ani miliony podmínek. Skript má při jednorázovém spuštění projít bez chyby. Použití skriptu vytvořeného pomocí AI připustil.
- **Důkaz funkčnosti**: Nestačí odevzdat samotný zdrojový kód; studenti mají ukázat, že jim instalace běžela. Učitel nemá čas stavět a spouštět všechny repozitáře sám.

## Zabbix a Vagrant — připravit konfigurační soubor

Při instalaci může být potřeba připravit `zabbix.conf.php` a umístit ho tam, kde ho Zabbix očekává. Učitel popsal několik možností a upozornil, že soubor musí být do virtuálního stroje skutečně přenesen.

- **Příprava souboru**: Lze ho vytvořit v shellu, použít provisioning nebo ho připravit předem v domovském adresáři Vagrantu a následně zkopírovat na cílové místo.
- **Přenos přes Vagrant**: Soubor lze přenést sdílenou složkou nebo přímým zkopírováním. Pokud příklad obsahuje příkaz `cp`, ale soubor se do stroje nedostane, musí se přenos doplnit do Vagrantfile.
- **Oprávnění Apache**: Učitel upozornil, že uživatel Apache se liší mezi Debianem a AlmaLinuxem či CentOSem; v Debianu uvedl `www-data`. U vlastního příkladu si nebyl jistý, zda má uživatele nastaveného správně, a řekl, že to při dalším spuštění opraví.
- **Dokončení nastavení**: Studenti mohou setup dokončit ručně, ale učitel by raději viděl funkční instalaci po spuštění postupu. Připustil, že je možné, že v zadání chybí část potřebná k přenosu souboru.

## Distribuce Linuxu — Debian doporučený, jiné systémy možné

Učitel popsal vlastní zkoušení postupu na různých distribucích. **Studentům jinou distribuci než Debian neukládá**; použití jiné distribuce může být podle něj výhodou, ale vyžaduje další dohledávání.

- **Postup učitele**: V čistém AlmaLinuxu ve VirtualBoxu nastavil přesměrování portu a jednotlivé příkazy testoval přímo v běžícím systému. Místo `apt` používal `dnf`.
- **AlmaLinux a Rocky Linux**: AlmaLinux 10.1 se mu nejprve spustil, později už ne; měl podezření, že je obraz poškozený. Plánoval zkusit Rocky Linux a změnit název obrazu, protože úpravy pro Red Hat by podle něj měly fungovat i na jiné příbuzné distribuci.
- **Debian a Ubuntu**: Debian podle učitele při předchozích pokusech fungoval spolehlivě. Přechod na Ubuntu označil za jednoduchý, protože názvy balíčků jsou stejné a rozdíly mezi těmito distribucemi malé.
- **Rozpracovaná instalace**: Studenti, kteří ještě nemají hotovo, mají do repozitáře uložit alespoň rozpracovanou práci. Učitel zopakoval, že prázdný repozitář znamená pětku.

## Repozitář s chybou 43 — učitel ho dohledá

Jeden student uvedl, že při minulé hodině narazil na chybu 43 a poslal učiteli odkaz na veřejný repozitář. Učitel se zeptal, kam odkaz poslal, a požádal ho, aby ho poslal také do chatu v Teams. Řekl, že repozitář později dohledá a práci zkontroluje. Když se student následně zeptal, zda má poslat i starý projekt jinam, učitel odpověděl, že si pod jeho účtem najde všechny repozitáře.

## Akční úkoly

**@studenti (studenti)**
- [ ] Odevzdat práci v repozitáři přes Git, připojit důkaz instalace a při potížích založit vlastní repozitář nebo použít ZIP, do příštího týdne
- [ ] Commitnout do repozitáře alespoň rozpracovanou práci

**@Speaker 2 (student)**
- [ ] Dodělat čtyři soubory doma, dnes
- [ ] Poslat učiteli do chatu v Teams odkaz na repozitář s prací k chybě 43

**@vyučující (učitel)**
- [ ] Dohledat a zkontrolovat repozitář studenta s chybou 43

---

Zdroj: Plaud, ID záznamu `f_01a21c3925fc7ccdada4259ce9d784b7`. Mimo Plaud byly odstraněny nefunkční interní odkazy na přepis.
