# 📯 Introductie
Met node.js heb ik een squad page gemaakt doormiddel van de whois API. Alle members uit alle squads van leerjaar 1 worden verzameld en ingedeeld op de website.

# 📯 Analyseren
Eerst heb ik gekeken hoe ik alles wil gaan indelen. Je kan op verschillende onderdelen filteren dus daar moet je ook je ontwerp op maken. Ik heb verzonnen dat je op lievelingsdier kan filteren doormiddel van een kaart die er uit ziet al een dierentuin. Dit heb ik uiteindelijk laten vallen omdat huisdier niet iets is wat in de API voor komt.

In de laatste week zijn we met het groepje bij elkaar gekomen om te gaan kijken welke squad page geschikt is om er op door te werken en wat er allemaal nog bij moet komen te staan om het project goed af te ronden.

# 📯 Ontwerpen
![IMG_5919](https://user-images.githubusercontent.com/60781257/219608929-96ae8ea2-a90d-4c0c-ba14-4ec279c6a4f3.jpeg)

Ik heb zes ontwerpen gemaakt aan de hand van het idee met het filteren op huisdieren. Ik wilde dus graag de dierentuin maken maar ik ben toch voor ontwerp nummer vier gegaan.

Anouk heeft later nog een duidelijke schets gemaakt over de gezamenlijke squad page:

![IMG_5968](https://user-images.githubusercontent.com/60781257/221156225-3785c7e6-ab9c-4be0-bbc4-092aa35e8be3.jpeg)

# 📯 Bouwen
Voordat de uitleg gegeven was had ik al een for loop in mijn website. Dit was wel een complexere loop dan dat Justus ons had uitgelegd maar het werkte prima. 

Ik heb mijn code aangepast op die van Justus en zelfs iets nieuws en misschien wel beter bedacht op het vangnet van de afbeelding. `<img class="card-img" src="<%= member.avatar %>" alt="Profiel foto van <%= member.name %>" onerror="this.onerror=null;this.src='/static/img/fallback-pf.png';">`

Soms staat er wel een image url maar werkt deze niet. De regel hierboven kijkt naar de error in de plaats van de URL. Hierdoor verkom je een error op een foute URL.

Dit is nog eens een valnet voor de mensen die geen GitHub naam ingevuld hebben. 

```
<% if(member.gitHubHandle) { %>
   <p class="card-github"><%= member.gitHubHandle %></p>
<% } else { %>
   <p>Niet ingevuld</p>
<% } %>
```

In de laatste week hebben we issues aangepakt. De achtergrond kleur en de comments aanmaken waren hier onderdelen van. Dit hebben we allemaal in anderhalve dag gedaan.

# 📯 Integreren
Omdat mijn website met node.js gemaakt is kan GitHub pages niet de website correct inladen. Doormiddel van [Cyclic](https://app.cyclic.sh/#/ ) wordt `npm start` in de serveromgeving uitgevoerd en kan je de website bekijken!

# 📯 Testen
Ik heb een animatie gemaakt voor de kaartjes die inladen. Dit heb ik gedaan met GSAP. Ik heb veel getest want ik wilde wel dat de kaartjes achter elkaar ingeladen werden. Uiteindelijk is dit gelukt. Natuurlijk heb ik het ook op meerdere schermen getest.