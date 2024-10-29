# ELEMENTER

## Grundlæggende Struktur-Elementer
- ```<!DOCTYPE html>```: Deklarerer dokumenttypen.
- ```<html>```: Root elementet i et HTML-dokument. (Attributter: ```lang``` angiver sproget, fx ```lang="da"``` for dansk).
- ```<head>```: Indeholder metadata, links til stylesheets og andre ressourcer.
- ```<title>```: Definerer titlen, der vises i browsertabben.
- ```<body>```: Indeholder alt det synlige indhold på websiden.

## Tekstindholdselementer
- ```<h1> - <h6>```: Definerer forskellige niveauer af overskrifter.
- ```<p>```: Definerer et tekstafsnit.
- ```<blockquote>```: Angiver et citat fra en anden kilde.
- ```<ol>```: Opretter en ordnet liste.
- ```<ul>```: Opretter en uordnet liste.
- ```<li>```: Definerer et listepunkt i ```<ol>``` eller ```<ul>```.
- ```<hr>```: Skaber en horisontal linje til at adskille indhold.
- ```<pre>```: Bevarer mellemrum og linjeskift for præformateret tekst.
- ```<figure>``` og ```<figcaption>```: Bruges til billeder eller diagrammer med billedtekst.

## Inline Tekstelementer
- ```<b>```: Gør tekst fed, typisk uden semantisk betydning.
- ```<strong>```: Fremhæver tekst med fed skrift og semantisk betydning.
- ```<i>```: Skriver tekst i kursiv, typisk uden semantisk betydning.
- ```<em>```: Fremhæver tekst med kursiv og semantisk betydning.
- ```<small>```: Viser tekst i en mindre skriftstørrelse.
- ```<sup>``` og ```<sub>```: Bruges til hævet og sænket skrift, fx i fodnoter. (```<sup>``` hæver & ```<sub>``` sænker).
- ```<mark>```: Fremhæver tekst som markering.
- ```<abbr>```: Angiver en forkortelse. (Attributter: ```title``` giver en fuld version af forkortelsen, der vises som tooltip).
- ```<code>```: Bruges til inline kode.
- ```<kbd>```: Angiver tastaturinput.

## Links og Medieindhold
- ```<a>```: Skaber et hyperlink. (Attributter: ```href``` angiver URL-adressen for linket).
- ```<img>```: Indsætter billeder. (Attributter: ```src``` angiver kilden for billedfilen og ```alt``` angiver alternativ tekst til billedet).
- ```<audio>```: Inkluderer lydfiler med kontroller.
- ```<video>```: Inkluderer videofiler med kontroller.
- ```<source>```: Bruges i ```<audio>``` eller ```<video>``` til forskellige filtyper. (Attributter: ```src``` angiver kilden for filen og ```type``` angiver filtype, fx "video/mp4").
- ```<iframe>```: Indlejrer eksternt indhold (fx YouTube-videoer). (Attributter: ```src``` angiver URL for det eksterne indhold).
- ```<embed>```: Indlejrer indhold som PDF'er eller Flash-filer.
- ```<object>```: Indlejrer forskellige multimedie-elementer. (Attributer: ```data``` angiver kilden for indholdet og ```type``` angiver filtypen).

## Formular-Elementer
- ```<form>```: Omslutter alle formularfelter.
- ```<input>```: Bruges til forskellige typer input (tekst, adgangskode, email, osv.). (Attributter: ```type``` angiver inputtypen fx, "text", "password". ```placeholder``` angiver visningstekst i inputfeltet og ```value``` angiver standardværdien for input).
- ```<textarea>```: Opretter et tekstområde med flere linjer.
- ```<select>``` og ```<option>```: Bruges til dropdown-lister.
- ```<button>```: Skaber klikbare knapper.
- ```<label>```: Tildeler en etiket til en formular-kontrol. (Attributter: ```for``` knytter labelen til en bestemt input-id).
- ```<fieldset>``` og ```<legend>```: Grupperer relaterede formular-kontroller med en titel.

## Tabel-Elementer
- ```<table>```: Omslutter alt tabelindhold.
- ```<tr>```: Definerer en række i en tabel.
- ```<th>```: Definerer header-celler i en tabel.
- ```<td>```: Definerer data-celler i en tabel.
- ```<thead>```, ```<tbody>``` og ```<tfoot>```: Adskiller forskellige dele af tabellen (hoved, krop og fod).

## Semantiske Elementer (HTML5)
- ```<header>```: Bruges til at definere sidehovedet for et afsnit eller en side, ofte med logo, navigation eller overskrifter.
- ```<footer>```: Angiver sidefoden for et afsnit eller en side, hvor der typisk findes copyright, links eller kontaktinformation.
- ```<nav>```: Bruges til navigationslinks, fx hovedmenuer eller linksamlinger, der hjælper med at navigere på siden.
- ```<section>```: Definerer en sektion eller et afsnit af indhold, som typisk omhandler et bestemt emne.
- ```<article>```: Bruges til selvstændigt indhold, fx en artikel eller blogpost, som kan stå alene og have en fuld betydning.
- ```<aside>```: Indeholder indhold, som er relateret til hovedindholdet, fx sidebjælker, citater eller yderligere informationer.
- ```<main>```: Angiver hovedindholdet på siden, som er unikt for den pågældende side og ekskluderer sidehoved, sidefod og navigation.
- ```<div>```: En generisk container uden semantisk betydning, som bruges til styling eller layout, når der ikke er brug for en specifik betydning.

## Metadata-Elementer
- ```<meta>```: Definerer metadata som tegnsæt, viewport og forfatter.
  - Attributter for ```<meta>-elementet```:
  - ```charset```: Angiver tegnsættet for dokumentet, typisk UTF-8 (fx ```<meta charset="UTF-8">```), hvilket sikrer korrekt visning af forskellige sprogtegn.
  - ```name``` og ```content```: Bruges til at definere tilpassede metadata. Eksempel: ```<meta name="description" content="En kort beskrivelse af siden">``` (giver søgemaskiner information om sidens indhold).
  - ```viewport```: Styrer, hvordan siden skal vises på mobile enheder. Eksempel: ```<meta name="viewport" content="width=device-width, initial-scale=1.0">``` gør, at siden skaleres til enhedens bredde og initialt vises med 100% zoom.
- ```<link>```: Linker til eksterne ressourcer, fx stylesheets.
- ```<script>```: Bruges til JavaScript-filer eller inline scripts.
- ```<style>```: Indsætter CSS-stilarter direkte i HTML.

## Interaktive Elementer (HTML5)
- ```<details>``` og ```<summary>```: Skaber sammenklappelige sektioner.
- ```<dialog>```: Bruges til modale dialogbokse.

# ATTRIBUTTER

## Liste med Almindelige HTML-Attributter

- ```id```: Unikt id for et element, som bruges til CSS og JavaScript.
- ```class```: Definerer én eller flere klasser for et element, bruges til styling og scripting.
- ```style```: Inline CSS-styling for et element.
- ```title```: Viser en tooltiptekst, når man holder musen over elementet.
- ```lang```: Angiver sproget på elementets indhold, fx ```lang="da"```.

### Specifikke Attributter til Links og Billeder
- ```href```: Angiver URL’en for et link (bruges i ```<a>```).
- ```src```: Angiver kilden for et billede eller medie (bruges i ```<img>```, ```<video>```, ```<audio>```, ```<source>```).
- ```alt```: Alternativ tekst for billeder, bruges til tilgængelighed (bruges i ```<img>```).
- ```target```: Bestemmer, hvor linket åbnes, fx ```_blank``` for en ny fane (bruges i ```<a>```).

### Formular- og Inputattributter
- ```type```: Angiver typen af input, fx ```text```, ```password```, ```email``` (bruges i ```<input>```).
- ```placeholder```: Vist tekst i et inputfelt, før brugeren skriver (bruges i ```<input>```).
- ```value```: Standardværdi for en formular-kontrol (bruges i ```<input>```, ```<textarea>```, ```<option>```).
- ```name```: Navngiver et formularfelt, bruges til at identificere data ved indsendelse.
- ```required```: Gør et inputfelt obligatorisk.
- ```maxlength```: Angiver det maksimale antal tegn for et inputfelt.

### Medie- og Embedding-attributter
- ```width``` og ```height```: Angiver bredden og højden af et element, ofte billeder og videoer.
- ```controls```: Viser afspilningskontroller (bruges i ```<audio>``` og ```<video>```).
- ```autoplay```: Starter automatisk afspilning af lyd eller video (bruges i ```<audio>``` og ```<video>```).

### Metadata-attributter
- ```charset```: Angiver tegnsættet, fx ```UTF-8``` (bruges i ```<meta>```).
- ```name``` og ```content```: Bruges i ```<meta>``` til at definere metadata, fx beskrivelse af siden.
- ```viewport```: Styrer, hvordan siden vises på mobile enheder (bruges i ```<meta>```).

