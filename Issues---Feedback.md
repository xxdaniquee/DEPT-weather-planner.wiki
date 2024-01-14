Hier laat ik zien wat ik het veranderd door tips uit issues of portflow.

# thead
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

# box-sizing
> Portflow feedback <br>
> [Box-sizing - mdn](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing)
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

# Media query
> Portflow feedback <br>
> [Media query - css tricks](https://css-tricks.com/a-complete-guide-to-css-media-queries/)