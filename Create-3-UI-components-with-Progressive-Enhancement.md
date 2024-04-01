## Chosen UI components 

* [FAQ](https://github.com/Jason2426/progressive-enhancement/wiki/Create-3-UI-components-with-Progressive-Enhancement/_edit#faq)

* [Side Menu](https://github.com/Jason2426/progressive-enhancement/wiki/Create-3-UI-components-with-Progressive-Enhancement/_edit#side-menu)

* [Upload file with preview](https://github.com/Jason2426/progressive-enhancement/wiki/Create-3-UI-components-with-Progressive-Enhancement/_edit#upload-with-preview)

***

# FAQ 

### Analyseren 🌀 
Dit component verbergt extra informatie in de eerste instantie en geeft je de mogelijkheid om de extra informatie te lezen door het component te openen. De core functionality is het vinden/laten zien van meer informatie over een vraag. 

* [Details disclosure element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details)

* [Summary disclosure element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/summary)

* [Can I Use / Detail and Summary element](https://caniuse.com/?search=detail)

## Ontwerpen 🌀 
<img src="https://github.com/Jason2426/progressive-enhancement/assets/143999883/45ae97f1-f20d-4e0f-a6cb-22814b035b16" alt="FAQ_schets" width="300" height="400">

## Bouwen 🌀 

### Layer 1 : Core HTML

Onderstaande HTML is getest in verschillende browsers met browserstack en werkt. 

```html 
	<details open class="">
		<summary> Wat is frontend development?</summary>
		<p>
			Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij
			ons, je hebt dus geen voorkennis nodig.
		</p>
	</details>

	<details closed class="">
		<summary>Moet ik al kunnen coderen?</summary>
		<p>
			Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je
			wel al voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen
			in de stof.
		</p>
	</details>

	<details closed class="">
		<summary>Wat is een Associate Degree?</summary>
		<p>
		Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. Een Ad slaat een brug tussen het
		mbo-4 (niveau 4) en een hbo-bachelor (niveau 6). Met een Associate degree kies je voor een praktijkgerichte
		hbo-opleiding; je wordt opgeleid voor een beroep dat aansluit bij de praktijk. In dit geval word je opgeleid tot
		‘frontend designer/developer' of kortweg ‘frontender’. Frontenders ontwerpen en maken interactieve,
		toegankelijke toepassingen voor het web. Frontenders werken binnen het gebied van software development,
		interactieontwerp en digitaal visueel ontwerp.
		Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate
		degree. Met dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding
		Communication and Multimedia Design (CMD).
		</p>
	</details>
```

### Layer 2 : CSS enhancements

Het gebruik van classes en het nth-child selector zijn beide goede manier om bepaalde elementen te selecteren maar classes worden in meer browsers gesupport als de nth-child selector.

* [Can I use / Class](https://caniuse.com/?search=class)

* Alternatief / [Can I Use / :nth-child](https://caniuse.com/?search=%3Anth-child) 


```css
                .first[open] {
			background-color: var(--purple);
		}

		.second[open] {
			background-color: var(--green);
		}

		.third[open] {
			background-color: var(--yellow);
		}
```

***

# Side Menu 

## Analyseren 🌀 
Dit component verbergt in de eerste instantie de navigatie en geeft je de mogelijkheid om door de verschillende paginas van de website te navigeren. De core functionality van dit component is dus dat je naar verschillende paginas kunt op de website.

* [:target property](https://developer.mozilla.org/en-US/docs/Web/CSS/:target)

## Ontwerpen 🌀 

<img src="https://github.com/Jason2426/progressive-enhancement/assets/143999883/e57eb09a-a224-44ab-be56-86809e67cb6e" alt="Menu_schets" width="300" height="400">

## Bouwen 🌀 

### Layer 1 : Core HTML
```html
           <a class="menu-link" href="#nav">Menu</a>

           <nav id="nav">
		<a href="#main">
			<svg viewBox="0 0 32 32" width="32" height="32" aria-label="Close Menu" tabindex="0">
                          <!-- Closing icon path --> 
			</svg>
		</a>
		<ul>
			<li><a href="index.html">Home</a></li>
			<li><a href="faq.html">Veelgestelde vragen</a></li>
			<li><a href="switch.html">Switch control</a></li>
			<li><a href="menu.html">Mobiel menu</a></li>
			<li><a href="rating.html">Rating</a></li>
			<li><a href="carrousel.html">Carrousel</a></li>
			<li><a href="pickers.html">Favorieten picker</a></li>
			<li><a href="tabs.html">Tabbladen</a></li>
			<li><a href="file.html">File image upload met preview</a></li>
		</ul>
	</nav>
```
### Layer 2 : CSS enhancements

* [:hover](https://caniuse.com/?search=%3Ahover)

* [:target](https://caniuse.com/?search=%3Atarget)

* [:visited](https://caniuse.com/?search=%3Avisited)

* [!important](https://caniuse.com/?search=!important)

* [Transition](https://caniuse.com/?search=transition)

* [Display: None](https://caniuse.com/?search=display%3A%20none)

Werken allemaal voor 95% van alle browsers

```css
                #nav:target {
			display: block !important;
			transition: ease-in .5s;
		}

		main:target {
			display: block;

			#nav {
				display: none;
			}
		}     
```

### Layer 3 More enhancements

[Can I Use / :focus](https://caniuse.com/?search=%3Afocus) ✅ 
> Voor keyboard only users 

[Can I Use / CSS nesting](https://caniuse.com/?search=nesting) 🚫 84% 

```css 
                svg:focus {
			border: solid .5px black;
		}
```
***

## Upload with preview

### Analyseren 🌀 
Dit component geeft de gebruiker de mogelijkheid om een foto of video te uploaden met een preview. De core functionality van dit component is dus een foto of video uploaden met voorbeeld / preview. 

* [Input type file ](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file)

### Ontwerpen 🌀 
<img src="https://github.com/Jason2426/progressive-enhancement/assets/143999883/f4f0f649-b9c5-4553-bae0-0954e589cc0c" alt="Preview_schets" width="300" height="400">

### Bouwen 🌀 

### Layer 1 : Core HTML
```html 

                <form method="post">

			<input type="file" id="file" name="file" accept="image/png, image/jpeg" class="custom-file-input" />
			<img src="" alt="" class="preview">
			<button type="submit" class="fdnd-button" class="upload-button">Uploaden</button>

		</form>

```

### Layer 2 : CSS enhancements

[Can I Use / ::file-selector-button](https://caniuse.com/?search=%3A%3Afile-selector-button)

```css 

                input[type="file"]::file-selector-button {
			border: none;
			background-color: inherit;
		}

```



