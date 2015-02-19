#Installation

## Installation mit git

Um das Modul zu installieren empfiehlt es sich das Repository in den Ordner `/modules/bepado` zu klonen.
Dazu wechseln Sie einfach in der Konsole Ihrer Wahl den den Ordner `/modules` und führen folgenden Befehl aus:

``` 
$ git clone https://github.com/Mayflower/oxid-bepado.git bepado
``` 

Dies legt zum einem den Ordner `/bepado` an und cloned das komplette Repository hinein. Der Source-Code steht somit zur Verfügung.

## Installation per Download

Unter den [Releases](https://github.com/Mayflower/oxid-bepado/releases) findet man sämtliche Versionen des Repositories zum download. Entpacken Sie dann einfach die Dateien in den folgenden Ordner:

```
/modules/bepado
```

Hierbei ist zu beachten, dass der Ordner `/bepado` zuvor angelegt werden muss und auch so heißen sollte.

# Externe Libraries einbinden

Da das Modul das [Bepado-SDK](https://github.com/shopware/bepado-sdk) für die Anbindung an das Bepado Netzwerk verwendet, muss diese Library zusätzlich eingebunden werden. Dazu haben wir die Abhängigkeit in einer `composer.json` hinterlegt, d.h. diese kann kann über ein einfaches `composer update` eingebunden werden. Wem die das Dependency-Management mit composer noch fremd ist sei die [offizielle Dokumentation](https://getcomposer.org/doc/) empfohlen. Im Grunde wird im Modul-Ordner ein neuer Ordner `/vendor` generiert, der sowohl den Source-Code der Library beinhaltet als auch eine sehr nützliche Datei fürs Autoloading. Dazu aber mehr im folgenden Absatz.

# Autoloading

Um die Klassen aus der externen Library (Bepado-SDK) in den Modul-Code einzubinden haben wir uns entschieden den Autoloader von composer zu verwenden. Dieser ist in der Lage Dateien automatisch einzubinden, wenn die benötigten Klassen instanziert werden. Zum einbinden des Autoloaders sei einfach folgende Zeile in die `/modules/functions.php`

``` php
require_once __DIR__."/bepado/vendor/autoload.php";
```

# Aktivierung des Moduls im Backend des Oxid eShops

Nachdem vorherigen Schritte durch geführt wurden steht ihnen das Modul unter `Erweiterungen -> Module` zur Verfügung. Sie müssen es nur noch aktivieren. Mit der Aktivierung werden alle Änderungen an der Datenbank, die zum einem für das Bepado-SDK aber auch für die Integration des Moduls benötigt werden, vorgenommen. D.h. wenn Sie ihr Modul erfolgreich aktiviert haben sollten Sie Ihre Views anpassen. Dazu klicken Sie einfach unter `Service -> Tools` auf den Button `VIEWS jetzt updaten`. Damit ist das Modul einsatzbereit. 

# Konfiguration 

## Daten zum Bepado Netzwerk

tba.

## Kategorien zuweisen

tba.

## Bezahlmethoden zuweisen

tba.