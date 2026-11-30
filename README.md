# Custom Proxmox LXC Module for WHMCS

Ein robustes und leichtgewichtiges WHMCS Server-Modul zur automatisierten Bereitstellung, Verwaltung und Überwachung von Proxmox VE LXC-Containern über die Proxmox REST-API (kompatibel mit Proxmox v8/v9 und WHMCS v9.0+). 

Das Modul integriert sich nahtlos in das WHMCS-Kundencenter, synchronisiert Live-Status sowie IP-Adressen (IPv4 & IPv6-Addon-Erkennung) und bietet über einen token-gesicherten Python-WebSocket-Proxy (`conproxy.py`) einen direkten Zugriff auf die native Proxmox xterm.js-Konsole ohne Authentifizierungsfehler ("401 No Ticket").

---

## Features

- **Automated Provisioning:** Erstellt unprivilegierte LXC-Container auf dem angegebenen Proxmox-Node mit individuell konfigurierbaren CPU-, RAM-, Festplatten- und Netzwerkparametern.

- **Dynamic IP Management:** 
  - **IPv4:** Automatisches Auslesen der primären IP direkt aus der Proxmox-Container-Konfiguration (`net0`).
  - **IPv6:** Automatisches Erkennen und Auslesen von IPv6-Adressen aus gebuchten WHMCS-Produkt-Addons (`tblhostingaddons`).

- **Token-Authenticated WebSocket Console Proxy:** Nutzt einen leichten Python-Proxy (`conproxy.py`) mit HMAC-SHA256-Signierung, um kurzlebige Konsolen-Tickets sicher und fehlerfrei zwischen WHMCS und Proxmox zu vermitteln.

- **Full Lifecycle Management:** Unterstützt automatisiertes Starten, Stoppen, Neustarten, Suspendieren, Unsuspendieren und das vollständige Löschen (Termination) der Container.

- **Database Synchronization:** Synchronisiert VMIDs und IP-Adressen automatisch mit der WHMCS-Datenbank (`tblhosting`).

---

## Voraussetzungen

- **WHMCS:** v9.0 oder neuer
- **PHP & ionCube Loader:** **PHP 8.3** (z. B. über das Sury-Repository unter Debian 13 `trixie`) mit installiertem und aktiviertem `ioncube_loader_lin_8.3.so` für CLI und Apache. Offizielle ionCube Loaders unterstützen aktuell maximal PHP 8.3 (nicht PHP 8.4).
- **Proxmox VE:** v8.x / v9.x mit aktiviertem API-Zugriff
- **Webserver / Proxy-Host:** Python 3 mit `aiohttp` (`sudo apt install python3-aiohttp`)

---

## Modul-Struktur in WHMCS

WHMCS trennt Server- und Addon-Module strikt nach Verzeichnisname, Dateiname und Funktionspräfix:

- **Server-Modul (`modules/servers/customproxmox/`):**
  - Enthält u. a. `customproxmox.php`, `conproxy.py`, `dcupdater.py` und `proxmox_dynamic_ip.php`.
  - Definiert Funktionen wie `customproxmox_MetaData()`, `customproxmox_ConfigOptions()`, `customproxmox_CreateAccount()` und `customproxmox_TerminateAccount()`.
  - Wird in WHMCS unter **System Settings → Servers** sowie unter **Products/Services → Products/Services** (Reiter *Module Settings*) ausgewählt.

- **Addon-Modul (`modules/addons/customproxmox_manager/`):**
  - Enthält `customproxmox_manager.php`.
  - Definiert `customproxmox_manager_config()`, `customproxmox_manager_activate()` und `customproxmox_manager_output()`.
  - Erscheint in WHMCS unter **System Settings → Addon Modules** (`configaddonmods.php`). Ordnername (`customproxmox_manager`), Dateiname (`customproxmox_manager.php`) und Funktionspräfix müssen exakt übereinstimmen.

---

## Installation

1. Kopiere den Ordner `customproxmox` in das Server-Modul-Verzeichnis deiner WHMCS-Installation:
   ```text
   /var/www/html/modules/servers/customproxmox/
   ```

2. Falls du das Manager-Addon nutzen möchtest, lege den Ordner `customproxmox_manager` unter `modules/addons/` an und kopiere `customproxmox_manager.php` dorthin:
   ```text
   /var/www/html/modules/addons/customproxmox_manager/customproxmox_manager.php
   ```

3. Setze die erforderlichen Besitzer- und Zugriffsrechte für den Webserver-Benutzer (`www-data`):
   ```bash
   chown -R www-data:www-data /var/www/html/attachments /var/www/html/downloads /var/www/html/templates_c
   chmod -R 775 /var/www/html/attachments /var/www/html/downloads /var/www/html/templates_c

   chown -R www-data:www-data /var/www/html/modules/servers/customproxmox /var/www/html/modules/addons/customproxmox_manager
   chmod -R 755 /var/www/html/modules/servers/customproxmox /var/www/html/modules/addons/customproxmox_manager
   ```

4. Aktiviere das Manager-Addon bei Bedarf im WHMCS-Adminbereich unter **System Settings → Addon Modules** und konfiguriere Server sowie Produkte unter **System Settings → Servers** bzw. **Products/Services → Products/Services**.
