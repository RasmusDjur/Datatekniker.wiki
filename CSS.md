## Grundlæggende CSS-syntaks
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

## CSS-Selectors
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
Her vil alle ```<p>```-elementer inde i et ````div```-element blive blå.
<div></div>
**Nabo**(```element1 + element2```): Vælger et element, der kommer direkte efter et bestemt element.
```css
h1 + p {
  color: green;
}
``` 