
  
 
 
 
 
 
 
 
 
 


Llecoop - Sistema de comandes online per socis
Requeriments i disseny de software
VERSIÓ 1 - 9 d'agost de 2024


  
 


1. INTRODUCCIÓ
1.1. Propòsit
Aquest document s'ha creat per descriure el disseny del sistema proposat per al tauler d'administració de Llecoop. El destinatari d'aquest document és de naturalesa tècnica. 
El document proporciona una descripció dels requisits, l'arquitectura del sistema, el programari, el disseny de la base de dades i la seguretat.
1.2. Públic
Tots els implicats en el projecte: dissenyadors, desenvolupadors, propietaris de productes.

2. REQUISITS EMPRESARIALS/USUARI
Característiques d'alt nivell del sistema. Descriu què haurà de fer el sistema i els actors.
2.1. Descripció
Es tracta de un control de gestió online per productes, comandes, socis per la cooperativa de consum ecològic i de proximitat El Llevat.
2.2. Actors
Només els usuaris elegibles poden accedir als continguts de l'aplicació.
Hi ha tres tipus d'actors elegibles:
Superadministrador: gestor de tots els continguts del sistema i de tots els usuaris del sistema.


Administrador: gestor de tots els continguts del sistema i de tots els socis del sistema.


Soci: usuaris amb accés a les seves dades i comandes.



3. REQUISITS FUNCIONALS

fase 1 fase 2


Gestió i accions d'Usuaris

USU01: El sistema ha de permetre als administradors crear i desactivar comptes de soci. La creació serà bàsica, només nom i email i la responsabilitat per completar-ho serà del soci.


USU02: El sistema ha de permetre als usuaris iniciar sessió i tancar sessió amb el seu nom d'usuari i contrasenya.


USU03: El sistema ha de permetre als usuaris veure i editar el seu perfil, incloent la seva informació personal i la contrasenya.


USU04: El sistema ha de permetre als administradors veure l'historial d'activitat dels socis, incloent les comandes realitzades.


Catàleg de Productes

PRO01: El sistema ha de permetre als administradors afegir, editar, eliminar i desactivar productes del catàleg.


PRO02: El sistema ha de permetre als administradors organitzar els productes en categories i assignar etiquetes.


PRO03: El sistema ha de permetre als socis veure la llista de productes disponibles, amb la seva descripció, categoria, etiquetes, preu i disponibilitat.


PRO04: El sistema ha de permetre als socis filtrar i ordenar la llista de productes per categoria, etiqueta i text de cerca.


Etiquetes de Producte
LAB01: El sistema ha de permetre als administradors crear, editar i eliminar etiquetes per als productes.


LAB02: El sistema ha de permetre als administradors assignar múltiples etiquetes a cada producte per millorar la classificació i la búsqueda.


Gestió de Categories
CAT01: El sistema ha de permetre als administradors crear, editar i eliminar categories per organitzar els productes.


CAT02: El sistema ha de permetre als administradors assignar productes a diverses categories i gestionar la seva visualització en el catàleg.


Gestió de Comandes

ORD01: El sistema ha de permetre als administradors activar o desactivar la finestra de comandes setmanalment.


ORD02: El sistema ha de enviar un correu electrònic automàticament a tots els socis quan la finestra de comandes s'activi cada setmana.


ORD03: Quan la finestra de comanda estigui activa, el sistema ha de permetre als socis afegir productes a la seva cistella de la compra i ajustar la quantitat desitjada.


ORD04: El sistema ha de permetre als socis realitzar comandes amb els productes de la seva cistella de la compra.


ORD05: El sistema ha de permetre als administradors veure i gestionar les comandes realitzades pels socis.


ORD06: El sistema ha de permetre als administradors ajustar les comandes fetes pels socis en cas de falta de stock o variacions en la quantitat disponible.


ORD07: El sistema ha de generar una comanda definitiva amb les quantitats i preus aplicats en la preparació de la mateixa.


ORD08: El sistema ha de generar una comunicació via email als socis amb la comanda definitiva.


Informes i Estadístiques
REP01: El sistema ha de permetre als administradors generar informes sobre les comandes realitzades, incloent dades com el nombre de comandes I productes més venuts.


Gestió de Comunicacions
COM01: El sistema ha de permetre als administradors enviar comunicacions als socis, com ara notificacions sobre canvis en l'estat de les comandes o novetats en el catàleg de productes.

4. REQUISITS NO FUNCIONALS
Rendiment

 RNF01: El sistema ha de ser responsive i carregar ràpidament, amb un temps de resposta màxim de 2 segons per a la majoria de les operacions.


RNF02: El sistema ha de ser capaç de gestionar un gran nombre d'usuaris i comandes concurrents sense degradació del rendiment.

Seguretat

RNF03: El sistema ha de protegir la informació dels usuaris mitjançant contrasenyes encriptades i un sistema d'autenticació segur.


RNF04: El sistema ha de complir amb la normativa de protecció de dades aplicable.

Usabilitat

RNF05: El sistema ha de ser fàcil d'usar i navegar, amb una interfície intuïtiva i accessible.


