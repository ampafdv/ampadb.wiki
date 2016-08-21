# Crear un administrador
Per crear un nou usuari administrador cal entrar com un administrador existent i anar a **Usuaris** &rarr; **Nou administrador**.

# Crear un nou curs
La base de dades s'organitza en forma d'arbre, on cada curs conté diverses classes, i cada classe diversos alumnes, de forma que cal un curs per crear una classe i un alumne.

Per crear un curs, vés a **Cursos i classes** &rarr; **Nou curs**.
- *Nom*: el nom del curs de forma llegible (ex. `1er ESO`).
- *Id interna*: un *slug* (text només amb lletres, dígits, guions i guions baixos) de fins a 20 caràcters que identifica la classe (ex. `1ESO`). Ha de ser únic i no es pot canviar
- *Ordre*: com s'ha d'ordenar el curs (`1` per a 1er ESO, `2` per 2on, `5` per a 1er Batx...)

# Crear una nova classe
Per crear una classe, vés a **Cursos i classes** &rarr; &lt;Curs&gt; **Nova classe**.

# Afegir un nou alumne
Per afegir un alumne, vés a **Cursos i classes** &rarr; &lt;Classe&gt; &rarr; **Nou alumne**.
- *Nom* i *Cognoms*. Limitats a 255 caràcters cadascun. [OBLIGATORI]
- *Classe*: la classe a la que pertany l'alumne. Per canviar la classe, s'ha de clicar la classe corresponent a **Cursos i classes**.
- *Data de naixement*. En format ISO (YYYY-MM-DD). Per exemple: 1 de gener del 2000 = 2000-01-01. Es pot introduir en altres formats (ex. 1/1/2000), i seran transformats a format ISO. [OBLIGATORI]
- *Correu alumne*, *Correu pare*, *Correu mare*. Els correus es comproven pel format (ex. `@ex.` falla, `a@example.com`, no). No s'envien correus de comprovació.
- *Telèfon pare*, *Telèfon mare*. També es comproven pel format.
- *Compartir*. Si l'usuari vol compartir les seves dades. Si es marca, altres alumnes poden veure les dades. Si un usuari que comparteix mira la llista de la classe, veurà la seva entrada en gris; si no comparteix, no veurà la seva entrada. L'administrador pot veure totes les entrades, però les que no es comparteixin apareixeran en gris.

# Crear un nou usuari
Els usuaris no administradors han de tenir un usuari associat. Es creen a **Cursos i classes** &rarr; &lt;Classe&gt; &rarr; **Crear** (a la columna **Usuari** de l'alumne).
- *Alumne*: L'alumne enllaçat. Al igual que *Classe* al formulari de nou alumne, és només informatiu.
- *Nom d'usuari*: El nom d'usuari de l'alumne. No es pot canviar desprès. Per defecte, és `<inicial del nom>.<cognoms en minúscules i sense espais>`.
- *Codi*: Un codi de sis dígits que s'utilitzarà al registre de l'usuari. Si es deixa en blanc, es generarà un automàticament. Es pot veure a la pàgina **Usuaris**.

## Registrar-se com a usuari
Quan s'ha creat l'usuari, aquest ha de registrar-se (hi ha un enllaç a la pàgina d'entrada, has de sortir si ja has entrat com administrador) amb el nom d'usuari i el codi, i haurà d'entrar una contrasenya.