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

## TaskWindows

## QuestWindows

# SpecialWindowTypes
## Maslow-Window

## S.M.A.R.T-Window