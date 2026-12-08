# 27. 11. 2026 – Git a instalace Zabbixu

![Git, repozitář a instalace Zabbixu](images/2026-11-27-git-zabbix.svg)

**Předmět:** Operační systémy (SPOŠ DK) · **Zdroj:** souhrn nahrávky Plaud `f_01a21c3925fc7ccdada4259ce9d784b7`

## Souhrn

Hodina se věnovala odevzdávání práce přes Git a instalaci Zabbixu. Vyučující vysvětlil, co má být v repozitáři, jak doložit funkční instalaci a jak řešit potíže s oprávněními. Ve druhé části rozebral instalační postup, práci s dokumentací a nastavení Zabbixu ve virtuálním stroji.

## Odevzdání a hodnocení

- Práce má být v repozitáři. Procvičují se příkazy `git add`, `git commit` a `git push`; prázdný repozitář neprokazuje splnění zadání.
- K práci přiložte důkaz, že instalace skutečně proběhla a Zabbix běží. Samotný skript nebo konfigurační soubor nestačí.
- Pokud školní repozitář nefunguje kvůli oprávněním, založte vlastní a pošlete vyučujícímu odkaz přes Teams. ZIP byl zmíněn jako krajní možnost.
- Rozpracovanou práci uložte do repozitáře také. Vyučující dal na dokončení čas do dalšího týdne a slíbil znovu projít práce označené `N`, u kterých byly technické potíže.
- Případné problémy s předmětem nebo hodnocením řešte přímo s vyučujícím.

## Instalace Zabbixu

- Postup vycházejte z [oficiální dokumentace Zabbixu](https://www.zabbix.com/download) pro zvolenou distribuci. Instalační příkazy nejdřív vyzkoušejte po částech; v automatizovaném postupu si dejte pozor na příkazy čekající na potvrzení.
- Instalace serveru zahrnuje databázi, import schématu a webové rozhraní. Nestačí zkopírovat příkazy bez ověření výsledku.
- Při práci s Vagrantem musí být `zabbix.conf.php` skutečně dostupný uvnitř virtuálního stroje. Lze ho vytvořit v systému, předat sdílenou složkou nebo zkopírovat při provisioningu.
- Doporučený systém byl Debian. Vyučující ukázal i pokusy s AlmaLinuxem; jiná distribuce je možná, ale vyžaduje upravit balíčky a některé systémové cesty či účty.
- Skript nemusí být složitý ani opakovaně spustitelný. Při běžném jednorázovém spuštění má projít bez chyby a jeho výsledek má být ověřitelný.

## Co udělat po hodině

1. Uložte vlastní změny do repozitáře a pošlete odkaz na práci.
2. Přidejte popis postupu a důkaz, že Zabbix opravdu běží.
3. Pokud repozitář nebo odevzdání nefunguje, napište vyučujícímu přes Teams a pošlete odkaz na náhradní repozitář.

> Tento přehled vychází z automaticky vytvořených poznámek Plaudu. Technické detaily a termíny si při práci ověřte v aktuálním zadání předmětu.
