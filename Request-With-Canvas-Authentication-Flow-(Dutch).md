**Id.**: 2

**Naam**: Request maken met canvas authenticatie

**Actoren**: Gebruikers

**Beschrijving**: Gebruiker maakt een request naar het systeem en het systeem verifieert de gebruiker tegen canvas

**Preconditie**: Gebruiker is ingelogd op de Feeby tool en heeft een JWT-token die die mee geeft in de Authorization header

1. Gebruiker maakt een request naar het systeem
2. Als er geen JWT Bearer token in de authorization header is
    1. Systeem geeft 401 foutmelding
    2. Systeem gaat verder met stap 3
3. Systeem decodeert JWT bearer token
4. Als JWT-token niet geldig is
    1. Systeem geeft 401 foutmelding
    2. Systeem gaat verder met stap 5
5. Systeem checkt gebruikers rollen in JWT-token tegen call's toegestane rollen
6. Als geen rollen van de JWT-token in de toegestane rollen terug te vinden zijn
    1. Systeem stuurt 403 foutmelding naar gebruiker
    2. Systeem gaat door naar stap 7
7. Systeem gebruikt access token van JWT-token om request naar canvas /api/v1/users/self te maken
8. Als request foutmelding geeft
    1. Systeem stuurt foutmelding van canvas door naar de gebruiker
    2. Systeem gaat door met stap 9
9. Systeem vergelijkt JWT-token canvas_id met ontvangen user data id
10. Als id's niet overeenkomen
    1. Systeem stuurt 401 foutmelding naar gebruiker
    2. Systeem gaat door met stap 11
11. Systeem haalt gebruiker op uit de database aan de hand van JWT-token canvas_id
12. Systeem checkt of gebruiker gedeactiveerd is
    1. Systeem stuurt 403 foutmelding dat gebruiker gedeactiveerd is
    2. Systeem gaat door met stap 13
13. Systeem geeft huidige gebruiker door aan de call en gaat door met de call

 