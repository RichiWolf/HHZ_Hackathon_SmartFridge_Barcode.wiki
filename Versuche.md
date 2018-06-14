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