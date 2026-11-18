# Modul 07 – Frequenzantwort

!!! warning "Entwurf – noch nicht für den Kurs freigegeben"
    Dieses Modul ist für eine spätere Erweiterung vorbereitet und noch nicht in die Navigation aufgenommen. Das Anwendungsbeispiel, seine Lastdaten und die ANSYS-Aufnahmen sind noch festzulegen und zu prüfen. Die folgenden Arbeitsschritte beschreiben den vorgesehenen Ablauf; numerische Referenzergebnisse liegen noch nicht vor.

## Lernziele

In diesem Modul werden folgende Inhalte und Kompetenzen vermittelt:

* Unterschied zwischen Modalanalyse und harmonischer Analyse
* Stationäre Antwort einer linearen Struktur auf eine harmonische Last
* Bedeutung von Amplitude, Phase und Frequenzgangfunktion
* Einfluss der Dämpfung auf Resonanzüberhöhungen
* Umsetzung einer harmonischen Analyse mit Modenüberlagerung
* Prüfung von Netz, Frequenzauflösung und berücksichtigter Modenzahl

## Motivation und zentrale Fragestellungen

Die [Modalanalyse](08_modalanalyse.md) bestimmt Eigenfrequenzen und Eigenformen. Sie liefert jedoch keine physikalische Schwingungsamplitude unter einer vorgegebenen äußeren Last. Die harmonische Analyse ergänzt diese Betrachtung: Wie stark schwingt eine Struktur bei einer bestimmten Anregungsfrequenz? Welche Phasenverschiebung besteht zwischen Last und Antwort?

Betrachtet wird die stationäre Antwort nach dem Einschwingen. Ein einzelner Stoß oder der zeitliche Einschwingvorgang erfordert eine transiente Betrachtung. Auch eine harmonische Spannungsberechnung allein ist noch kein Ermüdungsnachweis.

## Theoretischer Hintergrund

### Bewegungsgleichung und stationäre Antwort

Für das lineare FE-Modell mit viskoser Dämpfung gilt:

\[
M\ddot{u}(t)+C\dot{u}(t)+Ku(t)=p(t)
\]

Dabei sind \(M\), \(C\) und \(K\) die Massen-, Dämpfungs- und Steifigkeitsmatrix. Mit der komplexen Lastamplitude \(\hat p\) und \(\omega=2\pi f\) wird die Last als

\[
p(t)=\operatorname{Re}\left(\hat p\,\mathrm{e}^{\mathrm{i}\omega t}\right)
\]

geschrieben. Der entsprechende Ansatz für die stationäre Verschiebung lautet \(u(t)=\operatorname{Re}(\hat u\,\mathrm{e}^{\mathrm{i}\omega t})\). Damit folgt:

\[
\underbrace{\left(K-\omega^2M+\mathrm{i}\omega C\right)}_{K_\mathrm{dyn}(\omega)}\hat u=\hat p
\]

Die dynamische Steifigkeit \(K_\mathrm{dyn}\) hängt von der Anregungsfrequenz ab. Für einen einzelnen Verschiebungsfreiheitsgrad sind \(\lvert\hat u_j\rvert\) die Amplitude und \(\arg(\hat u_j)\) die Phase bezüglich der gewählten Zeitreferenz. Eine Sinusanregung lässt sich in derselben Schreibweise durch eine entsprechende Lastphase darstellen [@AnsysHarmonicTheory].

### Frequenzgangfunktion

Für eine einzelne harmonische Kraft am Freiheitsgrad \(k\) und die Verschiebungsantwort am Freiheitsgrad \(j\) gilt:

\[
H_{jk}(\omega)=\frac{\hat u_j(\omega)}{\hat F_k(\omega)}
\]

Dieser Verschiebungsfrequenzgang hat die Einheit \(\mathrm{m/N}\). Betrag und Phase hängen von Anregungsort, Messort und Richtung ab. Bei mehreren gleichzeitig wirkenden Lasten muss deren räumliche Verteilung einschließlich der relativen Phasen festgelegt werden.

Eine Eigenfrequenz führt nicht zwangsläufig zu einer sichtbaren Spitze in jedem Frequenzgang. Entscheidend ist, ob die Last die betreffende Mode anregt und ob die gewählte Antwortgröße diese Mode erfasst. Deshalb ist ein fester Auswertepunkt mit definierter Richtung aussagekräftiger als ein über die Struktur wechselndes Verschiebungsmaximum.

### Dämpfung und dynamische Überhöhung

Für den viskos gedämpften Einmassenschwinger mit Masse \(m\), Dämpfungskonstante \(d\), Federsteifigkeit \(c\) und konstanter Kraftamplitude \(F_0\) gilt:

\[
m\ddot{x}+d\dot{x}+cx=F_0\cos(\omega t),\qquad
\omega_0=\sqrt{\frac{c}{m}},\qquad
\zeta=\frac{d}{2\sqrt{mc}},\qquad r=\frac{\omega}{\omega_0}
\]

Die Amplitude bezogen auf die statische Auslenkung \(x_\mathrm{stat}=F_0/c\) ist:

\[
V(r)=\frac{X}{x_\mathrm{stat}}
=\frac{1}{\sqrt{(1-r^2)^2+(2\zeta r)^2}}
\]

Die Phasenverzögerung wird quadrantenrichtig mit \(\varphi=\operatorname{atan2}(2\zeta r,1-r^2)\) bestimmt; die Antwort lautet \(x(t)=X\cos(\omega t-\varphi)\). Bei \(r=1\) und \(\zeta>0\) gilt \(V=1/(2\zeta)\). Das Amplitudenmaximum liegt für \(0<\zeta<1/\sqrt{2}\) bei \(r=\sqrt{1-2\zeta^2}\), also etwas unterhalb der ungedämpften Eigenfrequenz.

Mehr Dämpfung reduziert und verbreitert die Resonanzspitze dieses Modells. Sie bringt die Bewegung bei fortgesetzter harmonischer Anregung jedoch nicht zur Ruhe: Der freie Anteil klingt ab, die erzwungene Antwort bleibt bestehen. Ohne Dämpfung existiert bei resonanter Anregung einer angekoppelten Mode keine endliche stationäre Lösung.

!!! note "Geltungsbereich"
    Die Überhöhungsfunktion gilt für einen Einmassenschwinger mit konstanter Kraftamplitude. Bei einer Unwuchtanregung wächst die Kraftamplitude mit dem Quadrat der Drehzahl. Die Kurven dürfen deshalb nicht unmittelbar gleichgesetzt werden.

### Modenüberlagerung

Die Verschiebung wird durch eine begrenzte Anzahl von Eigenformen angenähert:

\[
u(t)\approx\Phi q(t)=\sum_{r=1}^{n}\phi_r q_r(t)
\]

Bei entkoppelbaren modalen Gleichungen gilt für jede berücksichtigte Mode:

\[
\left(k_r-\omega^2m_r+\mathrm{i}\omega c_r\right)\hat q_r=\hat p_r
\]

Die Reduktion kann den Rechenaufwand erheblich verringern. Ihre Genauigkeit hängt von der Eignung der modalen Basis ab. Die Modenzahl ist daher durch Vergleichsrechnungen zu prüfen; die ersten sechs Moden sind kein allgemeines Genauigkeitskriterium. Eine direkte harmonische Lösung benötigt keine vorgeschaltete Modalanalyse [@AnsysHarmonicGuide].

### Modellannahmen und Dämpfungsmodelle

Die Betrachtung setzt lineares Verhalten, kleine Verformungen und unveränderte Lagerungs- und Kontaktzustände voraus. Elastizitätsmodul und Geometrie bestimmen die Steifigkeit; für die Trägheit ist zusätzlich die Dichte erforderlich.

Viskose Dämpfung, modale Dämpfungsgrade und strukturelle Dämpfung sind unterschiedliche Modellierungen. Bei Rayleigh-Dämpfung gilt beispielsweise \(C=\alpha M+\beta K\), mit \(\alpha\) in \(\mathrm{s^{-1}}\) und \(\beta\) in \(\mathrm{s}\). Ein modaler Dämpfungsgrad \(\zeta\) ist dimensionslos. Ein struktureller Verlustfaktor darf nicht ungeprüft als derselbe Zahlenwert eingegeben werden.

## Aufgabenstellung – vorgesehenes Anschlussbeispiel

!!! note "Beispiel noch festzulegen"
    Ziel ist eine harmonische Analyse einer bereits aus der Modalanalyse bekannten Struktur. Ob der dortige Balken verwendet oder ein neues Beispiel entwickelt wird, bleibt offen. Geometrie, Material, Lagerflächen, Lastamplitude, Lastrichtung, Auswertepunkt und Frequenzbereich sind vor der Durchführung verbindlich festzulegen.

Für das spätere Beispiel sind folgende Untersuchungen vorgesehen:

1. Eigenfrequenzen und Eigenformen des gelagerten Modells bestimmen.
2. Eine harmonische Last mit festgelegter Amplitude und Phase aufbringen.
3. Betrag und Phase der gerichteten Verschiebung an einem festen Punkt über der Frequenz auswerten.
4. Den Einfluss der Dämpfung untersuchen. Der aus der Vorlage stammende Wert \(\zeta=0{,}02\) kann als illustrativer Rechenfall dienen; er ist kein experimentell bestimmter Materialkennwert.
5. Netz, Frequenzauflösung und Anzahl berücksichtigter Moden getrennt variieren.
6. Spannungen bei ausgewählten Antwortspitzen untersuchen und die Annahme linearen Verhaltens prüfen.

## Umsetzung in ANSYS – vorgesehener Ablauf

### 1. Projektverwaltung und Geometrieimport

Ein modales Analysesystem anlegen und die festgelegte Geometrie importieren. Projekt und Einheiten wie in den bisherigen Modulen dokumentieren.

### 2. Material und Netz

Elastizitätsmodul, Querkontraktionszahl und Dichte zuweisen. Netz und Elementordnung an die Geometrie anpassen und anhand der relevanten Eigenfrequenzen sowie später der Antwortgrößen prüfen. Eine gleichmäßige Netzansicht allein ist kein Genauigkeitsnachweis.

Eine Euler–Bernoulli-Balkenlösung kann für ausreichend schlanke Balken als analytischer Vergleich dienen. Sie ist nicht mit der tatsächlichen Elementformulierung gleichzusetzen: BEAM188 und BEAM189 berücksichtigen Schubverformungen nach Timoshenko, siehe [Elementtypen](05_elementtypen_ansatzf.md#elementtypen-in-ansys). Bei einem Volumenmodell ist die verwendete Volumenelementformulierung maßgeblich.

### 3. Modalanalyse und Verknüpfung

Die vorgesehenen Lagerbedingungen aufbringen und geeignete Moden berechnen. Anschließend eine harmonische Analyse mit der modalen Lösung verknüpfen. Prüfen, welche Geometrie-, Netz- und Lagerungsdaten übernommen wurden. Die Eigenformdarstellung liefert keine Lastamplitude.

### 4. Harmonische Last und Dämpfung

Lastfläche beziehungsweise Lastort, Richtung, Amplitude und Phase festlegen. Ein Druck wirkt normal zur ausgewählten Fläche; eine globale Richtung darf daraus nur mit Kenntnis der Flächenorientierung abgeleitet werden. Dämpfungsmodell und Parameter ausdrücklich dokumentieren [@AnsysHarmonicGuide].

### 5. Frequenzbereich und Auflösung

Den Frequenzbereich aus Fragestellung und relevanten Moden ableiten. In der Nähe schmaler Spitzen zusätzliche Frequenzpunkte verwenden. Eine pauschale Zahl von 50 Intervallen reicht als Nachweis nicht aus. Die Auflösung erhöhen, bis sich Lage und Höhe der ausgewerteten Spitze ausreichend wenig ändern.

### 6. Auswertung

Gerichtete Verschiebungsamplitude und Phase am festgelegten Punkt auswerten. Frequenz in Hz, Verschiebung mit Einheit und Phase in Grad dokumentieren. Bei einem Phasensprung zunächst die gewählte Winkeldarstellung und sehr kleine Antwortamplituden prüfen.

Spannungen an den für sie maßgebenden Frequenzen untersuchen. Eine Verschiebungsspitze an einem Punkt muss nicht mit der größten lokalen Spannung zusammenfallen. Bei komplexen mehrkomponentigen Spannungszuständen ist die Definition der ausgegebenen Vergleichsspannung einschließlich der Phasenauswertung zu beachten.

## Diskussion der Ergebnisse

* Stimmen auffällige Antwortfrequenzen mit anregbaren Eigenformen überein?
* Wie verändern sich Amplitude und Phase bei veränderter Dämpfung?
* Bleibt das Ergebnis bei feinerem Netz, höherer Frequenzauflösung und größerer modaler Basis stabil?
* Sind Spannungen und Verschiebungen mit den linearen Modellannahmen vereinbar?
* Nähert sich die Antwort bei niedrigen Frequenzen der entsprechenden statischen Lösung an, sofern keine Starrkörperbewegung vorliegt?

Numerische Ergebnisse sind erst nach Durchführung dieser Prüfungen zu ergänzen. Ein Vergleich mit einer analytischen Lösung prüft das Rechenmodell; eine experimentelle Validierung erfordert Messdaten.

## Arbeitsstand des Beispiels

Die Geometrie [Hbeam.stp](media/09_frequenzantwort/Hbeam.stp) und die zehn ursprünglichen englischen Aufnahmen liegen als Arbeitsmaterial im Medienordner dieses Moduls. Sie dokumentieren die Herkunft des H-Profil-Beispiels und werden noch nicht als Kursanleitung eingebunden.

Die Vorlage verwendet ein an beiden Stirnflächen fixiertes H-Profil, eine globale Elementgröße von 15 mm und eine Druckamplitude von 2.000 MPa. Materialdaten und Belastung sind für ein belastbares Referenzbeispiel nicht hinreichend dokumentiert beziehungsweise geprüft. Diese Einstellungen und die daraus gezeigten Ergebnisse werden deshalb nicht als Referenz übernommen. Für eine spätere Verwendung sind eine geeignete Last, eine nachvollziehbare Netzstudie und neue DE/EN-Aufnahmen erforderlich.

## Quiz zur Selbstkontrolle

<!-- markdownlint-disable MD033 -->

<?quiz?>
question: Welche Antwort berechnet eine harmonische Analyse?
answer: Den vollständigen Einschwingvorgang nach dem Einschalten einer Last
answer-correct: Die stationäre Antwort auf eine harmonische Anregung
answer: Ausschließlich Eigenfrequenzen ohne äußere Last
content:
Amplitude und Phase werden für die vorgegebene Anregungsfrequenz bestimmt.
<?/quiz?>

<?quiz?>
question: Was geschieht bei vorhandener Dämpfung und fortgesetzter harmonischer Anregung?
answer-correct: Der freie Anteil klingt ab; die stationäre erzwungene Antwort bleibt bestehen.
answer: Jede Bewegung kommt nach ausreichend langer Zeit zum Stillstand.
answer: Die Kraftamplitude wird automatisch null.
content:
Dämpfung bedeutet bei fortgesetzter Anregung nicht, dass die Struktur zur Ruhe kommt.
<?/quiz?>

<?quiz?>
question: Wie wird eine schmale Resonanzspitze zuverlässig aufgelöst?
answer: Durch eine möglichst große Lastamplitude
answer: Durch genau sechs Eigenmoden in jedem Modell
answer-correct: Durch eine Prüfung mit zusätzlichen Frequenzpunkten im Bereich der Spitze
content:
Netz, modale Basis und Frequenzauflösung sind getrennt zu prüfen.
<?/quiz?>

<?quiz?>
question: Warum kann eine Eigenfrequenz im gewählten Frequenzgang kaum sichtbar sein?
answer: Jede Eigenfrequenz muss in jedem Frequenzgang gleich stark erscheinen.
answer-correct: Die Last regt die Mode kaum an oder der Auswertepunkt erfasst sie kaum.
answer: Die Materialdichte spielt in der Dynamik keine Rolle.
content:
Ort und Richtung von Anregung und Antwort bestimmen die Sichtbarkeit einer Mode.
<?/quiz?>

<!-- markdownlint-enable MD033 -->
