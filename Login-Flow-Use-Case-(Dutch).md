**Id.** : 1

**Naam** : Inloggen op de tool

**Actoren** : Gebruikers

**Beschrijving** :

De gebruiker klikt op de Feeby link binnen canvas en gaat door de login flow tot de homepagina.

**Preconditie** : Gebruiker is ingelogd op canvas en de Feeby LTI-tool is geïnstalleerd binnen de canvas cursus

1. De gebruiker klikt op Feeby
2. Canvas stuurt een LTI launch request naar systeem
3. Als Feeby niet als public geïnstalleerd is
    1. Systeem geeft foutmelding
    2. Systeem gaat verder met stap 4
4. Systeem verifieerd LTI-launch oauth1 request
5. Als LTI-launch request niet authentiek is
    1. Systeem geeft foutmelding
    2. Systeem gaat verder met stap 6
6. Als gebruiker jwt token in cookies meegeeft
    1. Systeem stuurt gebruiker naar homepagina
    2. Systeem gaat door met stap 7
7. Systeem maakt jwt token met canvas\_id, canvas\_email en fullname
8. Systeem zet de jwt cookie op de browser van de gebruiker
9. Systeem stuurt gebruiker door naar Oauth2 login flow
10. Als gebruiker tool toestemming geeft
    1. Canvas stuurt gebruiker door naar callback van systeem
    2. Systeem geeft foutmelding
11. Systeem ontvangt credentials van gebruiker met JWT-token
12. Systeem request access en refresh tokens van Canvas
13. Als access en refresh token succesvol ontvangen zijn door systeem
    1. Systeem gaat door met stap 14
    2. Systeem geeft foutmelding
14. Systeem voegt access en refresh token toe aan JWT-token
15. Systeem roept gebruiker op in database aan de hand van canvas\_id uit JWT-token
16. Als gebruiker in database al bestaat
    1. Systeem gaat door met stap 17
    2. Systeem maakt een nieuwe gebruiker aan in de database met alle rollen uit de JWT-token
17. Systeem zet de JWT-cookie bij de gebruiker met de nieuwe access en refresh token
18. Systeem stuurt de gebruiker door naar de homepagina