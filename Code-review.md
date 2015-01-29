Note: Code reviews in Dutch.

## Review 14/01/2015
`Olivier van Holthe`

#### Documentation
* Names (3): Helder, maar soms wel erg lang.
* Headers (4):
* Comments (3): Strak, soms een klein beetje overbodig.

#### Presentation
* Layout (4):
* Formatting (4):

#### Algorithms
* Flow (2.5): De flow is makkelijk en goed te volgen, maar sommige structuren zijn ingewikkeld en hebben hele specifieke handelingen die een ander resultaat geven als er twee elementen in een lijst worden omgedraaid.
* Expressions (3): JSON is goed formaat om alle data in op te slaan. Is alleen alle data die nu gescraped wordt ook daadwerkelijk nodig?

#### Structure
* Decomposition (3): Er wordt hier en daar nog een stukje code herhaalt (bijvoorbeeld definities van DOM en url in main en de functie scrape_heat_page).
* Modularization (3): De header-extract functie is niet de allermooiste oplossing voor het probleem, maar zou wel al een stukje compacter kunnen worden gemaakt. Verwerk bijvoorbeeld de if block onderaan in het stuk code daarboven.

## Review 21/01/2015
`George`

#### Documentation
* Names(3): Duidelijke namen.
* Headers(3): Duidelijk, maar te uitgebreid
* Comments(3.5): Geregeled en gestructureerd

#### Presentation
* Layout(2.5): Alles staat in functies, is dit nodig? 
* Formatting(3):

#### Algorithms
* Flow(3):
* Expressions(3):

#### Structure
* Decomposition(2): Stukken code kunnen worden overgenomen met een simpele loop. 
* Modularization(3): Qua modulaire code zijn de functies erg goed. Niet altijd altijd zijn de parameters duidelijk

## Review 28/01/2015
`Sofia Tilon`

#### Documentation
* Names: (3) Duidelijk maar soms wat lang
* Headers: (3) Headers geven de functie van een module goed aan
* Comments: (2/3) De comments zijn vrij regelmatig en lezen prima. Sommige stukken missen er comments.

#### Presentation
* Layout: (3) Duidelijke structuur die makkelijk door code heen leest
* Formatting: (3) Indents/line breaks en spacing is overal op een zelfde manier gebruikt 

#### Algorithms
* Flow: (2-3) Simple, aantal uitzonderingen maar weinig. 
* Expressions: (3) Data types zijn duidelijk, expressions ook. Weinig omslachtige functionaliteit.

#### Structure
* Decomposition: (3) Aantal "routines" voeren erg veel uit- en er worden een aantal variablen gedeeld.
* Modularization: (4) Duidelijk opgedeeld in modules die verschillende functies binnen de code aanduiden.


