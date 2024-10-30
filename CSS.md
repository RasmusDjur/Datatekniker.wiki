# Grundlæggende CSS-syntaks
CSS bruges til at style HTML-elementer og består typisk af en selector, en property, og en value. 
Syntaksen ser således ud: 
```css
selector {
  property: value;
} 
```

Eksempel:
```css
p {
  color: blue;
}
```

Her bliver alle ```<p>```-elementer farvet blå.

# Properties & Values
**Hvad er en Property?**
En **property** (egenskab) er en bestemt styling-attribut, som du kan anvende på et HTML-element for at ændre udseendet eller layoutet. Properties er CSS-sprogets byggesten og definerer, hvad der skal ændres eller styles.

**Hvad er en Value?**
En **value** (værdi) er den specifikke indstilling, som du anvender på en property. Den fortæller browseren præcis, hvordan property'en skal anvendes. Values kan være farver, tal, længder, procentdele eller andre specifikke værdier, afhængigt af hvilken property de er knyttet til.

**Tekst og Skrifttype**
- ```color```: Sætter farven på teksten (f.eks. ```green, #ffffff, rgb(255,250,0).```
- ```font-size```: Definerer størrelsen på skrifttypen (f.eks. ```16px, 1em```).
- ```font-family```: Vælger skrifttypen (f.eks. ```Arial, sans-serif```).
- ```font-weight```: Sætter tykkelsen på skrifttypen (f.eks. ```bold, normal, lighter```, eller tal som ```400, 700```).
- ```font-style```: Angiver skrå tekst (f.eks. ```italic, normal```).
- ```text-align```: Justerer teksten inden for et element (f.eks. ```left, center, right```).
- ```text-decoration```: Tilføjer linjer som understregning (```underline```), overstregning (```line-through```), eller fjernet linje (```none```).
- ```line-height```: Definerer højden af tekstlinjen, ofte brugt til at justere afstand mellem linjer.
- ```letter-spacing```: Bestemmer afstanden mellem bogstaver (f.eks. ```1px, 0.05em```).
- ```word-spacing```: Bestemmer afstanden mellem ord (f.eks. ```2px, 0.2em```).

**Farve og Baggrund**
- ```background-color```: Indstiller baggrundsfarven på et element (f.eks. ```lightblue, #f0f0f0, rgba(255,255,255,0.8)```).
- ```background-image```: Tilføjer et baggrundsbillede (f.eks. ```url('billede.jpg')```).
- ```background-repeat```: Angiver, om baggrundsbilledet skal gentages (```repeat, no-repeat```).
- ```background-size```: Definerer størrelsen på baggrundsbilledet (```cover, contain```, specifikke værdier som ```100px```).
- ```background-position```: Justerer placeringen af baggrundsbilledet (f.eks. ```center, top left```).
- ```opacity```: Indstiller gennemsigtigheden af elementet (```0``` for helt gennemsigtig, ```1``` for helt uigennemsigtig).

**Kant og Ramme (Border)**
- ```border```: En kort form for at definere alle border-egenskaber på én gang (```border: 1px solid black;```).
- ```border-width```: Sætter bredden af kanten (f.eks. ```1px, 2px, 5px```).
- ```border-style```: Definerer kantens stil (f.eks. ```solid, dashed, dotted```).
- ```border-color```: Angiver kantens farve (f.eks. ```black, #cccccc, rgb(200, 100, 50)```).
- ```border-radius```: Skaber afrundede hjørner (f.eks. ```5px, 50%``` for cirkelform).

**Layout og Boksmodel**
- ```margin```: Tilføjer afstand uden for elementet. Kan specificeres individuelt som ```margin-top```, ```margin-right```, ```margin-bottom```, ```margin-left```.
- ```padding```: Tilføjer afstand inde i elementet. Kan også specificeres som ```padding-top```, ```padding-right```, osv.
- ```width```: Definerer bredden på et element (f.eks. ```100px, 50%, auto```).
- ```height```: Definerer højden på et element (f.eks. ```200px, 75%, auto```).
- ```max-width og max-height```: Sætter maksimal bredde og højde på et element (f.eks. ```500px, 100vh```).
- ```min-width og min-height```: Sætter minimal bredde og højde på et element (f.eks. ```150px, 30vh```).
- ```box-sizing```: Bestemmer, hvordan bredde og højde beregnes (f.eks. ```content-box``` eller ```border-box```).

**Positionering og Justering**
- ```position```: Bestemmer positionstypen (```static, relative, absolute, fixed, sticky```).
- ```top, right, bottom, left```: Bruges sammen med ```position``` til at placere elementet i forhold til forælder eller viewport.
- ```display```: Bestemmer, hvordan elementet skal vises (```block, inline, flex, grid, none```).
- ```float```: Bruges til at flyde et element til venstre eller højre (```left, right```).
- ```clear```: Bestemmer, hvilke floats et element ikke må placeres ved siden af (```left, right, both```).
- ```z-index```: Styrer lagrækkefølgen for overlappende elementer (højere værdi vises øverst).

**Fleksibelt Layout (Flexbox)**
- ```display: flex```: Angiver, at elementet skal bruge flexbox-layout.
- ```flex-direction```: Bestemmer, hvordan flex-elementerne placeres (```row, column```).
- ```justify-content```: Justerer placeringen af flex-elementer på hovedaksen (```flex-start, center, space-between```).
- ```align-items```: Justerer flex-elementerne på tværaksen (```flex-start, center, stretch```).
- ```flex-wrap```: Tillader, at flex-elementer bryder linjen (```wrap, nowrap```).

**Gitterlayout (Grid)**
- ```display```: grid: Angiver, at elementet skal bruge grid-layout.
- ```grid-template-columns```: Definerer kolonneopsætningen i gitteret (f.eks. ```1fr 2fr```).
- ```grid-template-rows```: Definerer rækkeopsætningen i gitteret (f.eks. ```100px 200px```).
- ```gap```: Angiver afstand mellem grid-elementer.
- ```justify-items og align-items```: Justerer placeringen af elementer i grid-cellerne.

**Transformation og Animation**
- ```transform```: Anvender transformationer som rotation eller skalering (f.eks. ```rotate(45deg), scale(1.5)```).
- ```transition```: Giver mulighed for jævne overgange af properties (f.eks. ```transition: all 0.3s ease```).
- ```animation```: Tilføjer animationer til elementet.
- ```animation-name``` & ```animation-duration```: Specificerer animationens navn og varighed.

**Interaktivitet og Pseudo-klasser**
- ```:hover```: Angiver style, når musen holdes over elementet.
- ```:focus```: Style for elementer, når de er i fokus (bruges ofte til inputfelter).
- ```:active```: Style for elementer, når de klikkes på.
- ```:nth-child(n)```: Vælger element baseret på dets position blandt søskende (f.eks. ```:nth-child(2)```).

**Andet**
- ```overflow```: Bestemmer, hvordan indhold, der går ud over elementets kant, håndteres (```visible, hidden, scroll, auto```).
- ```cursor```: Bestemmer musemarkørens udseende, når den er over elementet (```pointer, default, text```).
- ```visibility```: Skjuler eller viser et element uden at ændre layoutet (```visible, hidden```).

# Selector
**Hvad er en Selector?**
En **selector** er den del af CSS-koden, der bruges til at vælge (eller "pege på") specifikke HTML-elementer, som du ønsker at style. Selectors er afgørende i CSS, fordi de definerer, hvilke elementer en bestemt stylingregel skal anvendes på. De kan være meget præcise og målrette enkeltelementer, grupper af elementer, eller elementer med bestemte attributter, klasser, eller positioner.

**Element**: Stiler specifikke HTML-elementer, f.eks. ```p```, ```h1```, ```div```.
```css
h1 {
  color: red;
}
```
**Class**: Markeres med et punktum ```.``` og bruges til at style elementer med en bestemt klasse.
```css
.minKlasse {
  font-size: 20px;
}
```
HTML:
```html
<p class="minKlasse"></p>
```  
**ID**: Markeres med et hashtag ```#``` og bruges til at style et specifikt element med et unikt ID.
```css
#mitID{
  background-color: yellow;
}
```
HTML:
```html
<div id="mitID">Dette er en div med ID.</div>
``` 
**Universel**(```*```): Gælder for alle elementer på siden.
```css
*{
  margin: 0;
  padding: 0;
}
```
**Gruppér**: For at anvende den samme stil på flere elementer kan man gruppere med komma.
```css
h1, h2, h3 {
  color: navy;
}
```
Her får alle ```<h1>```,```<h2>```og```<h3>```-elementer farven navy.

**Afkom**(```element element```: Vælger elementer, der er afkom af et andet element.
```css
div p {
  color: blue;
}
```
Her vil alle ```<p>```-elementer inde i et ```div```-element blive blå.

**Nabo**(```element1 + element2```): Vælger et element, der kommer direkte efter et bestemt element.
```css
h1 + p {
  color: green;
}
``` 
Her vil kun ```<p>```-elementet, som følger efter et ```<h1>```, blive grøn.

**Generel** (```element1 ~ element2```): Vælger alle elementer, der er søskende til et andet element, men ikke nødvendigvis direkte efter.
```css
h1 ~ p {
  color: purple;
}
```
Her vil alle ```<p>```-elementer, som er søskende til et ```<h1>```, blive lilla.
## Pseudo-klasser
**```:hover```**: Anvendes, når en bruger holder musen over et element.
```css
a:hover {
  color: red;
}
```
Her vil links (```<a>```) blive røde, når man holder musen over dem.

**```:not(selector)```**: Vælger alle elementer, der ikke matcher en bestemt selector.
```css
div:not(.undtagelse) {
  background-color: yellow;
}
```

**```:first-child``` & ```:last-child```**: Vælger det første og sidste barn af et element.
```css
p:first-child {
  font-weight: bold;
}
```
Her bliver det første ```<p>```-element inde i dets forælder markeret med fed skrift.

**```:nth-child(n)```**: Vælger elementer baseret på deres position blandt søskende.
```css
li:nth-child(2) {
  color: orange;
}
```
Her bliver det andet ```<li>```-element orange.

## Pseudo-elementer
**```::before``` & ```::after```**: Anvendes til at tilføje indhold før eller efter et element.
```css
h2::before {
  content: "🌟";
}  
```
Her tilføjes en stjerne-emoji før hvert ```<h2>```-element.

**```::first-line``` & ```::first-letter```**: Formaterer første linje eller første bogstav af et element.
```css
p::first-line {
  font-style: italic;
}
```
Her bliver den første linje i et ```<p>```-element kursiv.

## Attributvælgere
**```[attribut]```**: Vælger elementer, der har en bestemt attribut.
```css
input[type="text"] {
  background-color: red;
}
```
Her får alle ```<input>```-felter med ```type="text"``` en rød baggrund.

**```[attribut^="værdi"]```**: Vælger elementer, hvis attributværdi starter med en bestemt streng.
```css
a[href^="https"] {
  color: green;
}
```
Her bliver alle link, der starter med ```https```, grønne.

**```[attribut$="værdi"]```**: Vælger elementer, hvis attributværdi slutter med en bestemt string.
```css
img[scr$=".jpg"] {
  border: 2 px solid black;
}
```
Her får alle billeder med ```.jpeg``` i deres ```src``` en sort kant.

**```[attribut*="værdi"]```**: Vælger elementer, hvis attributværdi indholder en bestemt string.
```css
a[href*="example"] {
  color: purple;
}
```
Her bliver alle links, der inholder ```example``` i deres URL, lilla.