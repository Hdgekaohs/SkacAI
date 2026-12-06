# ŠkacAI

Programėlė senjorams, padedanti atpažinti sukčius. Prototipas sukurtas Lietuvos Junior Achievement programai.

## Ką ji daro

- **Tekstas** – įklijuok SMS ar laišką ir sužinok: saugu, įtartina ar sukčiai.
- **Foto** – įkelk ekrano nuotrauką. Dirbtinis intelektas perskaito tekstą ir ieško sukčių bei padirbto (DI) vaizdo ženklų.
- **Video** – iš vaizdo įrašo išimami 4 kadrai ir patikrinami taip pat.
- **Numeris** – patikrink, ar skambinęs numeris priklauso bankui, ligoninei ar savivaldybei. Programėlėje yra oficialių numerių sąrašas.
- **Paklausti žmogaus** – vienu mygtuku parodo artimojo numerį.
- **Nustatymai** – tamsus ekranas, raidžių dydis, lietuviškas balsas (pvz. Liepa ar Edge balsai „Ona“ ir „Leonas“), patikimi ir sukčių numeriai.

## Kaip paleisti

Visa programėlė yra viename faile `index.html`. Užtenka jį atidaryti naršyklėje.
Įjungus GitHub Pages ji pasiekiama adresu `https://<vartotojas>.github.io/<repozitorija>/`.

## Dirbtinis intelektas

- Atidarius per Claude, DI veikia iškart.
- Atskirai paleistoje versijoje DI reikia Anthropic API rakto (Nustatymai → Dirbtinis intelektas). Raktas saugomas tik tame įrenginyje.
- Be DI tekstas nuotraukoje perskaitomas įrenginyje (Tesseract.js), o žinutės tikrinamos taisyklėmis.

## Failai

- `index.html` – surinkta programėlė.
- `src/app.js`, `src/orig.css`, `src/add.css` – programėlės kodas ir stiliai atskirai, kad būtų lengviau skaityti ir keisti. Šriftai ir užrašų piešiniai yra tik `index.html` faile.

## Oficialūs numeriai

Numeriai patikrinti 2026 m. gruodžio mėn. įstaigų svetainėse ir lrvalstybe.lt kataloge. Prieš naudojant su tikrais žmonėmis, juos verta dar kartą patikrinti.
