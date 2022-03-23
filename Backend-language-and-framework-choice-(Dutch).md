Om mijn keuze van een backend en framework te onderbouwen heb ik het volgende overzicht gemaakt:

De Backend moet aan een paar eisen voldoen:
1. De taal is makkelijk en snel om in te schrijven.
2. De taal is bekend onder Open-ICT studenten zodat toekomstige projectleden dit project gemakkelijk voort kunnen zetten.
3. De taal heeft minstens een goede backend framework 
4. De taal heeft minstens een goede ORM om communicatie met de database gemakkelijk te maken.
5. De taal hoeft niet de snelste te zijn, echter niet te traag. De snelle servers van vandaag zullen snel genoeg zijn om de slack op te kunnen pakken van de taal/ framework.
6. De taal en framework moeten production ready zijn. 
7. De taal en framework moeten goede documentatie hebben.
8. De taal en framework moeten makkelijk in containers te runnen zijn.

Na al deze eisen langs te lopen en bekende talen en frameworks uit te zoeken ben ik op de volgende talen/ frameworks uitgekomen:

| Naam | Python (FastAPI) | Python (Django) | Python (Flask) | Java (SpringBoot) |
|-|-|-|-|-|
| Makkelijk en snel om in te schrijven | 1 | 1 | 1 | 0 |
| Bekend onder Open-ICT studenten | 1 | 1 | 1 | 0 |
| Taal heeft minstens 1 goede ORM | 1 | 1 | 1 | 1 |
| Taal en framework prod ready | 1 | 1 | 1 | 1 |
| Taal en framework hebben goeie documentatie | 1 | 1 | 1 | 1 |
| Taal en framework zijn makkelijk in containers te runnen | 1 | 1 | 1 | 1 |

Java viel bij mij er al snel af, mede omdat ik de taal nog niet kan en niet de tijd/ zin had om de taal te leren. De keuze bleef dus uiteindelijk bij een van de Python frameworks. 

FastAPI wordt bij [Microsoft](https://github.com/tiangolo/fastapi/pull/26) en bij [Netflix](https://netflixtechblog.com/introducing-dispatch-da4b8a2a8072) gebruikt. Verder biedt het ook een zeer [snel](https://fastapi.tiangolo.com/benchmarks/) framework. FastAPI biedt ook een heleboel extra dingen zoals auto validatie van body, auto docs met openapi en geweldige documentatie.

