# Use Case

Unsere Vision ist es eine soziale Plattform zu erstellen, welche alle notwendigen Bereiche des Lebens abdeckt. Im Vordergrund stehen der soziale Aspekt, Entertainment in den vier Wänden und das Engagement der Bürger. Durch Gamification erhalten wir einen zusätzlichen Aspekt, unsere User zu motivieren und gleichzeitig etwas Gutes für die Gemeinschaft sowie für sich selbst zu tun. 

![Startseite](https://github.com/BrokenChain/ChainBreaker/blob/master/frontend/src/assets/wiki_imgages/startpage.png)

## Problemstellung

Der Coronavirus (CovID-19) verbreitet sich unfassbar schnell, sodass in Bayern bereits die Ausgangssperre ausgesprochen wurde. Dies resultierte, da nicht alle Bürger mit der Bitte zu Hause zu bleiben kooperierten. Die Herausforderung des Projektes ist es ein System zu entwickeln, welches den Menschen alternative Möglichkeiten zuhause zeigt und somit auch gleichzeitig den Bitten der Regierung nachkommt.

## Herausforderung

Ein Mensch hat so viele Aspekte, welche ihn beschreiben und beschäftigen. Zudem kommen noch die Individualität von Mensch zu Mensch. Die Herausforderung hier ist es die wichtigsten Komponenten herauszufinden um somit eine große Zielgruppe zu schaffen.

## Zielgruppe

Die Zielgruppe richtet sich an alle Menschen, welche in sozialen Plattformen unterwegs sind und sein können. Die Ansteckung durch den Coronavirus betrifft genau diese, da man als nicht risikoreicher Mensch sich eher auf die Straße begibt. Die Zielgruppe umfasst auch die Menschen, die Inspiration für das Entertainment zuhause suchen. 

# App
## Plattform
Unsere Applikation ist eine Cross-Plattform Applikation, welche alle Geräte und Browser unterstützen soll. Die Applikation heißt StayR.

## Techstack
StayR ist im Frontend mit dem Cross-Platform Framework Ionic aufgebaut. Die Dokumentation kann [hier](https://ionicframework.com/docs) nachgelesen werden. Die Applikation wurde in TypeScript und Angular geschrieben. Wir verwendeten chart.js und amchart für die Statistiken und Grafiken. Der Server wurde mit Python und Flask aufgebaut.


## Features
### HeatMap
Die HeatMap geht als Hauptfeature voran. Sie wird als Karte abgebildet, wo folgende Informationen in Bundesländern zusammengefasst werden. User haben hierbei die Möglichkeit täglich zu entscheiden, ob sie heute zu Hause bleiben oder auch Homeoffice machen. Der Sinn dahinter ist es in einer HeatMap zu zeigen, wie viele Menschen wirklich daran teilnehmen um dadurch bei den Usern durchzudringen und Wellen zu schlagen.

### News Feed
Der News Feed soll durch eine API oder durch die Administratoren gefüllt werden. Dadurch haben die User unserer Plattform einen live Update über die Lage. Der News Feed richtig sich auch über Neuigkeiten im Ausland. 

<img src="https://github.com/BrokenChain/ChainBreaker/blob/master/frontend/src/assets/wiki_imgages/NewsFeed.png" width='230px' height='300px' />

### Profil
Das Profil ist für jeden User abrufbar und zeigt unter anderem die Daten, die Statistiken sowie Achievments usw. an.

### Statistiken
Im Laufe der Zeit können User eingeben, ob sie zuhause bleiben, Homeoffice betreiben oder andere Aktivitäten zuhause ausführen. Dafür werden Statistiken angelegt, die den Einfluss des Users mit der Zeit abbilden. Für einen Einfluss können Punkte erworben werden, die auch in einer Statistik zu sehen sind. Statistiken werden aktuell nur unter Freunden geteilt. Hierbei wird auch ein Ranking untereinander angezeigt, welches einen kompetitiven Modus erschafft.

### Soziales Förderung
Wir wollen Usern die Möglichkeit geben, sich sozial zu engagieren. Belohnt wird es unter anderem durch unser Gamification-System durch Punkten und Karma 😄 Überlegungen hier waren es Partnerschaften mit Organisationen zu bilden. Zudem sollte ein Austausch zwischen Usern ermöglicht werden, um sich gegenseitig zu unterstützen und zu motivieren.

#### Bereiche

<img src="https://github.com/BrokenChain/ChainBreaker/blob/master/frontend/src/assets/wiki_imgages/Rubriken.png" width='230px' height='350px' />

##### Kochen

In diesem Bereich möchten wir die Ernährung fördern, welche gleichzeitig auch gesund sein soll. Hierzu wollen wir eine Menge an Rezepten als auch einen Feed zur Verfügung stellen. Der Feed soll Abhilfe zum möglichen Mangel an gesundem Essen darstellen, falls durch Hamsterkäufe viele Lebensmittel nur noch gering verfügbar sind. Dadurch kann man Rezepte anderer User anfragen und sich Tipps & Tricks einholen.

##### Sport
In dieser Rubrik werden Möglichkeiten für den Sport @home dargestellt. Ob Fitness, Zumba oder jeglicher anderer Sport kann mit Videos inspiriert werden. Die Sportbereiche können in Levels unterteilt werden. Außerdem kann man eigene Pläne hochstellen und aktiv melden, wodurch andere User dann Zugriff darauf haben. Am Tag kann man bis zu zwei mal Sport betreiben, wodurch Sport zu Hause oder alleine joggen mehr Punkte gibt als ins Fitnessstudio zu gehen. Dieser Bereich zählt als einer der wichtigsten Aspekte eines Menschen und gibt daher vergleichsweise mehr Punkte als gemeinsames Spielen am Computer.

##### Soziales Engagement
User können sich bewerben, wodurch dann Aufträge erstellt werden und Ihnen detailliert zugesendet werden. Bestenfalls sind diese Aufträge sehr beliebt und selten. Abgerechnet wird abhängig durch die Organisation durch Bezahlung oder lediglich durch Punkte im System, die es sowieso geben wird.

<img src="https://github.com/BrokenChain/ChainBreaker/blob/master/frontend/src/assets/wiki_imgages/SocialCommittment.png" width='230px' height='350px' />

Menschen im Alter über 70 oder mit Vorerkrankung betrifft es hier mit am stärksten. Durch die hohe Bedrohung und der niedrigen Überlebenschance möchten wir ein Zeichen setzen und Ihnen Hilfe bieten. Durch Aktivitäten wie Einkaufen zwingen wir gefährdete Menschen nicht mehr aus dem Haus und schützen somit auch ihr Leben.

Weiterhin gilt die Gefährdung auch für Obdachlose, welche in der Krise nahezu hilflos sind. Auch hier möchten wir Abhilfe schaffen und wollen Partnerschaften mit aktiven Organisationen bilden, welche Hilfe über unsere Plattform nutzen können.

Andere Rubriken im Sozialen Engagement zielen auf das Gesundheitssystem und die Gastronomen.
Eine sehr hohe Belastung erfahren vor allem Krankenhäuser, bei denen die Kapazitäten knapp werden können. Damit diese unterstützt werden, wird die Möglichkeit angeboten, von zuhause aus zu helfen. Da die Menschen im Krankenhaus nicht aushelfen können, können die User über StayR spenden.
Zusätzlich möchte StayR die Gastronomie unterstützen. Vor allem Kleinrestaurants leiden in der Zeit sehr und bangen teilweise um Ihre Existenz. User können hier über Spenden oder Jobben Restaurants helfen.


##### Homeoffice
Wie kann man das Homeoffice besser gestalten? Dies kann bereits daran liegen, dass Hardware fehlt oder relevante Kommunikationstools fehlen. Durch den Austausch in einem Forum möchten wir den Usern die Möglichkeit bieten, sich Tipp & Tricks von anderen Usern abzuschauen. Ein großes Thema ist unter anderem die Kinderbetreeung im Homeoffice.

#### Austausch
In jedem Bereich wird die Möglichkeit angeboten, sich über Lösungen auszutauschen. StayR bietet Threads an, die mit Themen versehen sind und unter welchen User mit Kommentaren agieren können. Dabei ist die Reichweite der User nicht beschränkt.

#### Challenges
Für die Bereiche Sport und Ernährung werden Challenges angeboten, an denen User in Gruppen teilnehmen können. Challenges laufen über einen bestimmten Zeitraum, in denen Videos oder Aufgaben gestellt werden. Bei erfolgreichem Bestehen werden dem User Punkte gutgeschrieben. 

### Ranking
Das Ranking wurde bereits mehrfach erwähnt und ist mit eines der Hauptkomponenten von StayR. Wir möchten dadurch ein kompetitives System zwischen Freunden erschaffen, welche sich gegenseitig motivieren, gemeinnützige oder auch gute Aktionen für sich selbst zu gestalten.

<img src="https://github.com/BrokenChain/ChainBreaker/blob/master/frontend/src/assets/wiki_imgages/Ranking.png" width='230px' height='300px' />

# Links
[Devpost](https://devpost.com/software/break-the-chain)

[Pitch auf Youtube](https://youtu.be/FwCT3AFRhq0)
