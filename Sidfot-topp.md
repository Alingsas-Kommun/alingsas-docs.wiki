# Redigera innehåll på Sidfot Topp

## Navigera till rätt plats

1. Logga in på din WordPress-admin panel.
2. Gå till "Modularity" i sidomenyn.
3. Klicka på "Redigera Script".
4. Hitta och klicka på "Sidfot topp" för att redigera allt innehåll.

Shortcode som genereras av Modularity:<br>
[[images/sidfot-topp-modularity-shortcode.png]]

används genom Shortcode widget under Utseende -> Widgetar -> Sidfot topp:<br>
[[images/sidfot-topp-widget.png]]

#### Alternativ:

Som inloggad, besök startsidan där modulen ligger och hovra över den. Klicka på "redigera modul".

### Byta text

1. Lokalisera `<p>`-taggarna i HTML-koden.
2. Ersätt texten mellan öppnings- och stängningstaggarna `<p>` och `</p>` med din nya text.

### Byta ikon/bild

1. **Ladda upp ny bild:**
   - Gå till "Media" i WordPress-menyn.
   - Klicka på "Lägg till ny" eller dra och släpp filen direkt i mediabiblioteket.
   - Ladda upp din nya ikon eller bild.
2. **Hämta bild-URL:**

   - Klicka på den uppladdade bilden i mediabiblioteket för att öppna detaljvyn.
   - I fälten till höger, hitta "Fil-URL".
   - Kopiera denna URL och klistra in den i src attributet på img taggen.

   Exempel:
   `<img src="DIN_NYA_URL_HÄR" alt="Beskrivande text för din nya bild">`

## Spara ändringar

- När du är klar med dina ändringar, se till att klicka på "Spara" eller "Uppdatera" (beroende på din WordPress-version) för att publicera ändringarna.

==Consid kommentar==: Vi gjorde om denna till en scriptmodul och använd shortcoden i widgeten i stället. Detta på grund utav att WordPress lägger till `<br>` och `<p>` taggar som gör det svårt att arbeta med HTML rakt i Shortcode widget.
