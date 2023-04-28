I dette fag handelet det meget om at sætte hjemmesider op med CSS og HTML

# Hvordan håndteret jeg opgaverne
Jeg brugte meget et værktøj der hedder [CSS Grid Generator](https://cssgrid-generator.netlify.app/) som er et værktøj hvor at man kan lave nemt css grid some skal bruges til at sætte hjemme sider op.

# Målepinde
## Lærlingen kan forklare Client-Server modellen, herunder HTTP-protokollen.
### Client-Server modellen 
Er når du klikker på et link eller indtaster en adresse i din webbrowser, og så begynder din computer at sende en anmodning til en anden computer, som hedder en server, som ejer hjemmesiden, du vil se.

![server-client model](https://user-images.githubusercontent.com/111486419/234843404-b3b89ee0-575e-46e5-91b8-3052285cc729.png)

### HTTP-protokollen.
HTTP-protokollen er en slags regelsæt, som din computer og serveren bruger til at tale med hinanden og sende information frem og tilbage. HTTP-protokollen bestemmer, hvordan anmodninger og svar ser ud, og hvordan de skal håndteres.


## Lærlingen kan anvende grundlæggende HTML struktur og semantik.
### HTML Struktur 
HTML har en grundlæggende struktur, som består af forskellige dele. Den første del er HTML-dokumentet, som angiver, at det, du laver, er en hjemmeside. Så kommer headeren, hvor du kan tilføje titlen på hjemmesiden og andre oplysninger, som du vil vise i toppen af siden.

Efter headeren kommer body'en, som er den del af hjemmesiden, som vises på skærmen. I body'en kan du tilføje tekst, billeder, videoer og andre ting, som du vil have vist på din hjemmeside.

Til sidst er der footer den kan indeholde forskellige ting, afhængigt af hjemmesidens formål. Det kan være information om ejeren af hjemmesiden, kontaktinformation, copyright information eller links til andre relevante sider.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
<footer>

</footer>
</html>
```
### HTML semantik
HTML-bruger også noget, som kaldes semantik. Semantik betyder, at HTML bruger forskellige tags (som er de ting, der omgiver indholdet på din hjemmeside) til at give mening og betydning til indholdet på din hjemmeside.

![Sematic](https://user-images.githubusercontent.com/111486419/234846314-277e97e8-ec4a-4d1b-8022-6b2882ab4716.png)



## Lærlingen kan anvende lister, links, billeder samt tabeller.
### Lister
Man kan sætte lister op på en hjemmeside, sådan at det står i rækkefølge eller ikke i rækkefølge. Der er forskellige type lister her er nogen eksempler den første er en liste der ikke står i rækkefølge, og den anden står i rækkefølge
```html
<ul>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ul>
```

```html
<ol>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ol>
```

```html
<dl>
  <dt>Coffee</dt>
  <dd>- black hot drink</dd>
  <dt>Milk</dt>
  <dd>- white cold drink</dd>
</dl>
```
### Links
Links bruges til at linke fra en side til en anden side på internettet. Når du klikker på et link, åbner du en ny side med mere information. Du kan lave et link ved at bruge "a"-tagget i HTML og angive, hvor linket skal føre hen.
```html
<a href="https://www.google.com/">Besøg google</a>
```
### Billeder
Billeder kan bruges til at gøre ens hjemmeside mere interresant. Man kan bruge "img"-tagget i HTML og angive, hvor billedet er placeret på din computer eller på internettet.

```html
<img src="img_chania.jpg" alt="Flowers in Chania">
```
### Tabeller
Tabeller bruges til at vise information i en struktureret måde med rækker og kolonner. Du kan lave en tabel ved at bruge "table"-tagget i HTML og derefter tilføje rækker og kolonner ved hjælp af "tr"- og "td"-taggene.
```html
<table>
  <tr>
    <th>Company</th>
    <th>Contact</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td>
    <td>Mexico</td>
  </tr>
</table>
```

## Lærlingen kan anvende HTML formularer.
En HTML-formular er en måde, hvorpå du kan indsamle information fra dine besøgende på din hjemmeside. Formularer består normalt af forskellige typer af felter, som brugeren kan udfylde og sende tilbage til dig.
```html
<form>
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname"><br>
  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname">
</form>
```
## Lærlingen kan anvende CSS selectors.
CSS selectors kan hjælpe dig med at ændre udseendet af en hjemmeside. Du kan bruge forskellige selectors til at vælge bestemte dele af hjemmesiden, som du vil ændre.


## Lærlingen kan anvende CSS styling til tekst, links og tables m.m.
Der er mange ting man kan gør med CSS styling når det kommer til tekst og andre ligende ting, jeg brugte CSS styling meget inde på mine opgaver som kan ses [her](https://github.com/NickDieni/HovedforlobViden/tree/main/Clientside)


## Lærlingen kan anvende Box modellen.
Box modellen er en måde at tænke på, når du designer en hjemmeside. Du kan forestille dig, at alle elementer på din hjemmeside er i deres egen lille kasse, som kan have en kant og fyldt med indhold.

![CSS-Box-Model (2)](https://user-images.githubusercontent.com/111486419/235071929-4d1e55b7-1f98-4c13-b3df-8bee3dfc55e2.png)

## Lærlingen kan udvilke responsive websider, evt. ved hjælp af et CSS/JAVASCRIPT framework.
Man kan gå [her](https://github.com/NickDieni/HovedforlobViden/tree/main/Clientside) ind og se at jeg godt kan udvilke responsive websier 
# Eksempler
3 ekempler på nogen hjemmesider fra H1 [klik her](https://github.com/NickDieni/HovedforlobViden/tree/main/Clientside)