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

## TaskWindows

## QuestWindows

# SpecialWindowTypes
## Maslow-Window

## S.M.A.R.T-Window