#  Static Site Generation (SSG)
<img width="586" alt="Schermafbeelding 2024-01-09 om 21 58 19" src="https://github.com/zenitba/FDND-StaticWebsite/assets/112856019/e9a0a1c7-6929-4310-bcae-94081fa5f114">

## Wat is SSG?

Static Site Generation (SSG) maakt vooraf statische HTML-bestanden van webpagina's, waardoor snelle laadtijden ontstaan zonder dynamische inhoudsgeneratie bij elk paginaverzoek. Ideaal voor websites met minder frequente inhoudswijzigingen.

**Voordelen**
<details>
<summary>Snelheid</summary>
<br>
Statische sites zijn over het algemeen sneller omdat de content vooraf wordt gegenereerd en klaarstaat om te serveren. Dit resulteert in snellere laadtijden voor gebruikers.
</details>
<details>
<summary>Veiligheid</summary>
<br>
Doordat er geen directe database-interactie is tijdens het laden van de pagina, zijn statische sites over het algemeen minder vatbaar voor bepaalde beveiligingsrisico's zoals SQL-injecties.
</details>
<details>
<summary>Schaalbaarheid</summary>
<br>
Statische sites kunnen gemakkelijk worden geschaald, aangezien ze minder serverbronnen vereisen in vergelijking met dynamische sites. Dit maakt ze kostenefficiënter en beter schaalbaar bij grote bezoekersaantallen.
</details>
<details>
<summary>Eenvoudig te hosten</summary>
<br>
Omdat statische sites slechts HTML, CSS en JavaScript bevatten, kunnen ze gemakkelijk worden gehost op verschillende platforms, waaronder goedkope of gratis hostingdiensten zoals Netlify, Vercel of GitHub Pages.
</details>


**Nadelen**

<details>
<summary>Dynamische inhoud</summary>
<br>
Statische sites kunnen moeite hebben met het tonen van real-time of dynamische inhoud, omdat de pagina's vooraf worden gegenereerd. Dit kan complexiteit toevoegen als je realtime-updates of gepersonaliseerde inhoud nodig hebt.
</details>
<details>
<summary>Buildtijd bij grote sites</summary>
<br>
Bij omvangrijke sites met veel pagina's kan de buildtijd aanzienlijk toenemen. Dit kan problematisch zijn als er frequente updates zijn of als de inhoud snel moet worden bijgewerkt.
</details>
<details>
<summary>Complexiteit van sommige functionaliteiten</summary>
<br>
Voor bepaalde functionaliteiten zoals gebruikersinteracties of complexe formulieren, kan het implementeren ervan op een statische site wat complexer zijn in vergelijking met dynamische frameworks.
</details>
<details>
<summary>Content updates</summary>
<br>
Elke keer dat nieuwe inhoud moet worden toegevoegd, moet de site opnieuw worden gebouwd en gedeployed, wat vertraging kan veroorzaken tussen het maken van inhoud en het live zetten ervan.
</details>

## Hybrid rendering(?)

Hybride rendering biedt een elegante oplossing voor websites die zowel blogs als projecten vanuit een hygraph laden. Met deze aanpak kun je profiteren van zowel de voordelen van server-side rendering (SSR) als client-side rendering (CSR) om een naadloze gebruikerservaring te bieden.

**Server-side Rendering (SSR) voor initieel laden:**

<img width="496" alt="Schermafbeelding 2024-01-09 om 22 06 22" src="https://github.com/zenitba/FDND-StaticWebsite/assets/112856019/f91abe58-288b-41b7-9aed-d0fab5f60ebf">


Gebruik SSR voor de initiële weergave van de website. Hierdoor kunnen bezoekers snel statische inhoud, zoals de basisstructuur van de website, de lijst met blogs en projecten, bekijken.
Tijdens het SSR-proces kun je relevante informatie ophalen uit de hygraph-database om de initiële pagina's te vullen met content. Dit kan worden bereikt via SvelteKit's load functie in de pagina-routes.

**Client-side Rendering (CSR) voor dynamische content:**

<img width="498" alt="Schermafbeelding 2024-01-09 om 22 05 35" src="https://github.com/zenitba/FDND-StaticWebsite/assets/112856019/21a17d06-a734-4430-b9e1-e1fb9eea7d6a">

Nadat de basisinhoud is geladen, kan CSR worden toegepast voor dynamische elementen, zoals interactieve filters voor projecten of geavanceerde zoekfuncties voor blogs.
Wanneer een gebruiker specifieke blogposts of projectdetails opvraagt, kan deze informatie dynamisch worden opgehaald vanuit de hygraph-database via asynchrone verzoeken vanuit de clientzijde. Dit zorgt voor snelle laadtijden en een vlotte gebruikerservaring.

### Voor en nadelen

**Voor en tegen argumenten voor SSG**

<img width="306" alt="Schermafbeelding 2024-01-17 om 12 59 31" src="https://github.com/zenitba/FDND-StaticWebsite/assets/112856019/43967cea-6628-4e53-988f-cbbca84f6007">

### Argumentatieschema

<img width="418" alt="Schermafbeelding 2024-01-17 om 13 00 17" src="https://github.com/zenitba/FDND-StaticWebsite/assets/112856019/45083ba2-8ec4-47c0-822e-6d19f9c439ba">

### Keuze Spatwater
Spatwater wil regelmatig blogs en projecten publiceren. Spatwater heeft als wens dat de website een zo klein mogelijke footprint heeft. SSG is over het algemeen beter voor een kleine voetafdruk voor het hosten van een website. Dit komt omdat SSG-websites statische bestanden heeft die veel kleiner zijn dan dynamische websites. Daarnaast vindt SPATwater SEO ook een belangrijk onderwerp, zodat de website goed vindbaar is. Met continuous deployment, hoeft Sanne niet elke keer handmatig te builden wat ze nu nog wel doet.

**Bronnen**

>https://cloudcannon.com/blog/what-is-a-static-site-generator/

>https://www.toolfarm.com/tutorial/what-is-hybrid-rendering-burningquestion/