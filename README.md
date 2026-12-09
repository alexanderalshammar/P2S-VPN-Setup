# Säker Point-to-Site (P2S) VPN till Hemmalabbet med MikroTik & WireGuard

Denna guide beskriver hur man sätter upp en privat **Point-to-Site (P2S) VPN-tunnel** direkt i en **MikroTik-router (RouterOS v7)** för att säkert administrera en **Proxmox VE-server** på distans via SSH. 

Till skillnad från traditionella lösningar där en separat server (t.ex. en Raspberry Pi) agerar VPN-server bakom en port-forwarding-regel, termineras tunneln här direkt i nätverkets edge-router. Det minskar antalet felkällor, eliminerar onödig port-forwarding och möjliggör granulär brandväggskontroll (Zero Trust) mellan VPN-subnätet och det lokala nätverket.

---

## Arkitektur & Enterprise-motsvarighet

    [Bärbar Dator (WireGuard-klient)] 
           │  Krypterad UDP/51820-tunnel (10.200.200.2/32)
           ▼
    [MikroTik Router (VPN Gateway)] ──► Brandväggsfilter (Tillåt endast SSH TCP/22)
           │  Routad intern trafik (VLAN 10)
           ▼
    [Proxmox Server (Hemmanätverk)] (192.168.10.50)

| Komponent i Hemmalabbet | Motsvarighet i Enterprise / Molnet (t.ex. Azure) |
| :--- | :--- |
| **MikroTik RouterOS (WireGuard)** | Azure VPN Gateway / Edge Firewall |
| **WireGuard-subnät (`10.200.200.0/24`)** | P2S VPN Address Pool |
| **MikroTik Firewall Filter Rules** | Network Security Groups (NSG) / ACL:er |
| **Proxmox VE (`192.168.10.50`)** | On-prem / IaaS-resurs i privat VNet/VLAN |

---

## Projektets Mål: Säker och Isolerad Fjärradministration

Målet med projektet är att kunna arbeta var som helst ifrån med en bärbar dator och nå Proxmox-miljön hemma utan att exponera SSH (port 22) eller Proxmox webbgränssnitt (port 8006) mot det publika internet.

### Varför WireGuard direkt i MikroTik?
* **Inbyggt i kärnan:** Sedan RouterOS v7 finns WireGuard inbyggt direkt i Linux-kärnan, vilket ger minimal overhead och hög genomströmning.
* **Kryptografisk identitet:** Varje klient får ett eget nyckelpar. Om den bärbara datorn tappas bort räcker det att ta bort dess publika nyckel i routern för att återkalla åtkomsten – utan att påverka andra enheter.
* **Tyst kryptografi (Stealth):** WireGuard svarar aldrig på paket som saknar en giltig kryptografisk nyckel. För en extern portskanner ser porten helt stängd ut.

---

## Steg 1: Förberedelse av MikroTik & DDNS

Innan konfigurationen påbörjas bör systemet vara uppdaterat och ha en stabil adress utåt.

### Uppdatering och Backup
1. Anslut till routern via **WinBox**
2. Skapa en säkerhetskopia under **Files → Backup** innan ändringar görs.
3. Uppdatera både **RouterOS** (**System → Packages → Check For Updates**) och routerns **Firmware** (**System → RouterBOARD → Upgrade**) till version 7 eller senare.

### Hantering av Dynamisk Publik IP (DDNS)
Hemmaabonnemang tilldelas oftast en dynamisk publik IP-adress via DHCP (vilket syns genom flaggan `D` under **IP → Addresses**). Om internetleverantören byter IP-adress slutar VPN-klienten att hitta hem.
1. Gå till **IP → Cloud** i WinBox.
2. Kryssa i **DDNS Enabled** och klicka på **Apply**.
3. Kopiera det genererade DNS-namnet (`<serienummer>.sn.mynetname.net`). Routern uppdaterar nu automatiskt detta namn mot MikroTiks molnservrar så fort WAN-adressen ändras.

---

## Steg 2: Skapa WireGuard-gränssnittet i MikroTik

Här skapas ett virtuellt Layer-3-gränssnitt på routern. Även om det inte är ett fysiskt VLAN fungerar det logiskt på samma sätt vid routning och brandväggskonfiguration.

1. Öppna **WireGuard** i vänstermenyn i WinBox och klicka på **+** under fliken **WireGuard**.
2. Konfigurera gränssnittet:
   * **Name:** `wg-p2s`
   * **Listen Port:** `51820` *(Ligger i det dynamiska/privata portintervallet 49152–65535 för att undvika krockar med systemtjänster. Om fler tunnlar skapas senare måste varje gränssnitt ha en unik port, t.ex. `51821`).*
   * **MTU:** `1420`
3. Klicka på **Apply**. RouterOS genererar nu ett **Private Key** och ett **Public Key**.
4. **Kopiera routerns Public Key** (den privata nyckeln lämnar aldrig routern).

### Tilldela VPN-subnät (Layer 3-routning)
1. Gå till **IP → Addresses** och klicka på **+**.
2. Ange:
   * **Address:** `10.200.200.1/24`
   * **Interface:** `wg-p2s`
3. Klicka på **OK**.

> **Nätverksnotering:** När en IP-adress läggs på `wg-p2s` skapar RouterOS automatiskt en dynamisk route (`DC`) i routingtabellen. Det gör att routern vet att svarstrafik från Proxmox som ska tillbaka till `10.200.200.0/24` ska skickas in i WireGuard-tunneln. *(Om du vill lägga till en kommentar på en dynamisk route i WinBox måste den först göras statisk).*

---

## Steg 3: Konfigurera Klienten och Split Tunneling

1. Installera den officiella **WireGuard-klienten** på den bärbara datorn.
2. Klicka på pilen bredvid **Add Tunnel → Add empty tunnel...**. Klienten genererar automatiskt ett unikt nyckelpar.
3. **Kopiera klientens Public Key** från fönstrets överkant.
4. Klistra in följande konfiguration:

    [Interface]
    PrivateKey = <KLIENTENS_PRIVATE_KEY>
    Address = 10.200.200.2/32
    DNS = 1.1.1.1

    [Peer]
    PublicKey = <MIKROTIK_PUBLIC_KEY>
    Endpoint = <DITT_DDNS_NAMN>.sn.mynetname.net:51820
    AllowedIPs = 192.168.10.0/24, 10.200.200.0/24
    PersistentKeepalive = 25

### Viktiga säkerhets- och routningsval i klienten:
* **Split Tunneling (`AllowedIPs`):** Genom att ange `192.168.10.0/24` (där Proxmox finns) och `10.200.200.0/24` (själva tunneln) istället för `0.0.0.0/0` aktiveras **Split Tunneling**. Endast trafik till hemmalabbet går via VPN-tunneln, medan vanlig internettrafik går direkt via datorns lokala uppkoppling. *(Körs en annan VPN-klient samtidigt, t.ex. Proton VPN, måste Split Tunneling även konfigureras där så att trafik till dessa subnät släpps förbi).*
* **Lokal namnuppslagning:** Om lokala värdnamn läggs i Windows `hosts`-fil kommer verktyg som `ssh` och `ping` att använda dem direkt, medan diagnostikverktyget `nslookup` kringgår `hosts`-filen och frågar den aktiva DNS-servern direkt.

---

## Steg 4: Registrera Klienten som Peer i MikroTik

WireGuard använder **Cryptokey Routing** – routern knyter en specifik IP-adress (`10.200.200.2/32`) till en specifik publik nyckel och droppar alla paket där avsändar-IP och kryptografisk signatur inte matchar.

1. Gå tillbaka till **WireGuard → Peers** i WinBox och klicka på **+**.
2. Fyll i följande:
   * **Interface:** `wg-p2s` *(Viktigt att rätt gränssnitt väljs).*
   * **Public Key:** `<KLIENTENS_PUBLIC_KEY>`
   * **Allowed Address:** `10.200.200.2/32`
   * **Comment:** `Laptop-Admin`
3. Klicka på **OK**.

---

## Steg 5: Brandväggshärdning (Zero Trust & Least Privilege)

Som standard blockerar MikroTiks brandvägg inkommande trafik från internet (`WAN`), men tillåter ofta trafik mellan interna nätverk. För att följa principen om **minsta möjliga privilegium (Least Privilege)** begränsas VPN-klienten så att den *endast* kan ansluta via SSH (port 22) till Proxmox och blockeras från resten av hemmanätverket.

Gå till **IP → Firewall → Filter Rules**:

### 1. Tillåt WireGuard-handskakning utifrån (`input`-kedjan)
* **Chain:** `input` *(Trafik adresserad till själva routern)*
* **Protocol:** `17 (udp)`
* **Dst. Port:** `51820`
* **In. Interface List:** `WAN`
* **Action:** `accept` | **Comment:** `Allow WireGuard Handshake`
* *Placering:* Dra regeln **ovanför** standardregeln som droppar all övrig trafik från WAN.

### 2. Tillåt endast SSH till Proxmox och blockera resten (`forward`-kedjan)
* **Regel A (Tillåt SSH):**
  * **Chain:** `forward` *(Trafik som passerar genom routern mellan två nätverk)*
  * **Src. Address:** `10.200.200.2`
  * **Dst. Address:** `192.168.10.50` *(Proxmox IP)*
  * **Protocol:** `6 (tcp)`
  * **Dst. Port:** `22`
  * **Action:** `accept` | **Comment:** `Allow VPN Laptop SSH to Proxmox`
* **Regel B (Blockera övrig LAN-åtkomst):**
  * **Chain:** `forward`
  * **In. Interface:** `wg-p2s`
  * **Action:** `drop` | **Comment:** `Drop all other VPN traffic`
* *Placering:* Se till att **Regel A ligger direkt ovanför Regel B**, och att båda ligger ovanför routerns default-drop-regler i `forward`-kedjan.

---

## Steg 6: Skalbarhet – Lägga till Fler Enheter

Om fler enheter (t.ex. mobiltelefon eller en reservdator) ska läggas till i framtiden behöver grundkonfigurationen inte röras. Endast tre steg upprepas:

1. **Skapa nytt nyckelpar** i den nya enhetens WireGuard-app och ge den nästa lediga IP-adress (`10.200.200.3/32`). *(Återanvänd aldrig nycklar mellan enheter).*
2. **Lägg till ny Peer** under **WireGuard → Peers** på MikroTik med enhetens publika nyckel och `Allowed Address: 10.200.200.3/32`.
3. **Uppdatera brandväggen (`forward`-kedjan):**
   * *Alternativ A (Granulär kontroll – rekommenderas):* Kopiera SSH-regeln för laptopen, ändra `Src. Address` till `10.200.200.3` och placera den ovanför drop-regeln. Gör det enkelt att stänga av en enskild enhet senare.
   * *Alternativ B (Gruppåtkomst):* Ändra `Src. Address` i den befintliga regeln till hela subnätet `10.200.200.0/24` så att alla registrerade VPN-klienter automatiskt får SSH-åtkomst.

---

## Steg 7: Verifiering och Test

För att säkerställa att tunneln och brandväggsreglerna fungerar som avsett:

1. **Koppla bort från lokalt Wi-Fi** och dela internet via mobiltelefonens hotspot (test från insidan av det egna nätverket kan ge asymmetrisk routning).
2. **Aktivera tunneln** i WireGuard-klienten på datorn.
3. **Kontrollera handskakningen:**
   * I klienten ska `Latest handshake` visas tillsammans med skickad/mottagen data.
   * I WinBox under **WireGuard → Peers** ska räknarna för `Rx / Tx` räkna upp.
4. **Testa SSH-anslutningen:**

       ssh root@192.168.10.50

5. **Verifiera brandväggsisoleringen:** Försök nå Proxmox webbgränssnitt (`[https://192.168.10.50:8006](https://192.168.10.50:8006)`) eller pinga en annan enhet på hemmanätverket. Anslutningen ska nekas och droppas av brandväggsregeln `Drop all other VPN traffic`.

---

## Resultat

Genom att terminera WireGuard direkt i MikroTik-routern har en säker, krypterad och resurssnål P2S-lösning etablerats. Lösningen ger omedelbar SSH-åtkomst till Proxmox-miljön från valfri plats utan att exponera interna tjänster mot internet eller ge VPN-klienten okontrollerad åtkomst till resten av hemmanätverket.