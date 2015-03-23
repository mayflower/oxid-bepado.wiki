#Installation

## Installation mit git

Um das Modul zu installieren, empfiehlt es sich, das Repository in den Ordner `/modules/bepado` zu klonen.
Dazu wechseln Sie einfach in der Konsole Ihrer Wahl in den Ordner `/modules` und führen folgenden Befehl aus:

``` 
$ git -b 1.0 clone https://github.com/Mayflower/oxid-bepado.git bepado
``` 

Dies legt den Ordner `/bepado` an und kopiert das komplette Repository (in der aktuell stabilen Version) hinein. Der Source-Code steht somit zur Verfügung.

## Installation per Download

Unter den [Releases](https://github.com/Mayflower/oxid-bepado/releases) findet man sämtliche Versionen des Repositories zum download. Entpacken Sie dann einfach die Dateien in den folgenden Ordner:

```
/modules/bepado
```

Hierbei ist zu beachten, dass der Ordner `/bepado` zuvor angelegt werden muss und auch so heißen sollte.

# Externe Libraries einbinden

Da das Modul das [Bepado-SDK](https://github.com/shopware/bepado-sdk) für die Anbindung an das Bepado Netzwerk verwendet, muss diese Library zusätzlich eingebunden werden. Dazu haben wir die Abhängigkeit in einer `composer.json` hinterlegt, d.h. diese kann kann über ein einfaches `composer install` eingebunden werden. Wem das Dependency-Management mit composer noch fremd ist, sei die [offizielle Dokumentation](https://getcomposer.org/doc/) empfohlen. Im Grunde wird im Modul-Ordner ein neuer Ordner `/vendor` generiert, der sowohl den Source-Code der Library beinhaltet, als auch eine sehr nützliche Datei fürs Autoloading. Dazu aber mehr im folgenden Absatz.

# Autoloading

Um die Klassen aus der externen Library (Bepado-SDK) in den Modul-Code einzubinden, haben wir uns entschieden den Autoloader von composer zu verwenden. Dieser ist in der Lage, Dateien automatisch einzubinden, wenn die benötigten Klassen instanziert werden. Zum Einbinden des Autoloaders kopieren Sie einfach folgende Zeile in die `/modules/functions.php`

``` php
require_once __DIR__."/bepado/vendor/autoload.php";
```

# Aktivierung des Moduls im Backend des Oxid eShops

Nachdem die vorherigen Schritte durchgeführt wurden, steht Ihnen das Modul unter `Erweiterungen -> Module` zur Verfügung. Sie müssen es nur noch aktivieren. Mit der Aktivierung werden alle Änderungen an der Datenbank vorgenommen, die zum einem für das Bepado-SDK, aber auch für die Integration des Moduls benötigt werden. Das heisst wenn Sie ihr Modul erfolgreich aktiviert haben, sollten Sie Ihre Views anpassen. Dazu klicken Sie einfach unter `Service -> Tools` auf den Button `VIEWS jetzt updaten`. Damit ist das Modul einsatzbereit. 

