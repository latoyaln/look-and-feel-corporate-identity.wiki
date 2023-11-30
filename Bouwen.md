## Tasks

1. Een consistente huisstijl maken
2. De huisstijl implementeren door hiermee een: Nav bar, Sidebar, Card Sections en Contact section realiseren.

## Tools

Ik heb voornamelijk gebruik gemaakt van HTML en CSS

## Code

Ik heb mijn code gestructureerd door dit te nesten en door variabelen in de root te zetten. 

Dat ziet er ongeveer zo uit:

#### Root

```
:root {
    /*fonts*/
    --paragraphs: Helvetica, 'Lato', Arial, sans-serif;
    --headings: 'Lato', "Lucida Grande", Tahoma, Sans-Serif;

    /*kleuren*/
    --primary-text-color: #388087;
    --primary-text-dark: #000;
    --background: #fff;
    --accent-color:#f6f6f2;
    --labels-color: #c2edce;

    /*spaces*/
    --primary-margin: 5vh;
    --margin-left-body: 2vw;
    
  }
 ```
#### CSS nesting

```
.contact {
    margin: var(--primary-margin);

    & form {
        max-width: 60ch;
        margin: 0 auto;
    }

    & label {
        display: block;
        margin-bottom: var(--paragraphs-space);
    }

    & input, textarea{
        width: 100%;
        padding: var(--info-padding);
        margin-bottom: var(--paragraphs-space);
        border: 1px solid var(--primary-text-color);
        border-radius: var(--border-radius);
    }
    & button{
        background-color: var(--primary-text-color);
        color: var(--background);
        border: none;
        padding: var(--info-padding);
        border-radius: var(--border-radius);
        cursor: pointer;
    }
}


 ```

### Header

Ik heb er voor gekozen om boven aan de pagina te beginnen met een logo die ik zelf heb gemaakt voor de buurt initiatieven.

![logo-buurt-initiatief](https://github.com/latoyaln/look-and-feel-corporate-identity/assets/76912011/b89ac6ac-ee67-407c-a9ce-734d6194b1fa)

### Navbar
De navbar heb ik gemaakt door gebruik te maken van een nav element

`<nav> </nav>`

Voor de nav heb ik het volgende gezet in de root:

 ```
  /*nav spacing*/
    --nav-padding-primary: 1rem;
    --nav-padding-secondary: 4rem;
 ```

Ik gebruik hier een padding voor elementen in mijn nav


In mijn nav zit een Unordered List ingezet met List items die linken naar sections. Dit omdat ik voor nu mijn pagina wil houden als een one pager

#### Resultaat Navbar

![Schermafbeelding 2023-11-30 om 11 49 27 PM](https://github.com/latoyaln/look-and-feel-corporate-identity/assets/76912011/85b50569-3da1-4d57-812c-ba97a9b51d37)

### Intro

Mijn oude versie van mijn site begon eigenlijk gelijk met de initiatieven. Voor deze sprint wilde ik met look and feel een soort landing section maken wat een goede indruk geeft over wat er op de site te vinden is. 

Dit heb ik gedaan met een img en h1 naast elkaar

#### Resultaat Intro

![Schermafbeelding 2023-11-30 om 11 52 30 PM](https://github.com/latoyaln/look-and-feel-corporate-identity/assets/76912011/7ed00158-df6d-4f47-b35d-fbd8678a3bb9)


### Card Section

Ik heb ervoor gezorgd dat de initiatieven in een overzicht komen door cards te gebruiken.

`<section class="initiatieven-cards"> </section`

Deze heb ik in een section en div geplaatst

` <div class="cultuur card"> </div>`


Ik zorg ervoor dat de kaarten naast elkaar komen en wrap gebruiken wanneer dit nodig is

`.initiatieven-cards{
  display: flex;
  flex-wrap: wrap; 
}`

Ik zorg ervoor dat er evenveel ruimte komt tussen de kaarten

`.initiatieven-cards{
  justify-content: space-evenly; 
}`

Ook heb ik de cards een schaduw gegeven zodat ze onderscheiden van de achtergrond

`  -webkit-box-shadow: 4px 7px 16px 1px #388087; 
  box-shadow: 4px 7px 16px 1px #388087;`

#### Resultaat Cards section

![Cardsresults](https://github.com/latoyaln/the-client-website/assets/76912011/959f9c39-3323-48e1-b9ea-26ebb49eb80e)
