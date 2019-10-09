## fhg_rebootcontrol ##
Wenn währens eines scripts ein Neustart notwendig ist, das script danach aber "wissen" muss das der Rechner neugestartet wurde muss ein Flag in der 
Registry gestezt werden.
Diese Funktion übernimmt dies über einen Simplen Aufruf und erleichtert so die Lesbarkeit des OPSI-Scipts.

## **Call:**
`rebootcontrol(<counter>,<mode>)`

### **Counter:** 
    Kann die Zahl die als RebootCounter in die Registry eingetragen werden soll übernehmen oder den wert "auto" annehmen.\
    Nutzt man Auto, wird automatisch der aktuelle Wert aus der Registry gelesen (oder angelegt) und um 1 erhöht.\
    
    
### **Modes:**
Folgende Modi sind möglich:\
    write => Schreibt den Wert aus "counter" in die Registry oder zählt hoch\
    read => Liest den aktuellen Wert aus der Registry aus und gibt den Wert zurück\
    delete => Löscht den registry Eintrag aus der Registry