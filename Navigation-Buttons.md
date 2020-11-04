### Was sind NavigationButtons?
NavigationButtons sind Elemente, welche die Navigation durch das Level ermöglichen. 

#  Regular NavigationButtons
## Level-Back&Forward-Button

![](https://user-images.githubusercontent.com/18196954/98126782-4080dc00-1eb6-11eb-84ca-a20e96de7518.gif)

[SVG-Paket](https://myshare.uos.de/library/74956b20-76c5-47be-acbe-56b2365be211/yUOShi/05%20Design/06_Guidelines/Workspace/SVGs/Navigation-Buttons/Level-Back%26Forward-Button)

Die Position der Level-Back&Forward-Buttons passt sich an dem WindowType an. Sie ist bei Inputs und Aufgaben identisch, jedoch anders bei Aufgaben des Quests.

Knopfhintergrund-Normalzustand
```CSS
/* Layout Properties */
width: 241px;
height: 47px;

/* UI Properties */
background: #F6F6F5 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

Knopfhintergrund-Hoverzustand
```CSS
/* Layout Properties */
width: 241px;
height: 47px;

/* UI Properties */
background: #6A96E2 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

Der Pfeil bewegt sich bei Hover in die jeweilige Richtung (SVG des Pfeils im SVG-Paket). Sonst ist der Pfeil zentriert.

Pfeil
```CSS
/* Layout Properties */
width: 40px;
height: 20px;

/* UI Properties */
background: #000000 0% 0% no-repeat padding-box;
opacity: 1;
```

***


## Input-Back&Forward-Button

![](https://user-images.githubusercontent.com/18196954/98126781-3fe84580-1eb6-11eb-9250-015eba6d849e.gif)

[SVG-Paket](https://myshare.uos.de/library/74956b20-76c5-47be-acbe-56b2365be211/yUOShi/05%20Design/06_Guidelines/Workspace/SVGs/Navigation-Buttons/Input-Back%26Forward-Button)

Knopfhintergrund-Normalzustand
```CSS
/* Layout Properties */
width: 78px;
height: 34px;

/* UI Properties */
background: #F6F6F5 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 44px;
opacity: 1;
```

Knopfhintergrund-Hoverzustand
```CSS
/* Layout Properties */
width: 78px;
height: 34px;

/* UI Properties */
background: #6A96E2 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 44px;
opacity: 1;
```

Der Seiten-Pfeil bewegt sich bei Hover in die jeweilige Richtung (SVG des Pfeils im SVG-Paket). Sonst ist der Seiten-Pfeil zentriert.

Seiten-Pfeil
```CSS
width: 12px;
height: 12px;

/* UI Properties */
background: #000000 0% 0% no-repeat padding-box;
opacity: 1;
```

***

## EvaluateButton

![](https://user-images.githubusercontent.com/18196954/98126774-3e1e8200-1eb6-11eb-84d7-cf4a5f4a35d7.gif)

[SVG-Paket](https://myshare.uos.de/library/74956b20-76c5-47be-acbe-56b2365be211/yUOShi/05%20Design/06_Guidelines/Workspace/SVGs/Navigation-Buttons/EvaluateButton)

Der EvaluateButton besitzt mehrer Zustände und teilt sich sogar in zwei verschiedene Buttons auf. 

**Zunächst die Formate der Schriftzüge auf den Buttonabschnitten (sind immer zentriert):**

"Auswerten"
```CSS
/* UI Properties */
text-align: left;
font: normal normal 900 28px/34px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
``` 

"Nochmal versuchen"
```CSS
/* UI Properties */
text-align: left;
font: normal normal 900 18px/22px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

"Lösung anzeigen"
```CSS
/* UI Properties */
text-align: left;
font: normal normal 900 18px/22px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```  

"Lösung angezeigt, Task ist beendet."
```CSS
/* UI Properties */
text-align: left;
font: normal normal 900 18px/22px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```  

**Die Formate der Button-Phasen:**

Knopfhintergrund-Normalzustand
```CSS
/* Layout Properties */
width: 600px;
height: 47px;

/* UI Properties */
background: #F6F6F5 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

Knopfhintergrund-Hoverzustand
```CSS
/* Layout Properties */
width: 600px;
height: 47px;

/* UI Properties */
background: #6A96E20% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

Knopfhintergrund-Klein-Normalzustand
```CSS
/* Layout Properties */
width: 280px;
height: 47px;

/* UI Properties */
background: #F6F6F5 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

Knopfhintergrund-Klein-Hoverzustand
```CSS
/* Layout Properties */
width: 280px;
height: 47px;

/* UI Properties */
background: #6A96E2 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

**Formate der Icons:**

Auswerten-Icon
```CSS
width: 28px;
height: 28px;

/* UI Properties */
background: #FFFFFF 0% 0% no-repeat padding-box;
opacity: 1;
```

Retry-Icon
```CSS
width: 28px;
height: 28px;

/* UI Properties */
background: #FFFFFF 0% 0% no-repeat padding-box;
opacity: 1;
```

LösungAnzeigen-Icon
```CSS
width: 28px;
height: 28px;

/* UI Properties */
background: #FFFFFF 0% 0% no-repeat padding-box;
opacity: 1;
```

***

## OverviewButton

![](https://user-images.githubusercontent.com/18196954/98126770-3d85eb80-1eb6-11eb-8901-d5f81eb04feb.gif)

[SVG-Paket](https://myshare.uos.de/library/74956b20-76c5-47be-acbe-56b2365be211/yUOShi/05%20Design/06_Guidelines/Workspace/SVGs/Navigation-Buttons/OverviewButton)

"Übersicht"
```CSS
/* UI Properties */
text-align: left;
font: normal normal 900 28px/34px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

Knopfhintergrund-Normalzustand
```CSS
/* Layout Properties */
width: 339px;
height: 47px;

/* UI Properties */
background: #F6F6F5 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

Knopfhintergrund-Hoverzustand
```CSS
/* Layout Properties */
width: 339px;
height: 47px;

/* UI Properties */
background: #6A96E2 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

Icon

```CSS
/* Layout Properties */
width: 28px;
height: 18px;

/* UI Properties */
background: #FFFFFF 0% 0% no-repeat padding-box;
opacity: 1;
```

***

## CompleteButton

![](https://user-images.githubusercontent.com/18196954/98126762-3bbc2800-1eb6-11eb-99e4-28f8a58c3557.gif)

[SVG-Paket](https://myshare.uos.de/library/74956b20-76c5-47be-acbe-56b2365be211/yUOShi/05%20Design/06_Guidelines/Workspace/SVGs/Navigation-Buttons/CompleteButton)

"Level beenden"
```CSS
/* UI Properties */
text-align: left;
font: normal normal 900 28px/34px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

Knopfhintergrund-Normalzustand
```CSS
/* Layout Properties */
width: 241px;
height: 47px;

/* UI Properties */
background: #F6F6F5 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

Knopfhintergrund-Hoverzustand
```CSS
/* Layout Properties */
width: 241px;
height: 47px;

/* UI Properties */
background: #6A96E2 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 12px;
opacity: 1;
```

Icon

```CSS
/* Layout Properties */
width: 21px;
height: 28px;

/* UI Properties */
background: #FFFFFF 0% 0% no-repeat padding-box;
opacity: 1;
```

***

#  Special NavigationButtons

## Interactive-Input-Button
