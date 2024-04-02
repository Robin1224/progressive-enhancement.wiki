# Beschrijving

Een iOS style toggle component. Werkt als een checkbox om en kan aan of uit gezet worden met een klik.

## Core functionaliteit

De component moet togglen wanneer de gebruiker er op klikt en deze state behouden.

## Code beschrijving

`<label>` element met daarin een `<checkbox>` en `<div>`.

De checkbox wordt verborgen, maar houdt de state van het component bij. De styling wordt gedaan via de div, met een `::after` en een `::before`. 
Op basis van de CSS selector `input[type="checkbox"]:checked` wordt de styling aangepast om de toggle groen te maken en de `::after` te verschuiven. Dit gebeurt via CSS transitions en de `translate` property.

## Schetsen

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/a6e0c8b6-7e39-4277-aecd-9e15d3823f63)

# Laag 1

Voor laag 1 heb ik alleen de HTML toegevoegd, zodat ik de core functionaliteit heb.

Benodigde HTML:
```html
<label class="form-switch">
  <input type="checkbox">
  <div></div>
</label>
```

De lege div wordt uiteindelijk gebruikt voor de visuele elementen van de toggle, op basis van de status die de checkbox input heeft.

## Tests

Deze versie werkt op alle geteste browsers en devices. Hiervoor heb ik BrowserStack gebruikt.
Geteste browsers/devices:
* Windows 10 - Edge 118
* iPhone 11 Pro - iOS 17 (Safari)
* OSX Mavericks - Safari 7.1

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/0e78a111-0388-4679-9943-882a723f4516)

# Laag 2

In laag 2 heb ik CSS toegevoegd, zodat het component er uitziet zoals in de demo video.

Benodigde CSS:
```css
.form-switch {
  display: inline-block;
  cursor: pointer;
}

.form-switch div {
  position: relative;
  display: inline-block;
  margin-right: 0.5rem;
  width: 46px;
  height: 26px;
  background-color: #bfb9b9;
  border-radius: 23px;
  vertical-align: text-bottom;
  transition: all 0.3s linear;
}

.form-switch div::before {
  content: "";
  position: absolute;
  left: 0;
  width: 42px;
  height: 22px;
  background-color: #bfb9b9;
  border-radius: 11px;
  transform: translate(2px, 2px) scale(1, 1);
  transition: all 0.25s linear;
}

.form-switch div::after {
  content: "";
  position: absolute;
  left: 0;
  width: 22px;
  height: 22px;
  background-color: #fff;
  border-radius: 11px;
  box-shadow: 0 2px 2px rgba(0, 0, 0, 0.24);
  transform: translate(2px, 2px);
  transition: all 0.2s ease-in-out;
}

.form-switch:active div::after {
  width: 28px;
  transform: translate(2px, 2px);
}

.form-switch:active input:checked + div::after {
  transform: translate(16px, 2px);
}

.form-switch input {
  display: none;
}

.form-switch input:checked + div {
  background-color: #4bd763;
}

.form-switch input:checked + div::before {
  transform: translate(18px, 2px) scale(0, 0);
}

.form-switch input:checked + div::after {
  transform: translate(22px, 2px);
}
```

## Tests

Uit de test blijkt dat mijn CSS niet ondersteund is in oude versies van Safari. De styling werkt niet zoals verwacht, maar is nog steeds bruikbaar. In een website in productie zou het een goed idee zijn om fallback functies te maken voor de CSS, maar in deze leertaak heb ik geen oplossing kunnen vinden voor dit probleem.

Geteste browsers/devices:
* Windows 10 - Edge 118
* iPhone 11 Pro - iOS 17 (Safari)
* OSX Mavericks - Safari 7.1

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/974a9248-cd7f-454d-9ac3-5f5b57b13881)
![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/50ed4237-c018-47f9-a2a4-d17c9231c10b)

# Laag 3

Nog meer code was bij dit component niet nodig