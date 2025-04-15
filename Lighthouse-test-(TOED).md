<img width="1790" alt="Scherm­afbeelding 2025-04-15 om 16 46 37" src="https://github.com/user-attachments/assets/04505e1f-9c26-4d5a-aa64-4ce91df2fe01" />

**Mobile lighthouse**

## Lighthouse Diagnostics – Samenvatting

1. **Langzaam grootste element (Largest Contentful Paint)**  
Het grootste zichtbare element (de afbeelding bovenaan) op de pagina laadt traag.
Oplossing: Maak de grootte van de afbeelding kleiner. 

2. **Afbeeldingen niet in moderne formaten**  
Er worden ouderde afbeeldingsformaten gebruikt.  
Oplossing: Gebruik moderne formaten zoals WebP.

3. **Afbeeldingen zijn te groot voor wat nodig is**  
Sommige afbeeldingen worden groter geladen dan nodig is.  
Oplossing: Schaal afbeeldingen in CSS.

4. **Bestanden vertragen het laden van de pagina**  
CSS of JavaScript houdt het opbouwen van de pagina tegen.  
Oplossing: Laad deze bestanden asynchroon of stel ze uit via `async` of `defer`.

5. **Er is ongebruikte CSS aanwezig**  
Er zit CSS in de site die niet gebruikt wordt.  
Oplossing: Verwijder de ongebruikte CSS.

6. **Er is ongebruikte JavaScript aanwezig**  
JavaScript wordt geladen dat nergens voor nodig is.  
Oplossing: Verwijder overbodige JavaScript.

7. **Afbeeldingen hebben geen vaste breedte en hoogte**  
Dit zorgt voor verspringingen tijdens het laden.  
Oplossing: Voeg `width` en `height` attributen toe aan `<img>`-elementen.


***

<img width="1792" alt="Scherm­afbeelding 2025-04-15 om 16 58 47" src="https://github.com/user-attachments/assets/45b7d8f0-a85f-4fb8-811a-1c0d95d4b55a" />

**Desktop lighthouse**


# Verschillen tussen Lighthouse Mobile en Desktop test
**Belangrijkste verschillen**
* Langzame grootste element kwam alleen voor bij Mobile
De pagina laadt trager op mobiele apparaten.

* Render-blocking resources alleen gemeld bij Mobile
Sommige bestanden vertragen het laden op mobiel.

* Afbeeldingenbesparingen zijn iets anders tussen Mobile en Desktop
De aanbevelingen zijn hetzelfde, maar de exacte waarden verschillen.

# Conclusie
De Mobile test toont meer problemen dan de Desktop test, vooral van laadsnelheid. Dit komt waarschijnlijk door tragere netwerken en prestaties van mobiele apparaten. De aanbevelingen voor optimalisaties zijn grotendeels gelijk, maar op mobiel hebben ze meer impact.








