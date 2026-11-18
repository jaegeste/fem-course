# Übungen

Die folgenden Übungen dienen der **Vertiefung der in den Modulen erworbenen Kenntnisse**. Für alle FE Berechnungen sind Ergebnisse zu erzeugen, deren Betrag möglichst unabhängig vom Vernetzungseinfluss ist. In allen Excel Berechnungen ist jede verwendete Zahl mit ihrer jeweiligen Einheit anzugeben. Analytische Lösungen sind im Hinblick auf die Klausur konsequent in Excel zu erstellen.

---

<!--
TODO: Vom Dozenten zu überarbeiten. Erst nach ausdrücklicher Freigabe wieder einblenden.

## Drucksensor – Aufgabenentwurf

!!! warning "Entwurf – noch nicht als Klausuraufgabe freigegeben"
    Geometrieimport, Verbindung zwischen Membran und Rahmen sowie Referenzergebnisse sind vor dem Einsatz in einer Übung oder Klausur zu prüfen. Die Aufgabe vertieft bekannte FEM-Methoden; Kenntnisse über elektrische Sensorauswertung werden nicht vorausgesetzt.

### Aufgabenstellung

Gegeben ist die Geometrie eines Drucksensors in der Datei [drucksensor.stp](media/uebungen/drucksensor.stp). Eine quadratische Membran mit einer freien Seitenlänge von **10 mm** und einer Dicke von **0,1 mm** wird durch einen umlaufenden Rahmen getragen. Die Außenabmessungen des Rahmens betragen **14 mm × 14 mm**, seine Höhe beträgt **1 mm**.

Für diese Aufgabe wird Silizium vereinfachend als homogen, isotrop und linear-elastisch modelliert. Verwenden Sie **E = 163.000 N/mm²** und **ν = 0,27**. Die Unterseite des umlaufenden Rahmens sei fest eingespannt. Zwischen Membran und Rahmen wird eine durchgehende mechanische Verbindung ohne Relativbewegung angenommen. Auf die freie Membranoberseite wirkt ein gleichmäßiger Druck von **p = 1 kPa = 0,001 N/mm²** senkrecht nach unten. Rechnen Sie mit kleinen Verformungen.

### Drucksensor Teilaufgabe a)

Nutzen Sie zwei zueinander senkrechte Symmetrieebenen durch die Membranmitte und erstellen Sie ein Viertelmodell. Begründen Sie in Excel, weshalb Geometrie, Material, Lagerung und Last diese Reduktion erlauben. Welche Verschiebungskomponenten sind an den Schnittflächen zu sperren? Welcher Druck ist auf das Viertelmodell aufzubringen?

### Drucksensor Teilaufgabe b)

Berechnen Sie in ANSYS die Verschiebung der Membranmitte senkrecht zur Membran. Dokumentieren Sie die Auswerterichtung und verwenden Sie für die folgenden Vergleiche den Betrag dieser Verschiebung. Führen Sie eine Netzstudie durch und weisen Sie nach, dass sich die ausgewertete Verschiebung bei weiterer Verfeinerung um weniger als **5 %** ändert. Dokumentieren Sie Netzgrößen, Elementzahlen und Ergebnisse in Excel.

### Drucksensor Teilaufgabe c)

Für eine ideal an allen vier Rändern eingespannte, dünne quadratische Platte unter gleichmäßigem Druck gilt näherungsweise [@TimoshenkoPlates1959]:

\[
D=\frac{Et^3}{12(1-\nu^2)},\qquad
w_\mathrm{max}=0{,}00126\,\frac{pa^4}{D}
\]

Dabei ist \(a\) die **volle freie Seitenlänge** der Platte, \(t\) ihre Dicke und \(D\) die Plattenbiegesteifigkeit in \(\mathrm{N\,mm}\), wenn mit N und mm gerechnet wird. Die Formel setzt kleine Durchbiegungen und eine ideale Randeinspannung voraus.

Berechnen Sie die analytische Mittendurchbiegung in Excel und bestimmen Sie die relative Abweichung Ihres FE-Ergebnisses vom analytischen Wert. Beurteilen Sie zusätzlich das Verhältnis \(w_\mathrm{max}/t\). Erläutern Sie, weshalb ein mitmodellierter Rahmen trotz fester Lagerung seiner Unterseite von der idealen Einspannung direkt am Membranrand abweichen kann. Netzkonvergenz und Übereinstimmung mit dem analytischen Ersatzmodell sind getrennt zu beurteilen.

### Drucksensor Teilaufgabe d)

Der Druck werde bei unveränderter Geometrie auf **2 kPa** erhöht. Sagen Sie die Mittendurchbiegung anhand Ihres linear-elastischen FE-Ergebnisses voraus und überprüfen Sie die Vorhersage in ANSYS. Dokumentieren Sie in Excel, auf welchen Modellannahmen diese Skalierung beruht.

---
-->

## Stahllineal

Gegeben ist die Geometrie eines Stahllineals in der Datei [lineal.stp](media/uebungen/lineal.stp). Es wird durch eine Kraft \(F\) auf Zug in seiner Längsrichtung belastet, der Werkstoff sei Baustahl laut ANSYS Datenbank, jedoch mit einem **E-Modul von 210.000 N/mm²** und einer **Streckgrenze von 300 MPa**.

### Stahllineal Aufgabenteil a)

Berechnen Sie in Excel den Betrag der Zugkraft, bei der gerade noch keine plastische Verformung auftritt. Wie groß ist die resultierende Längenänderung bei dieser Kraft? Es gilt das Hooke’sche Gesetz \(\sigma = \varepsilon \cdot E\).

### Stahllineal Aufgabenteil b)

Weisen Sie Ihr Ergebnis für Kraft beziehungsweise Spannung und Verformung mit einer Berechnung in ANSYS nach. Wählen Sie die Randbedingungen so, dass die Querkontraktion des Bauteils an keiner Stelle verhindert wird.

---

## Niederhalter

Gegeben ist der dargestellte Niederhalter in der Datei [niederhalter.stp](media/uebungen/niederhalter.stp). Er sei auf Druck beansprucht und eingespannt gemäß Abbildung. Seine Querschnittsfläche im kleinen Querschnitt ist 300 mm².

[![Randbedingungen statisch mechanische Analyse des Niederhalters](media/uebungen/niederhalter.png){width=350px}](media/uebungen/niederhalter.png "Randbedingungen statisch mechanische Analyse des Niederhalters"){.glightbox}

Berechnen Sie für den Übergang zwischen dem kleinen und großen Querschnitt die Kerbformzahl. Verwenden Sie hierzu ANSYS und Excel. Es gilt \(\sigma_k = \sigma_n \cdot \alpha_k\).

---

## Gekerbte Welle

Gegeben ist die in der Abbildung dargestellte Welle in der Datei [gekerbte_welle.stp](media/uebungen/gekerbte_welle.stp). Sie wird an ihrem rechten Ende (Stelle B) fest eingespannt, am linken Ende (Stelle A) mit einem Biegemoment **M = 250 Nm** belastet, vgl. Abbildung.

<!-- markdownlint-disable MD033 --> <br> <!-- markdownlint-enable MD033 -->

[![Welle mit kritischem Querschnitt](media/uebungen/gekerbte_welle.png){width=500px}](media/uebungen/gekerbte_welle.png "Welle mit kritischem Querschnitt"){.glightbox}

### Gekerbte Welle Teilaufgabe a)

Identifizieren Sie in ANSYS den kritischen Querschnitt und werten Sie dort die Vergleichsspannung möglichst genau aus. Verwenden Sie ein Konvergenzkriterium. Etwaige Stellen mit divergierenden Ergebnissen sind aus der Ergebnisbetrachtung auszuschließen.

### Gekerbte Welle Teilaufgabe b)

Die nominelle Spannung im Kerbgrund der mittigen Kerbe sei **14.50 MPa**. Wie groß ist die Kerbformzahl? Dokumentieren Sie Ihre Vorgehensweise in Excel. Es gilt:

\[
\sigma_{\text{max}} = \sigma_N \cdot \alpha_k
\]

---

## Grundplatte, Biegung

Gegeben ist die in der Abbildung dargestellte Grundplatte in der Datei [grundplatte.stp](media/uebungen/grundplatte.stp), ihr Werkstoff sei Baustahl laut ANSYS-Datenbank.

<!-- markdownlint-disable MD033 --> <br> <!-- markdownlint-enable MD033 -->

[![Bauteil Grundplatte, Biegung.](media/uebungen/grundplatte.png){width=450px}](media/uebungen/grundplatte.png "Bauteil Grundplatte, Biegung."){.glightbox}

### Grundplatte, Biegung Teilaufgabe a)

Die Grundplatte sei an der Unterseite (in der Abbildung ist das die nicht sichtbare Fläche unten) vollflächig fest eingespannt. Zudem wirkt an der in der Abbildung rot gekennzeichneten Fläche die Kraft **F = 100 kN**.

Wo ist die höchstbeanspruchte Stelle am Bauteil? Implementieren Sie hierzu ein Modell in ANSYS, das rein dem Zweck dient, in einer globalen Analyse den kritischen Querschnitt zu bestimmen. Dokumentieren Sie ihr Ergebnis in EXCEL (z.B. durch einen Screenshot).

### Grundplatte, Biegung Teilaufgabe b)

Erstellen Sie für den unter a) identifizierten Bereich des Bauteils ein fokussiertes Ergebnis für die Vergleichsspannung und ermitteln Sie mittels adaptiver Vernetzung eine möglichst gut angenäherte Lösung (Änderung < 10 %).

---

## Grundplatte, Zug

Gegeben ist die in der Abbildung dargestellte Grundplatte in der Datei [grundplatte.stp](media/uebungen/grundplatte.stp), ihr Werkstoff sei Baustahl laut ANSYS-Datenbank. Die Grundplatte sei hier durch die Kraft **F = 750 kN** auf Zug beansprucht, siehe Abbildung links. Die Grundplatte sei an der Unterseite (in der Abbildung ist das die nicht sichtbare Fläche unten) vollflächig fest eingespannt.

[![Bauteil Grundplatte, Zug.](media/uebungen/grundplatte_2_3.png){width=700px}](media/uebungen/grundplatte_2_3.png "Bauteil Grundplatte, Biegung."){.glightbox}

### Grundplatte, Zug Teilaufgabe a)

Schätzen Sie in Excel die Längenänderung des zylindrischen Querschnitts (gekennzeichnet in der Abbildung rechts) ab. Es gilt das Hooke’sche Gesetz:  

\[
\sigma = \varepsilon \cdot E
\]

Die Daten des zylindrischen Querschnitts sind:  

* Länge: 30 mm
* Außendurchmesser: 100 mm
* Bohrungsdurchmesser: 20 mm

### Grundplatte, Zug Teilaufgabe b)

Implementieren Sie die Grundplatte unter Zugbelastung in ANSYS. Die Kraft wirke wie in der Abbildung dargestellt auf die rot gekennzeichneten Flächen.  

Erstellen Sie ein Ergebnis, das die Verformung der grün gekennzeichneten Fläche darstellt, siehe Abbildung rechts.  

### Grundplatte, Zug Teilaufgabe c)

Zwischen der Verformung aus Aufgabenteil a) und der aus Aufgabenteil b) ist ein Unterschied von einigen 1/1000 mm feststellbar. Erläutern Sie in Excel die Gründe für diese Abweichung.

---

## Rechteckflansch

Gegeben ist der in der Abbildung dargestellte Rechteckflansch in der Datei [rechteckflansch.prt](media/uebungen/rechteckflansch_schnitt.stp), sein Werkstoff sei Baustahl (ltd. ANSYS-Datenbank).

[![Rechteckflansch](media/uebungen/rechteckflansch.png){width=400px}](media/uebungen/rechteckflansch.png "Rechteckflansch"){.glightbox}

### Rechteckflansch Aufgabenteil a)

Nutzen Sie mittels *Zyklischer Bereich* die Symmetrie des Rechteckflanschs aus. Berechnen Sie in ANSYS die maximale Vergleichsspannung und die maximale Verformung.

* Fest eingespannt sei der Rechteckflansch an den äußeren Bohrungen (in der Abbildung blau gekennzeichnet).  
* An der inneren Bohrung wirke ein Druck **P = 200 bar**.
* Verfeinern Sie das Netz an den Stellen höchster Vergleichsspannung händisch.

### Rechteckflansch Aufgabenteil b)

**Zusätzlich** zum in a) implementierten Druck wirke eine Zugkraft **F = 25 kN** auf die Stirnfläche des Rechteckflanschs, siehe Abbildung:

[![Rechteckflansch, Fläche für Zugkrafteinleitung](media/uebungen/rechteckflansch_2.png){width=400px}](media/uebungen/rechteckflansch_2.png " Fläche für Zugkrafteinleitung"){.glightbox}

Erweitern Sie ihr Modell um die Kraft und berechnen Sie mittels ANSYS die maximale Vergleichsspannung und die maximale Verformung.

---

## Tisch

Gegeben ist das unten gezeigt Video eines Tischs sowie die zugehörige Geometrie [tisch.stp](media/uebungen/tisch.stp). Zu sehen ist ein Tisch, der nach einer kurzen Auslenkung mit großer Amplitude und über eine lange Dauer schwingt. Ein solches Verhalten ist für den Einsatz im Esszimmer unerwünscht.

<!-- markdownlint-disable MD033 -->
<video controls width="700">
  <source src="../media/08_modalanalyse/tisch.mp4" type="video/mp4">
  Ihr Browser kann dieses Video nicht wiedergeben.
</video>
<!-- markdownlint-enable MD033 -->

### Tisch Aufgabenteil a)

Welche zwei Parameter könnten verändert werden, um Abhilfe für dieses Problem zu schaffen? Die Fragestellung ist aus maschinendynamischer Sicht zu beantworten. Die beiden Möglichkeiten sind in Excel zu benennen.

**Hinweis:** Es sind keine Berechnungen erforderlich.  

### Tisch Aufgabenteil b)

Führen Sie für den Tisch eine Modalanalyse in ANSYS durch, mit der sich das im Video gezeigte Phänomen numerisch erfassen lässt. Wählen Sie die Randbedingungen (z. B. Einspannungen, Kontakte) zweckmäßig und berechnen Sie die ersten **acht** Eigenmoden. Für die gesamte Baugruppe ist zunächst das Material *Baustahl* aus der ANSYS-Materialdatenbank zu verwenden.

### Tisch Aufgabenteil c)

Erweitern Sie anschließend das implementierte Modell um eine differenzierte Materialzuweisung. Die Materialien sind wie folgt zu definieren:

* Gestell: Aluminium  
  Dichte 2.7 kg/dm³, Elastizitätsmodul 70 GPa, Querkontraktionszahl ν = 0.35

* Tischplatte: Eiche  
  Dichte 0.94 kg/dm³, Elastizitätsmodul 23 GPa, Querkontraktionszahl ν = 0.4

Welchen Einfluss hat die Materialwahl auf die Eigenfrequenzen? Dokumentieren Sie die Ergebnisse in Excel.

### Tisch Aufgabenteil d)

Unter realen Einsatzbedingungen ist der Tisch nicht immer leer. Erweitern Sie das Modell daher um eine zusätzliche Masse, die den Tisch durch ein umfangreiches Angebot an Speisen und Getränken belastet. Die Art der Implementierung sowie die gewählten Parameter sind zweckmäßig zu wählen.

---

## Straßenlaterne

Gegeben ist das Video einer Straßenlaterne.

<!-- markdownlint-disable MD033 -->
<video controls width="700">
  <source src="../media/08_modalanalyse/lampe.mp4" type="video/mp4">
  Ihr Browser kann dieses Video nicht wiedergeben.
</video>
<!-- markdownlint-enable MD033 -->

### Straßenlaterne Aufgabenteil a)

Beschreiben Sie kurz und in Stichworten, welches Phänomen zu sehen ist. Verwenden Sie hierzu Excel.  

### Straßenlaterne Aufgabenteil b)

Erstellen Sie mit der Geometrie [lampe.stp](media/uebungen/lampe.stp) eine Analyse in ANSYS, mit der Sie das Phänomen zumindest grundlegend nachbilden können. Werkstoff *Baustahl* (laut ANSYS-Datenbank).  

### Straßenlaterne Aufgabenteil c)

Welche der von Ihnen berechneten Eigenfrequenzen ist im Video zu sehen? Geben Sie die Mode in Excel an.  
