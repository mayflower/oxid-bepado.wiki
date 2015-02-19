## Daten zum Bepado Netzwerk

Die meisten Einstellungen zum Bepado-Plugin können Sie unter `Erweiterungen -> Module -> Modul wählen -> Einstellungen -> Bepado apiEndpointUrl` vornehmen. In dem Formular können Sie die URL für die API Ihres Shops konfigurieren, den API-KEY eintragen, das Modul aktivieren oder deaktivieren und eine Auswahl treffen welche Oxid-Preisgruppe Sie den Händler als Händlerpreis anbieten würden.

## Die URL für ihren Shop

Um den Oxid eShop mit dem Bepado Netzwerk verbinden zu können benötigen einen API-KEY vom Bepado Socialnetwork. Melden Sie sich dazu bei Bepado an. Das Formular dazu finden sie unter: [Registrierung](https://sn.bepado.de/register/). Hierfür benötigen Sie die eine URL Ihres Shop. Unter dieser wird die Anwendung von Bepado kontaktiert. D.h. der komplete Austausch von Daten findet über diese statt. Sie finden Diese URL in den Modul-Einstellungen unter `Erweiterungen -> Module -> Modul wählen -> Einstellungen -> Bepado apiEndpointUrl`. Passen Sie hier zuerst die Domains ihres Shops an und speichern es ab. Die URL sollte ungefähr so aussehen:

```
http://www.ihre-domain.dev/index.php?cl=mfbepado
```

Wichtig ist, dass sie den Teil `/index.php?cl=mfbepado` unangetastet lassen. Die gesamte URL können verwenden Sie auch zur Anmeldung bei Bepado. Sollten Sie diese ändern, können Sie das auch nachträglich in den Einstellungen des Bepado Socialnetwork anpassen.

### Der API-KEY

Mit der Anmeldung beim Bepado Socialnetwork erhalten Sie einen API-KEY den sie wiederum unter den Einstellungen des Bepado-Plugins unter `Bepado apiKey` eintragen und speichern können. Diesen Key sollten Sie nicht weiter geben. Er sichert die komplette Kommunikation zwischen Bepado und Ihrem Shop ab.

### Sandbox-Modus

Unter den Einstellungen ihres Moduls finden Sie auch eine Checkbox zum de-/aktivieren des sog. `Sandbox-Modus`. Ist dieser Aktiv (Hacken gesetzt) ist der Shop "nur" mit einer Sandbox vom Bepado Socialnewtwork verbunden. D.h. Sie können hier mit anderen Shops Tests durch führen, die ohne Konsequenzen sind. Keine Bestellungen werden wirklich ausgeführt. Gerne können Sie unsere beiden Test-Shops benutzen um deren Artikel zu in Ihren Shop test weise zu übernehmen. Oder sie schlagen uns einen Handel vor das wir Produkte bei Ihnen abonnieren und auch bestellen. Die Shops sollten Sie in der Sandbox des Bepado Socialnetworks unter folgenden Namen finden:

- Händler Shop (importiert Ihre Artikel): Mayflower GmbH - Der Localshop
- Lieferant (hier können Sie Artikel importieren): Mayflower GmbH - Der Remoteshop

## Kategorien zuweisen

tba.

## Bezahlmethoden zuweisen

tba.