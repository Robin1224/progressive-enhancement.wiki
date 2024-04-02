# Beschrijving

Een rating component, waarbij je op een ster kunt klikken, en daarmee een rating kunt opsturen naar een API endpoint.

## Core functionaliteit

Je moet een rating kunnen selecteren en deze kunnen opsturen naar een API endpoint.

## Code beschrijving

`<form>` element met vijf `<input type="radio">` elementen en een `<button type="submit">`.

Door middel van CSS krijgen de radio elementen een background-image van een ster. 
Via CSS psuedo-selectors `:checked` en `:hover` wordt de background-image vervangen met een lege of volle ster.

Via client side Javascript wordt de submit knop verborgen en wordt de form gesubmit wanneer je op een ster klikt. Dit zorgt voor een betere gebruikservaring als Javascript enabled is, maar werkt nog steeds als Javascript disabled is.

## Schetsen

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/b4dcba8a-b8a5-4098-a635-7765cd6d1684)

# Laag 1

Voor laag 1 heb ik alleen de HTML toegevoegd, zodat ik de core functionaliteit heb.

Benodigde HTML:
```html
<form method="post">
  <input type="radio" id="rating-1" name="rating" value="1">
  <input type="radio" id="rating-2" name="rating" value="2">
  <input type="radio" id="rating-3" name="rating" value="3">
  <input type="radio" id="rating-4" name="rating" value="4">
  <input type="radio" id="rating-5" name="rating" value="5">

  <button type="submit">Submit</button>
</form>
```

## Tests

Deze versie werkt op alle geteste browsers en devices. Hiervoor heb ik BrowserStack gebruikt.
Geteste browsers/devices:
* Windows 10 - Edge 118
* iPhone 11 Pro - iOS 17 (Safari)
* OSX Mavericks - Safari 7.1

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/6d79c6d9-a6c8-48fc-b648-e1413d5b7573)

# Laag 2

In laag 2 heb ik CSS toegevoegd, zodat het component er iets meer uitziet zoals in de demo video.

Benodigde CSS:
```css
form input[type="radio"] {
  appearance: none;
  height: 2rem;
  width: 2rem;
  background-image: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path fill="%2366E5BF" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"></path></svg>');
  background-repeat: no-repeat;
  background-size: cover;
  margin-left: 0;
  margin-right: 0;
}

input[type="radio"]:checked ~ input[type="radio"] {
  background-image:url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path fill="%2366E5BF" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798zM16 23.547l-6.983 3.671 1.334-7.776-5.65-5.507 7.808-1.134 3.492-7.075 3.492 7.075 7.807 1.134-5.65 5.507 1.334 7.776-6.983-3.671z"></path></svg>');
}

input[type="radio"]:hover ~ input[type="radio"] {
  background-image:url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path fill="%2366E5BF" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798zM16 23.547l-6.983 3.671 1.334-7.776-5.65-5.507 7.808-1.134 3.492-7.075 3.492 7.075 7.807 1.134-5.65 5.507 1.334 7.776-6.983-3.671z"></path></svg>') !important;
}
```

## Tests

Uit de test blijkt dat mijn CSS niet ondersteund is in oude versies van Safari. Hierbij werkt de website nog wel maar is de styling niet aanwezig. De core functionaliteit is echter nog wel voldoende en de gebruiker kan het rating systeem nog steeds gebruiken.

Geteste browsers/devices:
* Windows 10 - Edge 118
* iPhone 11 Pro - iOS 17 (Safari)
* OSX Mavericks - Safari 7.1

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/2be759ee-e041-459f-a134-9e660c35955e)
![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/42873904-4554-4e4f-a888-76d776af4433)

# Laag 3

In laag 3 heb ik door middel van client side javascript de submit knop verborgen, en jeb ik met een event listener op de radio input ervoor gezorgd dat de form automatisch gesubmit wordt wanneer de gebruiker op een van de sterren klikt.

Toegevoegde javascript:
```js
<script>
  document.addEventListener("DOMContentLoaded", () => {
    const radios = document.querySelectorAll(
      'input[type="radio"][name="rating"]'
    );
    const form = document.querySelector("form");

    radios.forEach((radio) => {
      radio.addEventListener("change", (event) => {
        if (event.target.checked) {
          form.submit();
        }
      });
    });

    document.querySelector("button").classList.add("hidden");
  });
</script>
```

## Tests

Deze versie werkt op alle geteste browsers en devices. Echter ziet de form er nog wel hetzelfde uit op de oude versie van Safari.
Geteste browsers/devices:
* Windows 10 - Edge 118
* iPhone 11 Pro - iOS 17 (Safari)
* OSX Mavericks - Safari 7.1

![image](https://github.com/Robin1224/progressive-enhancement/assets/81151231/976ea21d-a8bc-488d-845d-572f056c8455)