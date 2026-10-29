# Introductie
Voor deze leertaak gaan we een toegankelijkheidstest uitvoeren voor de website Summer Eternal, een art collective en een 'worker' en 'player' owned studio die revolutionaire spellen willen ontwikkelen, zoals hun titel 'Red Rooster'.

Ik heb voor de /redrooster.html pagina gekozen, omdat het de meest belangrijke pagina is voor een game studio omdat het hun nieuwe product aankondigt. 

## Lighthouse Accessibility Test
  
<img width="1200" height="auto" alt="image" src="https://github.com/user-attachments/assets/02a59a8d-c010-4602-9d3f-9a7a8b3e7e7b" />

### CONTRAST
#### Background and foreground colors do not have a sufficient contrast ratio.
Het probleem ontstaat omdat er niet genoeg contrast is tussen de achtergrond en de accent kleur van de lettertypes. Om dit te verbeteren, zou je ``#B60A1C`` kunnen vervangen met ``#F42A3E``, omdat het lichter is, een contrast ratio heeft van ``5.2:1`` dat voldoet aan de minimum eis van ``4.5:1`` in het WCAG, maar natuurlijk hoe hoger hoe beter, zolang je het originele visie van het ontwerp kan behouden. ``#ff6171`` Zou ook een optie zijn voor een contrast van ``7.2:1``
  
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/5116a7d7-89cd-4ea8-9eb9-233ca3b83598" />
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/8cfe7126-f62a-4a88-bd90-181788d95728" />


#### Links rely on color to be distinguishable.
Ik heb een vermoede dat dit een foutmelding is door Lighthouse, aangezien er wel een underline wordt toegevoegd aan de linkjes. Maar dan geldt het contrast ratio van hierboven nogsteeds.  
  
<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/8d5809d4-18b3-42a3-ad1d-eb2ae445c810" />

### NAMES AND LABELS
#### `<frame>` or `<iframe>` elements do not have a title.
Ze gebruiken een <iframe> om een HTML bestand te nesten binnen het HTML bestand voor hun newsletter subscription service. Ik vind het een rare oplossing, want ze hadden `<form>` hiervoor kunnen gebruiken. Als oplossingen kunnen ze `title="email sign-up"` toevoegen, of een tekst dat meer inhoudelijk is over de content.

#### Links do not have a discernible name
Onderaan  in de footer maken ze gebruik van een aantal linkjes die titles ontbreken. Ze kunnen het een label geven zodat het meer toegankelijk is waar mensen op focussen en waar het naartoe gaat, in plaats van een lange URL. Dit kan met een `aria-label=` attribute dat uitleg waar het naar toe gaat.
  
<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/919f610d-200b-4d27-9b80-ed6e62d444b2" />

### BEST PRACTICES
#### Touch targets do not have sufficient size or spacing.
Ze hebben een CSS carousel. Volgens [Deque University](https://dequeuniversity.com/rules/axe/4.12/target-size) is het belangrijk dat touch targets een grootte hebben van minimum 24px, of genoeg witruimte ertussen zodat mensen die moeite hebben met fijne hand bewegingen.
  
<img width="300" height="auto" alt="image" src="https://github.com/user-attachments/assets/4f9ba0b3-6a44-4f11-8ef3-b678fa665ab1" />

#### PASSED AUDITS
Voor een website gemaakt met een [framer.com](https://framer.com/) template / door een AI Agent, zijn er toch een aantal voorwaarden waar het wel aan voldoet. Hieronder zijn er een paar opmerkelijke.
- `Buttons have an accessible name`: Ik vind it heel interessant, aangezien andere linkjes en onderdelen van de website wel toegankelijke namen ontbreken.
- `Elemens with role="none" or role="presentation" do not have conflicts`: Ook interessant, want het toont wel dat er aandacht wordt besteed welke elementen je wel of niet kan focussen.

#### MANUAL CHECKS

Voor meer informatie, bekijk de andere tests.

Lighthouse checklist resultaten
- ✅ Interactive controls are keyboard focusable
- ❌ Interactive elements indicate their purpose and state
- ✅ The page has a logical tab order
- ✅ Visual order on the page follows DOM order
- ✅ User focus is not accidentally trapped in a region
- ✅ The user's focus is directed to new content added to the page
- ✅ HTML5 Landmark elements are used to improve navigation
- ❌ Offscreen content is hidden from assistive technology
- ❌ Custom controls have associated labels
- ❌ Custom controls have ARIA roles

## Keyboard Navigatie Test

Volgens de DOM volgorde zijn er 67 elementen, 14 daarvan zijn verborgen onder een menu of custom interaction. Gelukkig, is het wel zo dat ze allemaal focusbaar zijn, en er aandacht is besteed dat op de rode elementen een blauwe focus style krijgt, en op de zwarte elementen een rode focus style.

Het nadeel is ook dat _alles_ focusbaar is, omdat niet alle onzichtbare elementen zijn verborgen.

A11Y Checklist resultaten
- ✅ Make sure there is a visible focus style for interactive elements that are navigated to via keyboard input.
- ✅ Check to see that keyboard focus order matches the visual layout.
- ❌ Remove invisible focusable elements.

## Screen Reader Test

### Afbeeldingen `<img>`

Van wat ik heb kunnen zien wordt er (kort) uitgelegd, waar het plaatje over gaat en is het bijna altijd passend met de bijbehorende text. Het wordt niet herhaald, maar er zijn voorbeelden (bijvoorbeeld hieronder) waar de alt text niet overeenkomt met de context.

A11Y Checklist resultaten
- ✅ Make sure that all `img` elements have an `alt` attribute.
- ✅ Make sure that decorative images use null `alt` (empty) attribute values.
- ✅ Provide a text alternative for complex images such as charts, graphs and maps.
- ✅ For images containing text, make sure the alt description includes the image's text

Belangrijk: Ze hebben wel alt omschrijving gebruikt voor alle afbeeldingen op de website, maar ze hebben niet allemaal dezelfde eenheid aan aandacht gekregen. Ik denk dat een consistent stijl dat ze best had kunnen aanhouden is wat ze hadden gebruikt voor het laatste plaatje.

```HTML
<img decoding="auto" loading="lazy" width="1003" height="1400" 

src="https://framerusercontent.com/images/4S92tjC8wdOTs09B4IhS6CxdsMI.jpg?width=1003&amp;height=1400" 

alt="In-engine screen captures of an early prototype build of RPG Red Rooster by Summer Eternal" 

style="display:block;width:100%;height:100%;border-radius:inherit;corner-shape:inherit;object-position:36.8% 50%;object-fit:cover">
```

### Controls & Labels

Ze zijn niet consistent in het gebruik van de omschrijvingen van hun controls. Nog erger, onzichtbare controls worden gelezen als je de website probeert te navigeren per paragraaf. Verder is het heel vervelend om de inhoudelijke tekst te lezen, want je hoort steeds 'clickable graphic'. Verder, alles wat in het onderstaande graphic staat kan je niet lezen met een screen reader als je de website probeert te navigeren met een keyboard.  

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/f0d5df25-65e7-418a-8ea8-12c8c72df909" />


## Interactive Elements Test

Ze zijn niet consistent in hun ontwerp keuzes hoe een carousel hoort eruit te zien, of hoe een knop, link or button eruit moet zien. Door affordances is het duidelijk dat het een link is, maar omdat ze een custom cursor gebruiken, weet de gebruiker niet of iets een link is als ze niet hun pointer kunnen zien veranderen.

Verder voorbeelden van inconsistente links en hover states.
  
<img width="336" height="103" alt="vivaldi_y25r8yH6RD" src="https://github.com/user-attachments/assets/4ae203d5-eeac-459c-8a24-e5654e68d2d8" />
<img width="376" height="76" alt="vivaldi_0vINebAqXD" src="https://github.com/user-attachments/assets/7229476b-ba2d-456a-9e1f-dbb2dfaeb29c" />
<img width="189" height="63" alt="vivaldi_0w98vHNb21" src="https://github.com/user-attachments/assets/9e0ce6c7-af94-4fb4-9d61-965e3a756c7a" />
/>
<img width="381" height="192" alt="vivaldi_SEJOKhkbV7" src="https://github.com/user-attachments/assets/f9457682-e7c5-4a28-afb6-d2c445c3d6fa" />


## Headings en Landmarks Test

<img width="352" height="198" alt="image" src="https://github.com/user-attachments/assets/30b4fb16-0da5-4b1c-8b68-cf2cb47b304b" />

Hun header gebruik is prima, maar in het ontwerp zelf niet. Ze hadden elk h2 element kunnen zetten in hun eigen section parent, wat er dan zou voor verzorgen dat je landmark navigatie heb.

Als voorbeeld....

```HTML

<main>
    <h1> Red Rooster </h1>

    <section>
        <h2> A PHYSICS-DRIVEN RPG. </h2>
        <p> Content... </p>
    </section>

    <section>
        <h2> FIGHT FIRES TO GET TO THE TRUTH ABOUT THE WORLD. </h2>
        <p> Content... </p>
    </section>

    <section>
        <h2> SET FIRES TO GET TO THE TRUTH ABOUT YOURSELF. </h2>
        <p> Content... </p>
    </section>

    <section>
        <h2>  FIND YOUR FLOCK. </h2>
        <p> Content... </p>
    </section>

    <section>
        <h2> COME HOME TO THE ROOST. </h2>
        <p> Content... </p>
    </section>
</main>
```

## Conclusie

Ten slot, is het een mooie website, maar geen goede website. Contrast is niet goed, en het is niet gemaakt met toegankelijkheid in mind. Helaas, pindakaas.