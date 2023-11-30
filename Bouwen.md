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

Na mijn intro volgt de Card section. Ik heb ervoor gekozen om een filter systeem te maken boven de initiatieven. Dit omdat het een strakker design geeft en je gemakkelijk door de initiatieven kan filteren.

Ik heb de filters als volgt gemaakt:


```      
  <ul class="filter">
                <h2>Filter op:</h2>
                <li>gratis</li>
                <li>betaald</li>
                <li>sport</li>
                <li>eten</li>
                <li>cultuur</li>
                <li>muziek</li>
                <li>kinderen</li>
                <li>les</li>
            </ul>
```

Zoals te zien is heb ik nu nog gebruik gemaakt van een ul en li. Ik wil in het vervolg bekijken hoe ik deze filter systeem kan laten werken.

De CSS ziet er als volgt uit

```
    .filter{
        font-family: var(--font-secondary);
        max-width: var(--full-width);
        height: 8vh;
        text-align: center;
        padding: var(--nav-padding-primary);
        margin-top: var(--primary-margin);
        margin-bottom: var(--primary-margin);

        & li{
            background-color: var(--accent-color);
            padding:10px;
            margin: 10px;
            border-radius: var( --border-radius);
            color: var(--primary-text-dark);
            text-decoration: none;
            display: inline-block;
        }
        & li:hover{
            cursor: pointer;
        }
    }
```

Voor de initiatieven zelf heb ik cards gemaakt. 

```
<article class="card">
                    
                    <img src="https://dehallen-amsterdam.nl/wp-content/uploads/2021/04/4-mei-herdenking-Adam-Oud-West.jpg"  alt="de hallen 4 mei herdenking" target="_blank">
                   
                    <section class="card-content">

                    <h2>4 Comité oud-west</h2>

                    <p class="info-initiatief"> <i class="fa-solid fa-location-dot"  alt="icoon locatie"></i> de hallen</p>
                    <p class="info-initiatief"><i class="fa-solid fa-calendar-days"  alt="icoon datum" ></i> 04 mei</p>
                    
                    <p>Organiseert elk jaar 4-mei herdenking
                        in Amsterdam oud-west in de passage van De Hallen</p>
                    </section>
                    <button> <a href="https://dehallen-amsterdam.nl/4-mei/" target="_blank">Meer Informatie</a></button>
                </article>
```

In de cards is er minimaal 1 afbeelding, een stukje informatie en een button met link naar de site van het initiatief. Ik heb er voor gezorgd dat de cards niet te veel verschillende soorten letter groottes hebben.

#### Resultaat Initiatieven section
![Schermafbeelding 2023-11-30 om 11 58 19 PM](https://github.com/latoyaln/look-and-feel-corporate-identity/assets/76912011/a9eb785c-fd96-4d3a-ad73-c486a6d9dbb1)

### Contact

Als mensen een initiatief willen versturen kunnen zij gebruik maken van de contact form.

Ik heb deze volledig in huisstijl gemaakt

```
 <section class="contact" id="contact">
            <h1>Contact</h1>
            <p>Heb jij ook een leuk initiatief? Of heb jij gewoon een <br> vraag. Vul dit contact formulier in en wij nemen snel <br> contact op. </p>
            <form>
                <label for="fname">Voornaam:</label>
                <input type="text" id="fname" name="fname" required>
        
                <label for="lname">Achternaam:</label>
                <input type="text" id="lname" name="lname" required>
        
                <label for="email">E-mail:</label>
                <input type="email" id="email" name="email" required>
        
                <label for="message">Bericht/ Vraag of Initiatief:</label>
                <textarea id="message" name="message" rows="4" required></textarea>
        
                <button type="submit">Verstuur</button>
            </form>
        </section>
```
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

Ook hier is te zien hoe ik gebruik maak van CSS nesting.


#### Resultaat Contact

![Schermafbeelding 2023-12-01 om 12 03 59 AM](https://github.com/latoyaln/look-and-feel-corporate-identity/assets/76912011/8a7b53b2-3e3d-4104-9e18-a6830d8a66aa)


