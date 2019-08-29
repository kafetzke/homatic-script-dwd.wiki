Dieses Homematic-Script ruft die öffentlich und frei zugänglichen Unwetterwarnungen vom Deutschen Wetterdienst im .json-Format ab und wertet diese aus. 

**Voraussetzungen**
1. Homematic benötigt CUxD zur Ausführung der API-Abfrage. Das Exec-Device muss im Script angepasst werden (siehe Doku im Script)
2. Die korrekte Region-ID lässt sich hier über die Suchfunktion eures Browsers heraussuchen: `https://www.dwd.de/DWD/warnungen/warnapp/json/warnings.json`. Die Region-ID muss im Script angepasst werden (siehe Doku im Script)
3. Die folgenden Variablen müssen in der CCU angelegt werden:
* Wetterwarnung_Aktiv (Boolean)
* Wetterwarnung_Text (Zeichenkette)
* Wetterwarnung_city (Zeichenkette)
* Wetterwarnung_regionName (Zeichenkette)
* Wetterwarnung_start (Zeichenkette)
* Wetterwarnung_end (Zeichenkette)
* Wetterwarnung_startDateTime (Zeichenkette)
* Wetterwarnung_endDateTime (Zeichenkette)
* Wetterwarnung_level (Zahl)
* Wetterwarnung_typ (Werteliste mit: unbekannt;Gewitter;Wind/Sturm/Orkan;Stark- und Dauerregen;Schneefall/Schneeverwehungen;Nebel;Frost;Glaette/Glatteis;Tauwetter;Hitzewarnungen;UV-Warnungen;Kuestenwarnungen;Binnenseewarnungen)
* Wetterwarnung_state (Zeichenkette)
* Wetterwarnung_description (Zeichenkette)
* Wetterwarnung_event (Zeichenkette)
* Wetterwarnung_headline (Zeichenkette)
* Wetterwarnung_instruction (Zeichenkette)
* Wetterwarnung_stateShort (Zeichenkette)
* Wetterwarnung_altitudeStart (Zeichenkette)
* Wetterwarnung_altitudeEnd (Zeichenkette)
