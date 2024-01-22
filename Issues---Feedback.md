Hier laat ik zien wat ik het veranderd door tips uit issues of portflow.

# Week 1
## thead
> [Issue](https://github.com/xxdaniquee/the-startup-responsive-interactieve-website/issues/1) <br>
> [thead - mdn](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/thead)

Ik maakte eerst geen gebruik van `<thead>` bij het tabel. <br>
Ik ken het wel, maar ik had er eigenlijk helemaal niet aangedacht <br>
Ik heb even een korte uitleg gelezen voor het juiste gebruik en het <br>
in mijn eigen code toegevoegd.

V1
```
 <section class="updays">
        <p>Upcoming 5 days</p>
        <table>
           <tr>
               <td>Tuesday 25th Feb</td>
```
V2
```
<section class="updays">
       <table>
           <thead>
                <tr>
                    <th>Upcoming 5 days</th>
               </tr>
          </thead>
```

## box-sizing
> Portflow feedback <br>
> [Box-sizing - mdn](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing) <br>

Een `<input type="text">` paste niet goed op de pagina. <br>
Ik was al aan het proberen om het passend te krijgen, maar <br>
Gebruikte daarvoor width en margin. Na de tip en aanpassing, <br>
staat het element passend op de pagina.

V1
```
    width: 95%;
    padding: 1em;
```
V2
```
    box-sizing: border-box;
    width: 100%;
    padding: 1em;
```

## Media query
> Portflow feedback <br>
> [Media query - css tricks](https://css-tricks.com/a-complete-guide-to-css-media-queries/)

Ik had mijn media query met 'screen and ...'. Bij de eerste keer <br>
dat ik gebruikt maakte van media queries had ik die informatie <br>
gevonden en ik had toen tot en met deze tip eigenlijk niet in de <br>
gaten en verder ook niet uitgezocht wat voor media types je daar <br>
nog meer kan gebruiken. Na deze tip heb ik dus wel ingelezen naar <br>
die andere types en vanaf nu ga ik daar dus ook beter op letten.

V1
```
@media screen and (min-width: 50em) { }

@media screen and (min-width: 63em) { }

```

V2
```
@media all and (min-width: 50em) { }

@media all and (min-width: 63em) { }
```

# Week 2

## Object-fit 
> [Issue ](https://github.com/xxdaniquee/the-startup-responsive-interactieve-website/issues/6) <br>
> [Object-fit - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit?retiredLocale=nl) <br>

De afbeeldingen stonden nog niet helemaal goed ingesteld voor de <br>
code review van vorige week waardoor het dus niet fijn was om naar <br>
deze afbeeldingen te kijken. Ik kreeg toen de tip van Marwa om 'object-fit' <br>
te gebruiken. Ik ken dit nog niet dus ben ik wat meer informatie gaan <br>
opzoeken over hoe ik dit kan gebruiken. 

V1
```
    width: 100%;
    height: 15em; 
```

v2
```
    object-fit: cover;
    width: 100%;
    height: 100%;
```

## Label
> Meerdere issues & portflow feedback <br>

Ik had onbewust de input velden van het aanmelden voor een nieuwsbrief <br>
in het label element gezet. Ik heb hier van meerdere mensen tips over <br>
gehad. (Dit maakte ook gelijk duidelijk waarom ik eerst moeite had om <br> 
dit stukje te stylen. Aangezien het een kleine aanpassing was en wel <br>
weet hoe dit werkt, heb ik geen bronnen gebruikt. Uiteindelijk heb ik <br>
ervoor gekozen om alle elementen in een form te zetten. (Dit was ook <br>
weer feedback namelijk). Daarnaast heb ik ook required gebruikt, wat <br>
ook weer een tip was van Marwa.

V1
```
    <label class="news-label">Want to get a daily forecast?
        <input type="text" placeholder="Enter your e-mailaddress" class="nletter">
        <input type="submit" class="submit">
    </label>
```

V2
```
    <form>
         <label class="news-label">Want to get a daily forecast?</label>
         <input type="email" placeholder="Enter your e-mailaddress" class="nletter" required>
         <input type="submit" value="submit" class="submit">
    </form>
```

## Sections zonder heading
> [Issue](https://github.com/xxdaniquee/the-startup-responsive-interactieve-website/issues/10) + portflow feedback <br>
> [Article VS Section - Smashing magazine](https://www.smashingmagazine.com/2022/07/article-section-elements-accessibility/) <br>

Net zoals veel andere studenten had ik ook `<section>` zonder headings <br>
in mijn code. Ik vind dit een lastig onderdeel en blijf hier denk ik <br>
wat langer moeite mee houden. Wel heb ik een interessant artikel gevonden <br>
Ik heb er nu voor gekozen om het aan te passen naar `<article>`. Ik denk <br>
dat dit onderdeel goed is om volgende sprints meer in te gaan verdiepen.


V1
```
<section class="updays">
<section class="today">
```

V2
```
<article class="updays">
<article class="today">
```

## Main
> [Issue](https://github.com/xxdaniquee/the-startup-responsive-interactieve-website/issues/14) 

Ik had een issue gekregen over dat ik `<main>` niet had gebruikt. Dit heb <br>
dus alsnog toegevoegd aan de code.

* Issues over onafgesloten elementen > deze heb ik afgesloten.

