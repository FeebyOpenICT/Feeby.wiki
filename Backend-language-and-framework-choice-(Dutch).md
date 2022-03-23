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

Ik heb uiteindelijk de volgende resources gebruikt om een keuze te maken tussen de frameworks:

* [https://analyticsindiamag.com/django-vs-flask-vs-fastapi-a-comparative-guide-to-python-web-frameworks/](https://analyticsindiamag.com/django-vs-flask-vs-fastapi-a-comparative-guide-to-python-web-frameworks/)
* [https://www.section.io/engineering-education/choosing-between-django-flask-and-fastapi/](https://www.section.io/engineering-education/choosing-between-django-flask-and-fastapi/)
* [https://learn.vonage.com/blog/2021/08/10/the-ultimate-face-off-flask-vs-fastapi/](https://learn.vonage.com/blog/2021/08/10/the-ultimate-face-off-flask-vs-fastapi/)
* [https://www.quora.com/Is-FastAPI-competitor-of-Django-or-more-of-Flask-Will-it-become-the-most-preferred-python-framework-and-overtake-Django-also-Will-FastAPI-stop-the-switching-of-companies-from-python-to-Go-lang](https://www.quora.com/Is-FastAPI-competitor-of-Django-or-more-of-Flask-Will-it-become-the-most-preferred-python-framework-and-overtake-Django-also-Will-FastAPI-stop-the-switching-of-companies-from-python-to-Go-lang)


FastAPI wordt bij [Microsoft](https://github.com/tiangolo/fastapi/pull/26) en bij [Netflix](https://netflixtechblog.com/introducing-dispatch-da4b8a2a8072) gebruikt. Verder biedt het ook een zeer [snel](https://fastapi.tiangolo.com/benchmarks/) framework. FastAPI biedt ook een heleboel extra dingen zoals auto validation van json-body, auto docs met openapi en geweldige documentatie die gemakkelijk is voor een onervaren developer om mee te leren.

Vandaar dat ik uiteindelijk heb gekozen voor FastAPI. Omdat wij onze frontend apart in NUXT gingen maken en wij een complexe backend gaan maken waar veel in gebeurt met onze postgres database. 

