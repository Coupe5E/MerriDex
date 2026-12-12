<p align="center">
  <img src="docs/assets/meeridex-banner.svg" alt="MeeriDEX – Deine Meeri-Bande. Alles im Nest." width="100%">
</p>

# MeeriDEX & MeeriDex Companion

Ein gemütliches Zuhause für deine Meerschweinchenkartei: **Tiere und Fotos verwalten, Stammbäume entdecken, Gewichte verfolgen und deine Zucht im Blick behalten** – im verspielten Pixellook. Am Windows-PC planst und verwaltest du deine Bande; mit der Android-App fotografierst und erfasst du direkt bei deinen Meeris. Beide gleichen ihre Daten im privaten WLAN ab.

## Installation & Downloads

<p align="center">
  <a href="https://github.com/Coupe5E/MerriDex/releases/latest/download/MeeriDEX-Setup.exe"><img src="docs/assets/windows-download.svg" alt="MeeriDEX für Windows installieren – Setup" width="280"></a>
  <a href="https://github.com/Coupe5E/MerriDex/releases/download/companion-v2.0.19/MeeriDex-Companion-2.0.19-test.apk"><img src="docs/assets/android-download.svg" alt="MeeriDex Companion für Android herunterladen – Test-APK" width="280"></a>
</p>

**Aktuelle Downloads:** Windows **2.0.26** · Android **2.0.19**. [Versionshinweise und ältere Downloads stehen unter Releases.](https://github.com/Coupe5E/MerriDex/releases)

| Am Windows-PC einziehen | Auf Android loslegen |
| --- | --- |
| **1.** Windows-Installer herunterladen und starten. | **1.** Die APK direkt auf dem Handy herunterladen und öffnen. |
| **2.** Die Windows-Abfrage bestätigen, installieren und die gewünschte Desktop-Verknüpfung anlegen lassen. | **2.** Falls angefordert, die Installation für die verwendete Downloadquelle erlauben und **Installieren** wählen. |
| **3.** MeeriDEX öffnen, bestehende Kartei übernehmen oder neu beginnen und bei Bedarf die Lizenz aktivieren. | **3.** Ein Tier anlegen oder die App über **Sync** mit dem PC verbinden. |

### Neu installieren oder vorhandene Version aktualisieren

**Neu hier?** Den Windows-Installer oben starten, Windows bestätigen und MeeriDEX öffnen. Der Installer legt die Verknüpfungen an; die Kartei liegt automatisch im beschreibbaren Benutzerordner.

**Schon eine Kartei vorhanden?** MeeriDEX schließen und denselben Installer starten. Ab 1.9.35 wird eine eindeutig gefundene bisherige Kartei automatisch mit Fotos und Profil geprüft übernommen – einschließlich ZIP- und Excel-Sicherung. Bei mehreren unterschiedlichen Karteien wählst du einmal die passende aus. Die ursprünglichen Daten bleiben erhalten. [Umzug und Hilfe](docs/Handbuch.md#von-einer-alten-version-umziehen).

**„Zugriff auf den Pfad verweigert“ bei einem alten Update?** Einmal den aktuellen Installer oben starten. Keine Ordnerrechte ändern und MeeriDEX nicht dauerhaft als Administrator ausführen. Bereits verteilte alte Programmdateien erhalten diese Hilfe erst mit dem Update.

**Windows-Installation:** Installation im Programme-Ordner mit Startmenüeintrag und optionaler Desktop-Verknüpfung. Nur Installation und Programmupdates benötigen die Windows-Bestätigung. MeeriDEX startet danach ganz normal ohne Adminrechte. Die Tierdaten bleiben getrennt im beschreibbaren Benutzerordner. Eine eindeutig gefundene bisherige Kartei wird beim ersten Start gesichert übernommen; eine Deinstallation lässt deine Tierdaten erhalten.


**Voraussetzungen:** Windows 10/11 mit .NET Framework 4.8 oder passender neuerer 4.x-Laufzeit · Android ab 8.0. **Beide Programme sind kostenlos. Windows benötigt die vorhandene persönliche Aktivierung; Android kommt ohne Aktivierung aus.** Companion ist eine Testversion außerhalb des Play Stores.

[Windows-Installer / Releasehinweise](https://github.com/Coupe5E/MerriDex/releases/latest) · [Android-Release](https://github.com/Coupe5E/MerriDex/releases/tag/companion-v2.0.19) · [.NET von Microsoft](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net48-offline-installer)

**Ausführliche Installationsanleitung:** [Windows Schritt für Schritt](docs/Handbuch.md#desktop-installieren-und-aktualisieren) · [SmartScreen-Hilfe](docs/Handbuch.md#windows-smartscreen-beim-download-oder-start) · [Android Schritt für Schritt & Warnmeldungen](docs/Handbuch.md#android-installieren--schritt-für-schritt) · [Windows 7](docs/Handbuch.md#hinweis-zu-windows-7)

<details>
<summary><strong>Du hast MeeriDEX oder Companion schon installiert?</strong></summary>

Am PC **Updates prüfen** verwenden. Reguläre Windows-Updates ersetzen die Programm-EXE. Wenn eine Reparatur nötig ist, zeigt MeeriDEX den Grund an und öffnet das Setup nach Klick auf **Installer starten**. Nach einem unterbrochenen Update kannst du den Download fortsetzen. Für ein manuelles Windows-Update MeeriDEX schließen und den aktuellen Installer ausführen. Eine eindeutig gefundene portable Kartei wird ab 1.9.35 automatisch gesichert übernommen. Bei mehreren unterschiedlichen Karteien folgt eine Auswahl. Die Android-APK **über die vorhandene App installieren** und dabei die App-Daten behalten.

Bei Windows-Versionen bis 1.9.15 den aktuellen Installer einmal manuell herunterladen: Die damalige Downloadgrenze verhindert den automatischen Bezug großer Programmdateien. Companion bis einschließlich 2.0.16 benötigt einmalig den direkten Download der aktuellen APK (bisherige 256-MiB-Grenze).

`.sha256`-Dateien dienen zur Prüfsummenkontrolle. GitHubs „Source code“-Archive sind keine Installationspakete.

[Alle Installations- und Aktualisierungsschritte](docs/Handbuch.md#desktop-installieren-und-aktualisieren)

</details>

---

## Neu in Windows 2.0.26 und Companion 2.0.19

**Ein kleiner Stolperstein beim Windows-Update ist behoben:** Eine gesperrte oder schreibgeschützte ältere Rückfalldatei konnte den Programmaustausch verhindern. MeeriDEX sichert die bisherige EXE nun zuerst unter einem eigenen Namen. Eine blockierte ältere Rückfalldatei bleibt erhalten und hält den erfolgreichen Austausch nicht mehr auf.

**Bei „Die Datei, die ersetzt werden soll, kann nicht entfernt werden“:** MeeriDEX schließen und den [aktuellen Windows-Installer](https://github.com/Coupe5E/MerriDex/releases/download/v2.0.26/MeeriDEX-Setup.exe) einmal über die bestehende Installation laufen lassen. Dadurch wird auch der geschützte Starthelfer aktualisiert. Die Programm-EXE allein aktualisiert diesen Helfer nicht. Die vorhandene Kartei wird weiterverwendet.

**Gut versorgt – jetzt auch unterwegs:** In Companion lassen sich Befunde, Beobachtungen und Behandlungen direkt in der **Krankenstation** anlegen, bearbeiten und nach Bestätigung entfernen. Tierauswahl, Verlaufssuche, Statusfilter und eine Familienansicht für Vorfahren/Nachkommen helfen beim Nachsehen. Aus dem Tierprofil führt ein Knopf direkt zum richtigen Meeri. Der bekannte Pixellook bleibt; Eingaben und Verläufe sind gut lesbar.

Gesundheitseinträge reisen beim WLAN-Sync mit. Änderungen auf beiden Geräten werden weiterhin als Tierprofil-Konflikt am PC ausgewählt. Companion **2.0.19 benötigt Windows ab 2.0.25 für den WLAN-Abgleich**. Verpaarungen und Zuchtgruppen bleiben auf beiden Geräten bearbeitbar.

Reguläre Windows-Updates laden weiterhin **MeeriDEX.exe**. Das Setup bleibt für Erstinstallation und ausdrücklich gewählte Reparatur; es wird kein allgemeiner Installer-Zwang eingeführt.

[Windows-Änderungen](https://github.com/Coupe5E/MerriDex/releases/tag/v2.0.26) · [Android-Änderungen](https://github.com/Coupe5E/MerriDex/releases/tag/companion-v2.0.19) · [Handbuch](docs/Handbuch.md)

## Ein Blick in dein Meeri-Nest

<p align="center">
  <img src="docs/assets/meeri-rosette.png" alt="Rosetten-Meeri aus MeeriDEX" width="96">
  <img src="docs/assets/meeri-glatthaar.png" alt="Glatthaar-Meeri aus MeeriDEX" width="96">
</p>

### MeeriDEX · Die ganze Bande am Windows-PC

| Bereich | Das steckt drin |
| --- | --- |
| **Meine Meeris & Profile** | Tiere anlegen, suchen, sortieren und bearbeiten: Name, Geschlecht, Geburtstag, Rasse, Farbe, Herkunft, Eltern, Notizen und Kastrationsangaben. Profile bieten Tabs für Nachkommen, Notizen und Auszeichnungen. Mehrere Fotos pro Tier und optionale RFID-Chipnummern gehören dazu. |
| **Familie & Stammbäume** | Mutter, Vater und Geschwister verknüpfen, Familienbäume über drei bis sechs Generationen erkunden und Profile direkt öffnen. |
| **A4-Stammbaum & PDF** | Stammbäume mit Tierfoto, Vorfahrenbildern und Zuchtlogo als A4-PDF speichern oder drucken. Sichtbare Angaben anpassen und größere Familien auf Folgeseiten ausgeben. |
| **Finanzen** | Einkaufswerte, Abgabepreise und frei benennbare Einnahmen sowie Ausgaben erfassen, eigene Buchungen bearbeiten oder löschen und den Saldo im rot-grünen Verlauf verfolgen. Verkaufspreise auch direkt in Finanzen bearbeiten; der Abgabebereich bleibt synchron. Finanzdaten lassen sich mit Companion abgleichen. |
| **Gewicht & Erinnerungen** | Messungen mit Datum erfassen und als Verlauf ansehen. Eigene Aufgaben mit Termin, Wiederholung und Notizen anlegen, abhaken oder verschieben. |
| **Zuchtgruppen** | Eigene Gruppen mit Fell, Farbe, Notizen und mehreren Mitgliedschaften pro Tier pflegen; mit Companion in beide Richtungen abgleichen. Zuchtgruppen bleiben getrennt von Verpaarungen. |
| **Verpaarungen & Würfe** | Laufende Käfiggruppen oben ansehen, geplante und beendete Verpaarungen aufklappen und beendete Einträge gesichert löschen. Start- und Enddaten sowie Würfe mit Eltern, Jungtieren und M/W/T-Quote verwalten. |
| **Farben & WurfOrakel** | Rassen, Farbvorlagen und bekannte Trägergene erfassen, Zucht-Favoriten speichern und mögliche Genpaare des Nachwuchses ansehen. Genstatus, Quellen und Stammbaum-Hinweise helfen beim Einordnen. |
| **Krankenstation** | Befunde, Verdachtsfälle, Behandlungen und Krankheitsverläufe dokumentieren sowie Familienbeziehungen nachsehen. |
| **Abgabe & MeeriHimmel** | Ausgezogene Tiere mit Datum, Kontaktangaben und optionalem Verkaufspreis verwalten. Bearbeitbare Abgabemappen mit Geburtsurkunde, Schutzvertragsvorlage und Futterliste als PDF erstellen. Verstorbene Meeris behalten ihr Profil, ihre Fotos und ihren Platz im Stammbaum. |
| **Züchterprofil** | Zuchtname, Ort, Kontakte und ein eigenes Logo hinterlegen; Vorgaben für neue Tiere übernehmen. |
| **Adressbuch & Vorschläge** | Züchterkontakte und zugehörige Käufe und Verkäufe ansehen, Kontakte bei der Abgabe auswählen und mit Companion abgleichen. Gespeicherte Zuchtnamen, Orte und Kostenbezeichnungen beim Tippen wiederverwenden. |
| **Sicherungen & Import** | Unter **Optionen → Import & Export**: ZIP-Sicherungen, Excel-Import/-Export und MeeriPro-Übernahme aus `.backup`, `.back3up`, direkten MeeriPro-Datenbanken oder ZIP. Vor Programmupdates erstellt MeeriDEX automatisch eine ZIP- und eine Excel-Sicherung. |
| **Visitenkarten** | Karten mit Name, Geburtsdatum, Rasse/Farbe, Geschlecht und Chipnummer; Fotoauswahl oder Pixel-Meeri, vergrößerbare Vorschau und passende Rückseiten für Wurfnotizen auf A4. |
| **Pixel-Meeris & kleine Extras** | Eigene Pixel-Meeris mit freien Farben in der Windows-Werkstatt für Glatthaar und Rosette gestalten. Passende Rassen- und Farbbilder, bis zu vier eigene Meeris mit Namen im Kopfbereich, pixelige „So geht’s“-Sprechblasen und eine abschaltbare Kötelparty. |

**Eigene Tiere gehören unter „Meine Meeris“.** „Tiere für den Stammbaum“ ist für Vorfahren und andere Tiere außerhalb deines aktuellen Bestands gedacht. [Mehr zur Familie und zum Stammbaum](docs/Handbuch.md#eigene-tiere-und-stammbaum-richtig-anlegen)

<details>
<summary><strong>Farben, Gene und das WurfOrakel – was die Angaben bedeuten</strong></summary>

Rassen- und Farbvorlagen sind Hilfen zur Eingabe, kein Nachweis der individuellen Gene eines Tiers. Eigene Angaben und bekannte Trägergene sind möglich. Das WurfOrakel berechnet mögliche Genpaare aus den gespeicherten Angaben; Unbekanntes führt zu Spannen. Nicht alle genetischen Faktoren werden berechnet. Das Ergebnis bestätigt weder eine vollständige Gesamtfarbe noch die gesundheitliche Eignung einer Verpaarung. Die Krankenstation dokumentiert Angaben und stellt keine Diagnose.

Pixelbilder sind passende Illustrationen und keine exakt rekonstruierten Tierfotos. Je nach Zuordnung können ähnliche Farben ein Gruppenbild derselben Rasse verwenden.

</details>

<details>
<summary><strong>Eine kleine Gurkenpause: die Kötelparty</strong></summary>

Jedes angezeigte Pixel-Meeri hat seinen eigenen Zufallstimer von 12 bis höchstens 90 Sekunden. Kleine Kötel hüpfen über die Oberfläche, rollen und bleiben unten liegen. Greif sie mit der linken Maustaste und zieh sie in den Pixel-Mülleimer unten rechts – flupp!

Unter **Optionen → Kötelparty** ein-/ausschalten und Platz für **1–200 Kötel** einstellen (Standard: 50). Beim Ansichtswechsel wird aufgeräumt; ist die Grenze voll, räumt der nächste neue Kötel ebenfalls auf. Die Spielerei verändert keine Tierdaten.

</details>

[Ausführliches Handbuch: A4/PDF, Würfe, Abgabe, Zuchtlogo, RFID/TASSO und Import](docs/Handbuch.md)

### MeeriDex Companion · Bei deinen Meeris auf Android

| Unterwegs | Das kannst du machen |
| --- | --- |
| **Tierliste & Profile** | Meeris mit Pixelbild, Name und Geschlecht finden; suchen, filtern und Favoriten markieren. Neue Tiere mit Stammdaten, RFID, Eltern, Rasse, Farbe und Codes anlegen. |
| **Kamera & Fotos** | Mit der Handykamera direkt zum Profil fotografieren oder bestehende Bilder auswählen. Mehrere Fotos pro Tier verwalten; Ausschnitt, Zoom, Drehen und Spiegeln im Fotoeditor anpassen. |
| **Preise & Auszeichnungen** | Veranstaltungen mit Ort, Datum und Fotos festhalten; Hauptklasse, Rassestandard, Sonderpreise, Unterklasse und Platzierung auswählen oder eigene Angaben eintragen. Einträge bearbeiten und nach Bestätigung löschen. |
| **Schnell wiegen** | Direkt aus der Liste oder im Profil eine Messung eintragen und den kleinen Gewichtsverlauf ansehen. |
| **Familie, Würfe & Erinnerungen** | Eltern und Großeltern im mobilen Stammbaum öffnen, Familienprofile ansehen, Würfe erfassen und Merkzettel pflegen. |
| **Züchterprofil & Vorgaben** | Das übertragene PC-Züchterprofil ansehen und Zuchtname sowie Geburtsort für neue Tiere vorbelegen. |
| **Adressbuch & Vorschläge** | Züchterkontakte unterwegs pflegen, im Tierprofil auswählen und per WLAN mit dem PC abgleichen. Wiederkehrende Eingaben direkt aus Vorschlägen übernehmen. |
| **Finanzen** | Kosten und frei benennbare Einnahmen unterwegs erfassen, bearbeiten oder löschen und mit MeeriDEX am PC abgleichen. |
| **Verpaarungen & Zuchtgruppen** | Käfige, Zeiträume und Gruppenzuordnungen mobil bearbeiten; Würfe direkt erfassen, beendete Verpaarungen archivieren und Gruppen nach Bestätigung löschen. Mehrere Zuchtgruppen pro Tier und beidseitiger Sync. |
| **Krankenstation** | Befunde, Beobachtungen und Behandlungen anlegen, bearbeiten oder nach Bestätigung entfernen. Verlaufssuche, Statusfilter, Familienansicht und WLAN-Abgleich mit Windows. |
| **Menü, WLAN & Updates** | Hauptbereiche wie am PC, Werkzeuge unter Optionen. Lokal arbeiten, später mit dem PC abgleichen und neue APK-Versionen über die App laden. |

**Die beiden ergänzen sich:** Größere grafische Stammbäume, PDF-Ausgabe und das vollständige WurfOrakel gehören zum Desktop. Verpaarungen und Zuchtgruppen bearbeitest du nun auf beiden Geräten. Krankenverläufe lassen sich unterwegs anlegen, bearbeiten und entfernen; bestehende Abgabedaten lassen sich nachlesen. Kontakte der übernehmenden Person können in Companion bearbeitet werden. Das vollständige Züchterprofil wird am PC gepflegt. Companion ist derzeit für Android erhältlich; eine iPhone-Version gibt es nicht.

<details>
<summary><strong>Android installieren oder aktualisieren?</strong></summary>

Die APK wird direkt von GitHub installiert. Je nach Android-Gerät muss die verwendete Downloadquelle dafür freigegeben werden. Warte eine angebotene Sicherheitsprüfung ab. Eine Quellenfreigabe und eine konkrete Schadsoftware-Erkennung sind unterschiedliche Meldungen; bei einer konkreten Erkennung Installation abbrechen und den genauen Text melden.

[Alle Installationsschritte und Warnmeldungen erklärt](docs/Handbuch.md#android-installieren--schritt-für-schritt)

Für Updates die neue APK über die vorhandene App installieren. **Nicht vorher deinstallieren oder App-Daten löschen.** Companion bis einschließlich 2.0.16 kann diese über 256 MiB große APK nicht über den Updater laden oder erkennen. Die aktuelle APK deshalb einmalig direkt von GitHub laden und über die vorhandene App installieren.

</details>

## PC & Handy zusammenbringen

**Im selben privaten WLAN, ohne Cloud-Konto für deine Tierkartei.** Companion 2.0.18 benötigt Windows ab 2.0.25 für den WLAN-Abgleich. Für frei erfasste Einnahmen bitte Windows ab 2.0.14 und Companion ab 2.0.10 verwenden. Ein PC am LAN-Kabel im selben Heimnetz funktioniert ebenfalls.

1. Am PC **Sync** öffnen und das Fenster offen lassen.
2. In Companion das Menü öffnen, **Mit PC synchronisieren** wählen und bei der ersten Verbindung den PC-QR-Code scannen.
3. Die Handy-Anfrage und gegebenenfalls die angebotene lokale Netzwerkfreigabe am PC bestätigen.
4. Rückfragen zu Konflikten prüfen und beide Abschlussmeldungen abwarten.

Tierprofile, Fotos, Verpaarungen und Zuchtgruppen werden in beide Richtungen übertragen. Das Züchterprofil kommt vom PC zur App. Vor dem Speichern eines Abgleichs legt der PC ZIP- und Excel-Sicherungen an. Eine zusätzliche Kopie auf einem anderen Datenträger bleibt sinnvoll.

[Ausführliche Sync-Anleitung & Verbindungsprobleme](docs/Handbuch.md#pc-und-app-synchronisieren)

## Wenn mal ein Meeri quer sitzt

| Du brauchst Hilfe bei … | Hier geht’s weiter |
| --- | --- |
| Windows-Start, .NET oder SmartScreen | [Windows installieren](docs/Handbuch.md#desktop-installieren-und-aktualisieren) · [.NET-Hilfe](docs/Handbuch.md#net-framework-kostenlos-nachinstallieren) · [PC-Probleme](docs/Handbuch.md#probleme-am-pc) |
| APK-Installation oder Android-Warnung | [Schritt für Schritt](docs/Handbuch.md#android-installieren--schritt-für-schritt) · [App-Probleme](docs/Handbuch.md#probleme-in-der-app) |
| Fehlenden Tieren/Bildern nach einem Umzug | Über **Datenordner öffnen** die bisherige Ablage mit `meeridex.sqlite` und `Profil` prüfen. [Daten aufbewahren](docs/Handbuch.md#desktop-installieren-und-aktualisieren) |
| Verbindung zwischen PC und Handy | [WLAN-Sync prüfen](docs/Handbuch.md#pc-und-app-synchronisieren) |
| Einem anderen Fehler | [Problem melden](https://github.com/Coupe5E/MerriDex/issues) – Version, System, Schritte und genauen Fehlertext angeben. |

Bitte keine Tierkarteien, Kontaktdaten, Lizenzschlüssel oder QR-/Kopplungscodes öffentlich posten. [Was bei einer Fehlermeldung hilft](docs/Handbuch.md#problem-melden)

## Lizenz & ein Gürkchen für die Entwicklung

**MeeriDEX für Windows** benötigt eine personalisierte Lizenz mit Vorname, Nachname und Zuchtname. Eine Lizenz kann auf zwei PCs gleichzeitig genutzt werden. Es gibt manuell vergebene Dauerlizenzen und 15-Tage-Testlizenzen. Die erste Aktivierung erfolgt online; spätestens alle 30 Tage ist eine erneute Prüfung nötig, bei Tests höchstens bis zum Testende. Der Lizenzdienst erhält keine Tierprofile oder Tierfotos. **Companion bleibt kostenlos.**

Ohne gültige Bestätigung können vorhandene Daten ausdrücklich im Lesemodus geöffnet und als ZIP/Excel exportiert werden. Speichern, Import und Sync benötigen am PC eine gültige Lizenz.

Du möchtest ein Gürkchen dalassen? [Freiwillig über PayPal unterstützen](https://paypal.me/SaschaGau). Der Knopf **Gürkchen spendieren** ist auch in beiden Anwendungen zu finden.

---

MeeriDEX und Companion sind **Closed Source**. Dieses öffentliche Repository ist für Downloads, Hilfen und Updates bestimmt. Die eigenen Programmquellen bleiben privat. Copyright © 2026 Coupe5E; alle Rechte vorbehalten. Siehe `LIZENZ.txt` im jeweiligen Release. [Hinweise zur Pixelschrift](docs/assets/PixelifySans-OFL.txt)

Die ältere Schreibweise in der GitHub-Adresse bleibt wegen der Update-Kompatibilität erhalten.

*Stand: 10.12.2026 · Windows 2.0.25 · Companion 2.0.18 · [Alle Releases](https://github.com/Coupe5E/MerriDex/releases)*
