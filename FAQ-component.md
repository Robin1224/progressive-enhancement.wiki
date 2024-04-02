# Beschrijving

Een accordion-type component, waarbij er 3 knoppen zichtbaar zijn, die ieder individueel een paragraaf met extra informatie openen.

## Core functionaliteit

Het component moet kunnen openen en sluiten. Hiervoor is alleen HTML nodig.

## Code beschrijving

`<details>` elementen met een `<summary>` en `<p>`. In iedere `<summary>` zit een `<svg>` element voor het plus icoon.

Door middel van de css selector `input[type="radio"]:checked` wordt onderscheid gemaakt tussen een geopend en gesloten element.
De SVG wordt geanimeerd met een css transitie die het 45 graden draait.

## Schetsen

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/9231efbd-cb9d-4553-816c-baa18687091a)

# Laag 1

Voor laag 1 heb ik alleen de HTML toegevoegd, zodat ik de core functionaliteit heb.

Benodigde HTML:
```html
<details>
  <summary>Knop tekst</summary>
  <p>Beschrijving paragraaf</p>
</details>
```

## Tests

Deze versie werkt op alle geteste browsers en devices. Hiervoor heb ik BrowserStack gebruikt.
Geteste browsers/devices:
* Windows 10 - Edge 118
* iPhone 11 Pro - iOS 17 (Safari)
* OSX Mavericks - Safari 7.1

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/3acbdfbc-fc51-49e0-aa34-38645758b14f)

# Laag 2

In laag 2 heb ik CSS toegevoegd, zodat het component er iets meer uitziet zoals in de demo video.

Benodigde CSS:
```css
* {
  box-sizing: border-box;
}

details > summary {
  padding: 0.8rem 0.8rem;
  width: fit-content;
  border: 1px solid black;
  border-radius: 0.4rem;
  cursor: pointer;
  margin-top: 1rem;
}

details[open] > summary {
  border-radius: 0.4rem 0.4rem 0 0;
  border: none;
}

details > p {
  border-radius: 0 0.4rem 0.4rem 0.4rem;
  margin: 0;
  padding: 1rem;
}
```

## Tests

Deze versie werkt wederom op alle geteste browsers en devices.
Geteste browsers/devices:
* Windows 10 - Edge 118
* iPhone 11 Pro - iOS 17 (Safari)
* OSX Mavericks - Safari 7.1

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/a4280aad-b32f-43c4-8ba5-d76d1dc85a0b)

# Laag 3

In laag 2 heb ik nog meer CSS toegevoegd, zodat het component er ongeveer uitziet zoals in de video. Daarnaast heb ik een SVG toegevoegd met een transitie, net als in de demo video.

Toegevoegde CSS:
```css
details svg {
  width: 1rem;
  height: 1rem;
  margin-right: 0.5rem;
  transform: translateY(0.15rem);
  transition: transform 0.3s;
}

details[open] svg {
  transform: translateY(0.1rem) rotate(45deg);
}

details[open]:nth-of-type(1) > summary {
  background-color: #aa63ce;
}

details[open]:nth-of-type(2) > summary {
  background-color: #2dcb94;
}

details[open]:nth-of-type(3) > summary {
  background-color: #eaee73;
}

details:nth-of-type(1) > p {
  background-color: #aa63ce;
}

details:nth-of-type(2) > p {
  background-color: #2dcb94;
}

details:nth-of-type(3) > p {
  background-color: #eaee73;
}
```

Daarnaast zien de `<summary>` elementen er nu als volgt uit:
```html
<summary>
  <svg fill="#000000" viewBox="0 0 45.402 45.402">
    <path
      d="M41.267,18.557H26.832V4.134C26.832,1.851,24.99,0,22.707,0c-2.283,0-4.124,1.851-4.124,4.135v14.432H4.141c-2.283,0-4.139,1.851-4.138,4.135c-0.001,1.141,0.46,2.187,1.207,2.934c0.748,0.749,1.78,1.222,2.92,1.222h14.453V41.27c0,1.142,0.453,2.176,1.201,2.922c0.748,0.748,1.777,1.211,2.919,1.211c2.282,0,4.129-1.851,4.129-4.133V26.857h14.435c2.283,0,4.134-1.867,4.133-4.15C45.399,20.425,43.548,18.557,41.267,18.557z"
    />
  </svg>
  Wat is frontend development?
</summary>
```

## Tests

Deze versie werkt op alle geteste browsers en devices.
Geteste browsers/devices:
* Windows 10 - Edge 118
* iPhone 11 Pro - iOS 17 (Safari)
* OSX Mavericks - Safari 7.1

Wat wel uit de test kwam, is dat oudere versies van Safari de CSS property `width: fit-content` nog niet ondersteunden, waardoor het component er iets anders uit ziet. Dit is echter geen probleem, en het component werkt nog steeds zoals verwacht.

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/31a66a2e-e9b9-4998-bd69-89a50e12a20f)
