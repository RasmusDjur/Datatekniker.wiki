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
### **Elementvælger**### : Stiler specifikke HTML-elementer, f.eks. ```p```, ```h1```, ```div```.
```css
h1 {
  color: red;
}
```
### **Classvælger**: Markeres med et punktum ```.``` og bruges til at style elementer med en bestemt klasse.
```css
.minKlasse {
  font-size: 20px;
}
```
HTML:
```html
<p class="minKlasse"></p>
```  
### **ID-vælger**: Markeres med et hashtag ```#``` og bruges til at style et specifikt element med et unikt ID.
```css
#mitID{
  background-color: yellow;
}
```
HTML:
```html
<div id="mitID">Dette er en div med ID.</div>
``` 
### **Universel-vælger**(```*```): Gælder for alle elementer på siden.
```css
*{
  margin: 0;
  padding: 0;
}
```

