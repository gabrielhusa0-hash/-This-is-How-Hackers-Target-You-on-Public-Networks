# How Hackers Target You on Public Networks

> **Inspirace:** YouTuber **whoamitang**

**Studijní materiál / osobní zápisky a poznámky z etického hackingu**

Tento zápis slouží jako studijní materiál k pochopení toho, jak funguje vyhledávání zařízení ve veřejné síti, identifikace otevřených portů a vzdálený přístup přes RDP.

Cílem je pochopit jednotlivé kroky, co znamenají použité příkazy a proč se vlastně používají. Praktické testování je určené pro vlastní zařízení nebo izolovanou laboratorní síť, kde máme výslovné povolení.

---

## O co jde?

Představme si, že jsme v kavárně a připojíme se k veřejné Wi-Fi.

V síti může být připojeno několik zařízení – notebooky, telefony, tiskárny nebo počítače. Každé zařízení může mít vlastní IP adresu.

Ukážeme si, jak zjistit vlastní síťové rozhraní, zjistit rozsah podsítě, vyhledat aktivní zařízení a zjistit, jaké porty jsou na našem laboratorním cíli otevřené.

Později se zaměříme na RDP, což je protokol umožňující vzdálené ovládání počítače s Windows.

## 1. Zjištění vlastní IP adresy a síťových rozhraní

Nejdříve potřebujeme zjistit, jakou IP adresu máme přidělenou a přes jaké síťové rozhraní jsme připojeni.

V Kali Linuxu zadáme:

```bash
ip a
```

Příkaz `ip a` zobrazí síťová rozhraní a jejich IP adresy.

Můžeme se setkat například s těmito názvy:

- **lo** – loopback. Virtuální rozhraní, které počítač používá ke komunikaci sám se sebou.
- **eth0 / enp0s3** – síťové rozhraní, přes které může být počítač připojený k síti.
- **docker0** – virtuální síťové rozhraní vytvořené Dockerem.

Zajímá nás hlavně řádek začínající `inet`.

Například:

```text
inet 192.0.2.25/24
```

Co to znamená?

- `192.0.2.25` – IP adresa našeho zařízení.
- `/24` – prefix podsítě, který určuje, kolik bitů patří síťové části adresy.

Právě tuto informaci potřebujeme pro další krok, protože podle ní dokážeme určit rozsah adres, který budeme prohledávat.

## 2. Pochopení IP adresy a masky podsítě

Než začneme vyhledávat zařízení, musíme pochopit, co znamená například `/24`.

IPv4 adresa má dohromady 32 bitů.

Pokud máme:

```text
192.0.2.25/24
```

Provedeme jednoduchý výpočet:

```text
32 - 24 = 8
```

Znamená to, že pro část adresy určující zařízení zbývá 8 bitů.

Prefix `/24` odpovídá masce:

```text
255.255.255.0
```

Rozsah této ukázkové podsítě je:

```text
192.0.2.0/24
```

Síťová adresa je `192.0.2.0` a běžný rozsah adres zařízení je `192.0.2.1–192.0.2.254`.

### Jak získáme ID sítě?

Používá se takzvaná bitová operace AND.

Jednoduše řečeno, porovnáme IP adresu s maskou podsítě.

Příklad:

```text
IP adresa:       192.0.2.25
Maska podsítě:   255.255.255.0
Výsledek:        192.0.2.0
```

Výsledkem je síťová adresa, podle které poznáme rozsah naší podsítě.

Nemusíme to ale počítat ručně. Z IP adresy a prefixu, které jsme zjistili pomocí `ip a`, dokážeme rozsah odvodit.

## 3. Vyhledávání aktivních zařízení pomocí Nmap

Teď přichází na řadu Nmap.

Nmap je nástroj používaný při síťovém průzkumu. Dokáže zjistit, která zařízení odpovídají, jaké porty mají otevřené a případně jaké služby na nich běží.

Nejdříve chceme zjistit, jaká zařízení jsou v naší laboratorní síti aktivní.

### První příkaz – vyhledání aktivních zařízení

```bash
nmap -sn 192.0.2.0/24
```

Ukázkovou adresu nahradíme rozsahem vlastní laboratorní sítě.

Co znamenají jednotlivé části?

- `nmap` – spustí nástroj Nmap.
- `-sn` – provede vyhledávání aktivních zařízení bez klasického skenování portů.
- `192.0.2.0/24` – rozsah sítě, který chceme prozkoumat.

Po dokončení můžeme vidět například:

```text
Nmap scan report for 192.0.2.10
Host is up

Nmap scan report for 192.0.2.25
Host is up

Nmap done: 256 IP addresses scanned, 2 hosts up
```

Co jsme zjistili?

Nmap prozkoumal 256 adres a dvě zařízení označil jako aktivní.

To ještě neznamená, že jsou zranitelná. Pouze víme, že na síťové průzkumné požadavky odpovídají.

## 4. Kontrola otevřených portů

Pokud máme vlastní laboratorní zařízení, můžeme se podívat, jaké porty nabízí.

V předchozím kroku jsme zjistili, která zařízení jsou aktivní. Nyní můžeme vybrat konkrétní laboratorní zařízení a zkontrolovat jeho porty.

Použijeme:

```bash
nmap 192.0.2.10
```

Tento příkaz provede výchozí TCP sken nejčastěji používaných portů.

Ve výsledku můžeme narazit například na:

```text
PORT     STATE SERVICE
3389/tcp open  ms-wbt-server
```

Co jednotlivé údaje znamenají?

- `3389` – číslo portu.
- `tcp` – použitý komunikační protokol.
- `open` – port je otevřený a přijímá spojení.
- `ms-wbt-server` – označení služby, kterou Nmap spojuje s Microsoft Remote Desktop.

### Co je port 3389?

Port 3389 se standardně používá pro RDP (Remote Desktop Protocol).

RDP je technologie společnosti Microsoft, která umožňuje vzdáleně ovládat počítač s Windows.

Představme si, že máme počítač v jiné místnosti. Pomocí RDP se k němu můžeme připojit a pracovat s jeho plochou, jako kdybychom seděli přímo před ním.

Pokud je RDP dostupné v síti, představuje to potenciální bezpečnostní riziko.

Samotný otevřený port ale ještě neznamená, že se někdo může přihlásit. K tomu potřebuje platné přihlašovací údaje a odpovídající oprávnění.

## 5. Příprava vlastního testovacího uživatele ve Windows

Než začneme zkoušet vzdálené připojení, potřebujeme si připravit vlastní testovací účet.

Tento krok provedeme přímo na našem laboratorním počítači s Windows.

Otevřeme CMD jako správce.

Nejdříve vytvoříme nového uživatele:

```cmd
net user labuser "SilneTestovaciHeslo123!" /add
```

Co znamenají jednotlivé části?

- `net user` – příkaz pro správu uživatelských účtů ve Windows.
- `labuser` – jméno nového uživatele.
- `"SilneTestovaciHeslo123!"` – heslo, které účtu nastavujeme.
- `/add` – vytvoří nový uživatelský účet.

Pokud příkaz proběhne správně, Windows oznámí:

```text
The command completed successfully.
```

Nyní musíme uživatele přidat do skupiny, která mu umožní používat vzdálenou plochu.

Zadáme:

```cmd
net localgroup "Remote Desktop Users" labuser /add
```

Vysvětlení:

- `net localgroup` – správa místních skupin ve Windows.
- `"Remote Desktop Users"` – skupina uživatelů oprávněných připojovat se přes vzdálenou plochu.
- `labuser` – účet, který do skupiny přidáváme.
- `/add` – přidá uživatele do skupiny.

Poznámka: Název skupiny se může lišit podle jazykové verze Windows. Aktuální názvy zjistíme příkazem:

```cmd
net localgroup
```

Nakonec ověříme, že účet skutečně existuje:

```cmd
net user labuser
```

Tím se zobrazí informace o vytvořeném účtu.

**Důležité:** Samotné přidání do skupiny nestačí. Na Windows musí být také povolená Vzdálená plocha a musí ji umožňovat firewall.

## 6. Co je Hydra a jak funguje slovníkový útok?

V původním videu se dále pracuje s nástrojem Hydra.

Hydra je nástroj používaný při testování zabezpečení přihlašovacích služeb.

Její princip je poměrně jednoduchý.

Představme si, že máme seznam uživatelských jmen a seznam hesel. Nástroj může automaticky zkoušet různé kombinace přihlašovacích údajů.

Tomuto principu se říká:

**Brute force / slovníkový útok.**

Je důležité rozlišovat dva pojmy:

- **Brute force** – zkoušení velkého množství možných kombinací.
- **Dictionary attack** – zkoušení hesel z připraveného seznamu.

### Příprava seznamů

V Linuxu můžeme pracovat s textovými soubory obsahujícími testovací uživatelská jména a hesla.

Například:

```text
usernamelist.txt
passwordlist.txt
```

Každý řádek představuje jednu položku seznamu.

Pro zobrazení souborů použijeme:

```bash
ls
```

Pro zobrazení prvních pěti řádků:

```bash
head -5 usernamelist.txt
```

A pro druhý soubor:

```bash
head -5 passwordlist.txt
```

Příkaz `head` zobrazí začátek souboru.

Parametr `-5` znamená, že chceme zobrazit prvních pět řádků.

### RockYou

Kali Linux obsahuje známý seznam hesel RockYou.

Obvykle se nachází zde:

```text
/usr/share/wordlists/rockyou.txt
```

V některých instalacích je archivovaný jako `rockyou.txt.gz`.

Jeho obsah je možné studovat v laboratorním prostředí. Obsahuje velké množství hesel, která byla získána z dřívějších úniků dat.

Právě proto je zajímavý z pohledu bezpečnosti: ukazuje, jaká hesla lidé často používají a proč je důležité nepoužívat jednoduchá nebo opakovaná hesla.

### Co je důležité pochopit?

Hydra sama o sobě nezná správné heslo.

Pouze zkouší kombinace a podle odpovědí služby vyhodnocuje, jestli přihlášení uspělo.

Výsledek závisí například na:

- kvalitě seznamu hesel,
- existenci testovaného uživatelského účtu,
- pravidlech přihlašování,
- blokování opakovaných pokusů,
- síťové dostupnosti služby.

Testování přihlašovacích údajů patří pouze do vlastní izolované laboratoře nebo do výslovně povoleného testu.

## 7. Připojení k Windows přes RDP pomocí FreeRDP

Po přípravě Windows účtu a povolení vzdálené plochy můžeme vyzkoušet připojení z Kali Linuxu.

K tomu použijeme FreeRDP.

FreeRDP je klient, který umožňuje připojit se k počítači s Windows přes protokol RDP.

Příklad příkazu:

```bash
xfreerdp /v:XXX.XXX.XXX.XXX /u:NAME
```

Vysvětlení:

- `xfreerdp` – spustí klienta vzdálené plochy.
- `/v:` – určuje adresu počítače, ke kterému se chceme připojit.
- `/u:` – určuje uživatelské jméno.

Po spuštění můžeme zadat heslo.

Tímto způsobem ověříme, jestli se dokážeme připojit k vlastnímu Windows počítači.

Není vhodné zapisovat hesla přímo do příkazového řádku, protože se mohou ukládat v historii příkazů nebo být viditelná v seznamu procesů.

## 8. Úspěšné připojení přes RDP

Na konci se mi podařilo úspěšně připojit k testovacímu počítači s Windows pomocí FreeRDP.

Použil jsem příkaz:

```bash
xfreerdp /u:NAME /p:xxxxxxxx /v:XXX.XXX.XXX.XXX
```

Vysvětlení:

- `xfreerdp` – spustí klienta pro vzdálenou plochu.
- `/u:NAME` – uživatelské jméno vytvořeného účtu.
- `/p:` – heslo k účtu.
- `/v:` – IP adresa cílového počítače.

Po zadání příkazu se otevřelo okno vzdálené plochy Windows.

Windows následně zobrazil upozornění, že je přihlášený jiný uživatel a že pokračováním může být jeho relace odpojena.

Po potvrzení se mi podařilo pokračovat a vzdáleně se dostat do systému Windows.

**Výsledek:** Úspěšně jsem si vyzkoušel vzdálené připojení z Kali Linuxu do Windows přes RDP.

## 9. Co se mi podařilo?

Tentokrát jsem si nevyzkoušel pouze jednotlivé příkazy, ale celý postup od síťového průzkumu až po vzdálené připojení.

- Zjistil jsem IP adresu a rozsah sítě pomocí `ip a`.
- Vyhledal jsem aktivní zařízení pomocí Nmapu.
- Identifikoval jsem otevřený port 3389.
- Připravil jsem testovací účet ve Windows.
- Vyzkoušel jsem vzdálené připojení přes FreeRDP.
- Úspěšně jsem se dostal na vzdálenou plochu Windows.

## Závěr

Na tomto projektu mě nejvíce zajímalo pochopit, jak spolu jednotlivé nástroje souvisí.

Nejde jen o to spustit Nmap nebo Hydra a čekat na výsledek. Důležité je vědět, co vlastně hledáme, proč daný port kontrolujeme a co nám získané informace říkají.

Začínáme u vlastní IP adresy, pokračujeme přes průzkum sítě, identifikaci služeb a končíme u vzdáleného přístupu přes RDP.

Právě takové postupy mi pomáhají lépe pochopit, jak fungují počítačové sítě a kde mohou vznikat bezpečnostní problémy.
