### Was sind WindowTypes?
WindowTypes sind die Arten der Bearbeitungsfenster bei **Inputs**, **Aufgaben** und bei der **Quest**.

# RegularWindowTypes
## InputWindow
![InputWindow](https://user-images.githubusercontent.com/18196954/97693677-cdd0c480-1aa1-11eb-8a57-a24f0da90094.png)

**Elemente des InputWindow:**
- Rahmen 
- Überschrift 
- Zwei Textfelder
- Seiteninfo
- Seitentrenner
- Zwei [Quick-Access-Buttons](https://github.com/juliandierker/yUOShi/wiki/Quick-Access-Buttons) (NotesButton und ArchiveButton)
- Zwei [Navigation Buttons](https://github.com/juliandierker/yUOShi/wiki/Navigation-Buttons) (Input-Back&Forward-Button)


**Animationen:**

Inhalte sollen wie Seiten eines Buches umgeblättert werden können.

**Rahmen:**

[SVG](https://myshare.uos.de/lib/74956b20-76c5-47be-acbe-56b2365be211/file/05%20Design/06_Guidelines/Workspace/SVGs/Window-Types/InputWindow/InputWindow.svg)
```CSS
/* Layout Properties */
top: 114px;
left: 239px;
width: 1200px;
height: 736px;
```

**Überschrift:**
```CSS
/* Layout Properties */
top: 144px;
left: 280px;
width: 240px;
height: 34px;
/* UI Properties */
text-align: left;
font: normal normal 900 28px/34px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

**Zwei Textfelder:**

TextfeldLinks:
```CSS
/* Layout Properties */
top: 222px;
left: 280px;
width: 502px;
height: 514px;
/* UI Properties */
text-align: left;
font: normal normal normal 18px/22px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

TextfeldRechts:
```CSS
/* Layout Properties */
top: 222px;
left: 896px;
width: 502px;
height: 514px;
/* UI Properties */
text-align: left;
font: normal normal normal 18px/22px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

**Seiteninfo:**
```CSS
/* Layout Properties */
top: 778px;
left: 792px;
width: 94px;
height: 22px;
/* UI Properties */
text-align: left;
font: italic normal normal 18px/22px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

**Seitentrenner:**

[SVG](https://myshare.uos.de/lib/74956b20-76c5-47be-acbe-56b2365be211/file/05%20Design/06_Guidelines/Workspace/SVGs/Window-Types/InputWindow/Seitentrenner.svg)

```CSS
/* Layout Properties */
top: 270px;
left: 837px;
width: 4px;
height: 425px;
```

**Zwei Quick-Access-Buttons (NotesButton und ArchiveButton):**

Siehe Dokumentation von [NotesButton und ArchiveButton](https://github.com/juliandierker/yUOShi/wiki/Quick-Access-Buttons)


**Zwei Navigation Buttons (Input-Back&Forward-Button):**

Siehe Dokumentation von [Input-Back&Forward-Button](https://github.com/juliandierker/yUOShi/wiki/Navigation-Buttons)

***

## AufgabenWindows

![](https://user-images.githubusercontent.com/18196954/97974956-a4c57200-1dc8-11eb-85f7-00a64efa12e0.png)

**Typen der AufgabenWindows:**
1. MC-Aufgabe
2. D&D-Aufgabe
3. MEMO-Aufgabe

**Elemente der AufgabenWindows:**
- HeaderHintergrund
- AufgabenHintergrund
- Überschrift 
- _Aufgabenspezifische Elemente_
- Zwei [Quick-Access-Buttons](https://github.com/juliandierker/yUOShi/wiki/Quick-Access-Buttons) (NotesButton und HelpButton)

**HeaderHintergrund:**

[SVG](https://myshare.uos.de/lib/74956b20-76c5-47be-acbe-56b2365be211/file/05%20Design/06_Guidelines/Workspace/SVGs/Window-Types/AufgabenWindow/HeaderHintergrund.svg)

```CSS
/* Layout Properties */
top: 114px;
left: 239px;
width: 1200px;
height: 94px;
```

**AufgabenHintergrund:**

Bei MC-Aufgabe und MEMO-Aufgabe:

[SVG](https://myshare.uos.de/lib/74956b20-76c5-47be-acbe-56b2365be211/file/05%20Design/06_Guidelines/Workspace/SVGs/Window-Types/AufgabenWindow/AufgabenHintergrund.svg)

```CSS
/* Layout Properties */
top: 230px;
left: 239px;
width: 1200px;
height: 620px;
```

Bei D&D-Aufgabe:

Links:

```CSS
/* Layout Properties */
top: 230px;
left: 239px;
width: 555px;
height: 620px;

/* UI Properties */
background: #F6F6F5 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 44px;
opacity: 1;
```

Rechts:

```CSS
/* Layout Properties */
top: 230px;
left: 884px;
width: 555px;
height: 620px;

/* UI Properties */
background: #F6F6F5 0% 0% no-repeat padding-box;
box-shadow: 0px 1px 2px #00000029;
border-radius: 44px;
opacity: 1;
```

**Überschrift:**

```CSS
/* Layout Properties */
top: 144px;
left: 280px;
width: 240px;
height: 34px;

/* UI Properties */
text-align: left;
font: normal normal 900 28px/34px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

**Aufgabenspezifische Elemente:**

**1. MC-Aufgabe:**

Fragestellung:
```CSS
/* Layout Properties */
top: 270px;
left: 280px;
width: 323px;
height: 29px;

/* UI Properties */
text-align: left;
font: normal normal bold 24px/29px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

Antwortmöglichkeiten:

_Checkbox_
```CSS
/* UI Properties */
border: 2px solid #000000;
opacity: 1;
```

_Checkbox-Text_
```CSS
/* UI Properties */
text-align: left;
font: normal normal normal 20px/24px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

**2. D&D-Aufgabe:**

D&D-Box-Überschrift:

_LinkeBox_

```CSS
/* Layout Properties */
top: 244px;
left: 280px;
width: 134px;
height: 34px;
/* UI Properties */
text-align: left;
font: normal normal 900 28px/34px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

_RechteBox_
```CSS
/* Layout Properties */
top: 244px;
left: 925px;
width: 140px;
height: 34px;
/* UI Properties */
text-align: left;
font: normal normal 900 28px/34px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

D&D-Schiebe-Elemente:

_Text_
```CSS
/* UI Properties */
text-align: left;
font: normal normal bold 16px/19px Lato;
letter-spacing: 0px;
color: #FFFFFF;
opacity: 1;
```

_Schiebe-Element-Hintergrund_
```CSS
/* UI Properties */
background: #6A96E2 0% 0% no-repeat padding-box;
box-shadow: 0px 2px 4px #00000029;
border-radius: 22px;
opacity: 1;
```
_Es sind keine Layout Properties angegeben, da die Größe der Schiebe-Elemente variieren kann._

Hier jedoch die Layout Properties des ersten Elements im Mockup:

![](https://user-images.githubusercontent.com/18196954/97983466-a34e7680-1dd5-11eb-95a9-76fffa80020a.png)

```CSS
/* Layout Properties */
top: 292px;
left: 261px;
width: 511px;
height: 81px;
```
**3. Memo-Aufgabe:**

Memory-Karte

[SVG](https://myshare.uos.de/lib/74956b20-76c5-47be-acbe-56b2365be211/file/05%20Design/06_Guidelines/Workspace/SVGs/Window-Types/AufgabenWindow/Memory-Karte.svg)

Layout Properties der ersten Karte im Mockup:
```CSS
/* Layout Properties */
top: 252px;
left: 275px;
width: 172px;
height: 172px;
```
**Zwei Quick-Access-Buttons (NotesButton und ArchiveButton):**

Siehe Dokumentation von [NotesButton und HelpButton](https://github.com/juliandierker/yUOShi/wiki/Quick-Access-Buttons)

***

## QuestWindows
![](https://user-images.githubusercontent.com/18196954/97983982-61720000-1dd6-11eb-80f4-28066cada2ab.png)![](https://user-images.githubusercontent.com/18196954/97983980-60d96980-1dd6-11eb-955e-6973d31150cd.png)![](https://user-images.githubusercontent.com/18196954/97983977-6040d300-1dd6-11eb-9b4d-6399da440ff7.png) ![](https://user-images.githubusercontent.com/18196954/97983973-5f0fa600-1dd6-11eb-8bde-f9d84e76fecf.png)

**Typen der QuestWindows:**
1. Übersicht
2. MC-Aufgabe_Quest
3. Text-Aufgabe_Quest_1
4. Text-Aufgabe_Quest_2

Die Quest hat eine Übersicht, von welcher der User sich Fallbeispiele zum bearbeiten aussuchen kann. Die MC-Aufgabe_Quest ist grundsätzlich genauso aufgebaut wie die MC-Aufgabe der AufgabenWindows. Text-Aufgabe_Quest_1 und Text-Aufgabe_Quest_2 sind im Aufbau identisch.

**Elemente der QuestWindows:**
- HeaderHintergrund
- QuestHintergrund
- Überschrift 
- _Aufgabenspezifische Elemente_
- Drei [Quick-Access-Buttons](https://github.com/juliandierker/yUOShi/wiki/Quick-Access-Buttons) (PupilButton, NotesButton und HelpButton)

**HeaderHintergrund:**

[SVG](https://myshare.uos.de/lib/74956b20-76c5-47be-acbe-56b2365be211/file/05%20Design/06_Guidelines/Workspace/SVGs/Window-Types/QuestWindow/QuestHeaderHintergrund.svg)
```CSS
/* Layout Properties */
top: 114px;
left: 239px;
width: 1200px;
height: 94px;
```

**QuestHintergrund:**

[SVG](https://myshare.uos.de/lib/74956b20-76c5-47be-acbe-56b2365be211/file/05%20Design/06_Guidelines/Workspace/SVGs/Window-Types/QuestWindow/QuestHintergrund.svg)
```CSS
/* Layout Properties */
top: 230px;
left: 239px;
width: 1200px;
height: 620px;
```

**Überschrift:**

```CSS
/* Layout Properties */
top: 144px;
left: 280px;
width: 240px;
height: 34px;

/* UI Properties */
text-align: left;
font: normal normal 900 28px/34px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```

**Aufgabenspezifische Elemente:**

**1. Übersicht:**

Übersichtstext
```CSS
/* Layout Properties */
top: 286px;
left: 280px;
width: 560px;
height: 508px;

/* UI Properties */
text-align: left;
font: normal normal normal 18px/22px Lato;
letter-spacing: 0px;
color: #FFFFFF;
```

Fallbeispiel-/Personenauswahl

[Dummy-SVG](https://myshare.uos.de/lib/74956b20-76c5-47be-acbe-56b2365be211/file/05%20Design/06_Guidelines/Workspace/SVGs/Window-Types/QuestWindow/Dummy-Fallbeispielperson.svg)

Text unter jeder Fallbeispielperson
```CSS
/* UI Properties */
text-align: left;
font: normal normal bold 18px/22px Lato;
letter-spacing: 0px;
color: #FFFFFF;
opacity: 1;
```

**2. MC-Aufgabe_Quest:**

Hier selber Aufbau wie bei der regulären MC-Aufgabe, mit der Änderung, dass Schrift und Checkboxen nun weiß sind.

**3. MC-Aufgabe_Quest + 4. Text-Aufgabe_Quest_2:**

Aufgabenstellung 
```CSS
/* Layout Properties */
top: 257px;
left: 279px;
width: 1121px;
height: 92px;

/* UI Properties */
text-align: left;
font: normal normal bold 24px/29px Lato;
letter-spacing: 0px;
color: #FFFFFF;
opacity: 1;
```
Antwort-Textbox

[SVG](https://myshare.uos.de/lib/74956b20-76c5-47be-acbe-56b2365be211/file/05%20Design/06_Guidelines/Workspace/SVGs/Window-Types/QuestWindow/Antwort-TextBox.svg)
```CSS
/* Layout Properties */
top: 359px;
left: 279px;
width: 1120px;
height: 451px;

/* UI Properties */
background: #FFFFFF 0% 0% no-repeat padding-box;
box-shadow: 0px 2px 4px #00000029;
border-radius: 12px;
opacity: 1;
```

AntwortText
```CSS
top: 380px;
left: 299px;
width: 1078px;
height: 557px;

/* UI Properties */
text-align: left;
font: normal normal normal 18px/22px Lato;
letter-spacing: 0px;
color: #000000;
opacity: 1;
```
***

# SpecialWindowTypes
## Maslow-Window

## S.M.A.R.T-Window