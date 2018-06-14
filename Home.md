
Welcome to the HHZ_Heckathon_SmartFridge_Barcode wiki!

# 1	Beschreibung des Services bzw. Business Models



# 3	Mögliche Konzepte
## 3.1	Kamera über Kühschrank. Manuelles Drehen nach oben.
Über dem Kühlschrank wird entweder eine Kamera oder ein Barcode Scanner angebracht, der beim Öffnen der Türe aktiviert wird. Wenn man ein Produkt entnimmt oder hineinstellt, dreht man den Barcode kurz nach oben. Das System gibt ein visuelles oder auditives Feedback über die Erkennung. Der Anwender „checkt“ seine Lebensmittel quasi ein oder aus.
Erweiterungsmöglichkeiten:

 - Da das System nicht erkennen kann, ob ein Produkt entnommen oder
   hineingestellt wurde, muss dies auf anderem Wege mitgeteilt werden.
 -- 1. Zweites Scan System anbringen. Auf der linken Seite werden
   Produkte gescannt, die entnommen werden, rechts die die
   hineingestellt werden.
-- 2. Umschaltknopf, der Modus einstellen lässt „entnehmen“ / „hineinstellen“.
###  Benötigte Hardware
###  Benötigte Software
### Vorteile
### Nachteile / Probleme
### Bewertung

## 3.2	Vollautomatische Erkennung ohne manuelles Zutun
Es wird versucht, den Barcode in einer natürlichen Bewegung zu erkennen.
Statistik: Wie oft kann Barcode auf Bildern erkannt werden?



###  Benötigte Hardware
###  Benötigte Software
### Vorteile
### Nachteile / Probleme
### Bewertung

## 3.3 	Barcode Scanner App für Android
Analyse ist direkt in Kamera System implementiert

###  Benötigte Hardware
###  Benötigte Software
### Vorteile
### Nachteile / Probleme
### Bewertung

## 3.4	Alternative: Scanner am Mülleimer


# 4	Software zur Barcode Erkennung

 - Erkennungssoftware: BcTester
 - Webdienst: Online Barcode Reader

# 5	Hardware (von Umsetzung abhängig):
-	1 oder 2 Scanner-Systeme mit Datenbankanbindung
-	Sensor um Türsensor zu erkennen
-	Licht oder Lautsprecher
-	Analyse System

# 6	Value Proposition Canvas
Einfügen aus PPT.


# 7	Design Prinzipien
## Unsichtbar: 
•	Bewegungssensor steuert Beleuchtung
•	Technologie arbeitet im Hintergrund, d.h.Benutzer verwendet Technologie nicht separat / nichtzusätzlich zum Objekt
•	Keine separate GUI
## Überschreibbar: 
•	automatisch angeschaltete Beleuchtung kann wieder ausgeschaltet werden
## Rückkopplung: 
•	LEDs geben Zustandsinformation, z.B. Beobachtung Licht ist aus



# 9	Bewertung des Geschäftsmodells
## 9.1	Fundamental economical principle of IoT nach Elgar Fleisch:
**Beseitigte Medienbrüche:**
- Produkt wird anhand von Barcode identifiziert und in digitalisiert. Speicherung von Produktidentifikation in Datenbank.
- Produkt wird automatisch der Einkaufszettel-App hinzugefügt. Keine manuelle Eintragung notwendig.

**Kostenreduzierung durch Beseitigung der Medienbrüche:**
Die Identifikation von Produkten anhand von Barcodes spart bei Retailern (z.B. Kasse) und im Logistikbereich (z.B. Lager) Unmengen an Zeit und damit Kosten ein. In dem hier vorliegenden Use Case für Privatanwender sind die Vorteile (v.a. Zeitersparnis) gegenüber dem manuellen und individuellen Erstellen eines Einkaufszettels jedoch sehr gering. Dementsprechend resultiert auch kein wirklicher wirtschaftlicher Vorteil für den Anwender. Es ist daher nicht damit zu rechnen, dass viele Anwender bereit sind, Gebühren für diese Art von Service zu entrichten, die das Geschäftsmodell rentabel machen würden.
Anders sieht es aus, wenn man die Kamerasysteme im Retail-Bereich einsetzen könnte, um beispielsweise eine Out-of-Stock Erkennung in Kühltruhen oder Regalen umzusetzen.

## 9.2	Rebound Effekt
Eine Erhöhte 
## 9.3	High resolution sensing
## 9.4	IoT value driver

# 10	Fazit
Service versucht ein Problem zu lösen, das gar nicht vorhanden ist.
