
Welcome to the HHZ_Heckathon_SmartFridge_Barcode wiki!

# 1	Beschreibung des Services bzw. Business Models

# 2	Architektur für Service (nach Elgar Fleisch):
**1. Digital Services**  
Produkte automatisch auf Einkaufszettel hinzufügen, wenn sie nicht mehr gebraucht werden.

**2. Analytics**  
Analyse kann entweder in unmittelbarer Reichweite (Raspi), auf Server im Netzwerk oder in der Cloud geschehen.
Barcode Erkennung im Bild oder Video.

**3. Connectivity**  
Stromversorgung der Kamera im Kühlschrank sehr schwierig umzusetzen, sofern Service eine Nachrüstlösung darstellen soll und Kühlschrank nicht selbst produziert wird.
Bildübertragung sollte generell wireless erfolgen, um Flexibilität bei der Platzierung zu erhöhen. WLAN/Wifi Direct (Infrastruktur-orientiert) als mögliche Technologie um hohe Übertragungsrate und Kompatibilität (in vielen Kamerasystemen verfügbar) zu erreichen. WLAN in Küchen im Normalfall vorhanden. Weitere Konnektivität von Analyseverfahren abhängig.

 - Verbindung per Wifi direct zu Basisstation in der Nähe, die
   Verbindung weiterleitet oder auf der direkt die Analyse ausgeführt
   wird.

-	Integration ins WLAN Netzwerk. Analyse kann überall ausgeführt werden.
GoPro: WiFi 802.11. b/g/n (bis zu 240 Mbit/s), 2.5/5 GHz, Reichweite im Haus 70m, Reichweite im Freien 250m
Neuer: 802.11ac für hohe Datenraten bei 5 GHz. Theoretisch 6Gbit/s möglich. Meisten Geräte nur 1733 Mbit/s.

**4. Sensors and Actuators:**  
Kamerasystem (GoPro, Handy, Webcam)
Sensor, der Türöffnung oder Licht im Kühlschrank erkennt, damit Kamera weiß, wann sie Bilder machen muss.

**5. Physical Thing:**  
Küche und Kühlschrank bilden die Umgebung. Produkte und Barcode sind der eigentliche physikalische Gegenstand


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

# 8	Versuche
## 8.1	USB Webcam mit PC Software
**Verwendete Produkte:**
•	Logitech C930E USB Webcam
-- 1080p 
--	90° Sichtfeld
--	4-fach-Zoom
•	Software bcWebCam von QualitySoft
-- Erkennung von EAN, QR, linearen Codes
-- SDK zur Einbindung in eigene Programme

**Ziel:**  
Evaluieren, wie gut Kamera und Software den Barcode erkennen können.

**Aufbau:**  
1.	bcWebCam Software auf Windows Rechner installieren.
2.	Logitech WebCam per USB verbinden und einrichten.
3.	bcWebCam starten und einrichten.
4.	Produkte an Kamera vorbei bewegen und schauen, ob Software den Barcode erkennt.
5.	Verschiedene Einstellungen und Entfernungen ausprobieren.
Screenshots:

**Ergebnisse:**
-	Beim schnellen vorbei bewegen der Produkte (entspricht normaler Bewegung) kann kein Barcode erkannt werden. Eine Erkennung ist nur möglich, wenn der Barcode kurz still vor der Kamera platziert wird.
Gründe:
--	Webcam hat nur 30 FPS. Kamera, die das im vorbeibewegen erkennen kann, wäre viel zu teuer.
--	Autofokus ist nicht schnell genug. Fokus kann in Software fest eingestellt werden, dann müssen Barcodes aber immer in gleicher Entfernung vorbeibewegt werden. Bringt nur geringe Vorteile.
-	Auflösung vs. Bilderkennungsrate: Bei hoher Auflösung können die Barcodes besser und in weiterer Entfernung erkannt werden, dafür benötigt die Software mehr Zeit für die Überprüfung/Aktualisierung des Bildes. Bei geringer Auflösung hat man zwar ein flüssigeres Bild, die Erkennung funktioniert jedoch trotzdem nicht besser.
-	Aktivierung von Erkennung von schrägen Barcodes erhöht die Erkennungszeit ebenfalls leicht.
## 8.2	Mobile Kameras an Kühlschrank anbringen
**Verwendete Produkte:**
1.	GoPro Hero 5 Black

**Ziel:**  
Herausfinden, wo die beste Position für Kameras an/in einem Kühlschrank wäre, um Barcodes zu erkennen. Barcodes müssen auf Bild/Video nicht gelesen werden können, sondern nur sichtbar sein - es geht rein um die Positionierung.

**Aufbau:**  
1.	Kameras an verschiedenen Stellen platzieren.
2.	Zeitraffer- oder Videoaufnahme aktivieren.
3.	Bilder/Videos am PC manuell untersuchen.
4.	Statistische Auswertung für jede Position.

## 8.3	Barcode Scanner Apps für Handy evaluieren
## 8.4	Barcode Software zum gemachte Bilder analysieren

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
