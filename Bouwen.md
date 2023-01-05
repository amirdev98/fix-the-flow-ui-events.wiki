Bij het bouwen van de knoppen ging ik goed naar de bronnen kijken en heb ik mij namelijk gefocust op simpele click events om het goed te snappen. Enkele buttons hebben ook dubbelklik en een mouseover. 
 
Hier is een voorbeeld van de knop trill

```let trill = document.querySelector("a:nth-of-type(1)");

trill.addEventListener("dblclick", trillHandler);
trill.addEventListener("animationend", trillHandler);

function trillHandler() {
  trill.classList.toggle("nth-of-type-active");
  trill.classList.toggle("trill");
}
```
