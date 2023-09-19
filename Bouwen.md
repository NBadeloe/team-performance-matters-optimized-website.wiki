# Bouwen
De userstory ik op gepakkt had was:
[Als buurtbewoner wil ik een stekje kunnen toevoegen met behulp van een formulier](https://github.com/mcphendriks/team-performance-matters-optimized-website/issues/21)

## Progressive enhancement
mijn userstory bestaat uit een form heb ik gekozen om precieved perfomance toe te passen. Dit heb ik gedaan door de form op te splitsen in 3 stappen zodat het voor de gebruiker minder overwhelmend er uit ziet. Formulieren die uit meerdere stappen bestaan, werken het beste als soortgelijke vraagtypen bij elkaar worden geclusterd. Hierdoor blijft de gebruiker gefocust op één gegevensgebied en wordt de cognitieve overbelasting verminderd. Het is echter een evenwicht – niet ‘over-splitsen’. Het kan gebruikers irriteren als ze denken dat ze klaar zijn met een sectie, maar je blijft om meer vragen. Om dit te voorkomen gaat het het best gepaard met Progress Indicators.

## Code
## Tab functie
Ik heb er voor gekozen om de form te splitsen met behulp van javascript en html. Elke "stap" zit in een losse section die de class "tab" heeft. Hierdoor kan ik met javascript de tabs uit en aan doen. De huidige tab geeft de knoppen een value mee, als de gebruiker de eerste stap ingevuld heeft en op de knop klikt geeft dit een value mee aan de knop. Op basis van de value worden de tabs op display none gezet zodat je alleen de huidig tab ziet. de gebruiker kan niet verder met de volgende stap als de form niet inegvuld is.


### Html 
 ```html 
 <form id="regForm" action="">
        <!-- elke tab class is 1 section/stap van de multi step from.  -->
        <section class="tab">
            <h3> Gegevens plant</h3>
    
            <label for="naam">Plant naam</label>
            <input type="text" name="naam" id="naam">
    
            <label for="landvanherkomst">Land van herkomst</label>
            <select name="landvanherkomst" id="landvanherkomst">
         <!-- placeholder is selected en disable -->
                <option value="" disabled selected>Land van herkomst</option>
                <option value="Argentina">Argentinië</option>
                <option value="Bolivia">Bolivia</option>
                <option value="Brazil">Brazilië</option>
                <option value="Chile">Chili</option>
                <option value="Colombia">Colombia</option>
                <option value="Ecuador">Ecuador</option>
                <option value="Falkland Islands (Malvinas)">Falklandeilanden (Malvinas)</option>
                <option value="French Guiana">Frans Guyana</option>
                <option value="Guyana">Guyana</option>
                <option value="Paraguay">Paraguay</option>
                <option value="Peru">Peru</option>
                <option value="Suriname">Suriname</option>
                <option value="Uruguay">Uruguay</option>
                <option value="Venezuela">Venezuela</option>
                </select>
        </section> 
        
        <div class="button-wrap" style="overflow:auto;">
          <div class="buttons" style="float:right;">
            <button type="button" id="prevBtn" onclick="nextPrev(-1)">Terug</button>
            <button type="button" id="nextBtn" onclick="nextPrev(1)">Volgende stap</button>
          </div>
        </div>
        
        <!-- progressie cirkels -->
        <div class="steps" style="text-align:center;margin-top:40px;">
          <span class="step"></span>
          <span class="step"></span>
          <span class="step"></span>
        </div>
        
        </form>

```
### Javascript
```js 
var currentTab = 0; // eerste tab staat altijd op 0
showTab(currentTab); 

function showTab(n) {
  // alle tab staan uit en worden gecativeerd op basis van de aantal clicks
  var x = document.getElementsByClassName("tab");
  x[n].style.display = "block";
  if (n == 0) {
    document.getElementById("prevBtn").style.display = "none";
  } else {
    document.getElementById("prevBtn").style.display = "inline";
  }
  if (n == (x.length - 1)) {
    document.getElementById("nextBtn").innerHTML = "Plantje doneren";
  } else {
    document.getElementById("nextBtn").innerHTML = "Volgende Stap";
  }
  // op basis van het aantal click worden de bollen gekleured
  fixStepIndicator(n)
}

function nextPrev(n) {
  // huidige tab op halen
  var x = document.getElementsByClassName("tab");
  // als input niet ingevuld is dan kan de gebruiker niewt verder in stappen
  if (n == 1 && !validateForm()) return false;
  // verberg huidige tab
  x[currentTab].style.display = "none";
  //
  currentTab = currentTab + n;
  // verander knop naar plantje doneren als alles ingevuld is 
  if (currentTab >= x.length) {

    document.getElementById("regForm").submit();
    return false;
  }
  // anders laat correcte tab zien
  showTab(currentTab);
}

function validateForm() {
  var x, y, i, valid = true;
  x = document.getElementsByClassName("tab");
  y = x[currentTab].getElementsByTagName("input");

  for (i = 0; i < y.length; i++) {

    if (y[i].value == "") {

      y[i].className += " invalid";

      valid = false;
    }
  }
  if (valid) {
    document.getElementsByClassName("step")[currentTab].className += " finish";
  }
  return valid; 
}

function fixStepIndicator(n) {
  var i, x = document.getElementsByClassName("step");
  for (i = 0; i < x.length; i++) {
    x[i].className = x[i].className.replace(" active", "");
  }
  
  x[n].className += " active";
}
```

#### Materiaal bouwfase

- [Frontend Performance Checklist van Smashing Magazine](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/)

- [How to Improve your Form Conversion Rates van Zuko blog](https://www.zuko.io/blog/the-12-most-effective-ways-to-increase-your-form-and-checkout-conversion-rate)

- [Is a Single Page Form or Multi Step Form Better for Conversion? van zuko blog](https://www.zuko.io/blog/single-page-or-multi-step-form#:~:text=Multi-step%20forms%20work%20best,you%20keep%%20for%20more.)
