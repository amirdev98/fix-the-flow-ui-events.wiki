Bij het bouwen van de knoppen ging ik goed naar de bronnen kijken en heb ik mij namelijk gefocust op simpele click events om het goed te snappen. Enkele buttons hebben ook dubbelklik en een mouseover. 
 
Hier is een code voorbeeld in Javascript van de knop trill waar ik dblclick gebruik.
Onder de JS code staat ook hoe ik de @keyframes heb gebruikt.

```Javascript 
let trill = document.querySelector("a:nth-of-type(1)");

trill.addEventListener("dblclick", trillHandler);


function trillHandler() {
  trill.classList.toggle("nth-of-type-active");
  trill.classList.toggle("trill");
}

Javascript```


```CSS
a:nth-of-type(1) {
  position: relative;
}

.trill{
  animation-name: trill;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration:0.1s;
  animation-iteration-count: infinite;
}

@keyframes trill{
0%{
transform: translateX(0.5rem);
background-color: #00FFFF;
}
50%{ 
  transform: translateX(-0.5rem);
background-color:cadetblue

}
100%{
  transform: translateX(0.5rem);
  background-color: #00FFFF;


}
 }
 CSS```
Een ander voorbeeld van de knop