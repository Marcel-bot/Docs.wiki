Atunci când spunem „Creierul” lui Marcel, ne referim la totalitatea algoritmilor și modelelor de AI ce îi permit lui MARCEL să interacționeze cu lumea din jur în mod direct sau indirect în mod **fizic**, oferind o experiență cât mai umană. Aici se încadrează:

- Modele de detecție
- Modele de generate text de tip LLM
- Modele multimodale cu capacități de viziune și descriere
- Modele audio de tip Text To Speech sau Speech To Text
- Algoritmi ce facilitează interacționarea între toate cele menționate mai sus

# Sistemul de evenimente și acțiuni

Putem imagina toate obiectele funcționale din lume ca făcând același lucru: primind intrări și executând acțiuni pe baza acestor intrări pentru a crea ieșiri (rezultate). Acest lucru este adevărat nu doar pentru funcțiile simple din programare, ci pentru orice! Chiar și oamenii sunt, în esență, mașini care primesc tot felul de intrări olfactive, vizuale, auditive, tactile, gustative și multe altele pentru a produce ieșiri, cum ar fi deplasarea, vorbirea, interacțiunea cu lumea etc. Într-un mod similar, robotul umanoid Marcel poate primi informații video, audio și de distanță prin senzorii ultrasonici și le poate folosi pentru a crea ieșiri, cum ar fi afișarea pe ecranul ochilor, mișcarea mâinilor, mișcarea corpului, rotirea capului, producerea de sunete, dar și executarea de comenzi și programarea de evenimente, două modalități prin care Creierul poate comunica cu sine însuși și procesa mai bine.

## Acțiuni

Acțiunile sunt, pe departe, cel mai important lucru pe care Marcel îl poate face, deoarece pot influența lumea din jurul lor. Acțiunile pot fi împărțite în diferite categorii:

- Interacțiune
- Programare acțiuni
- Executare (executarea comenzilor într-un terminal bash)
- Callback (marcarea oricărei acțiuni ca având nevoie de postprocesare și apelarea LLM cu aceasta și ieșirile anterioare)

### Interacțiune

Interacțiunea înseamnă utilizarea unei piese de hardware în orice mod pentru a interacționa cu lumea.
Există mai multe tipuri de interacțiuni:

- Vorbire
- Mișcarea mâinilor
- Mișcarea corpului
- Rotirea gâtului
- Afișarea pe ecranul ochilor
- Analizarea imaginii din cameră

Fiecare este declanșată folosind comenzi adecvate, așa cum este descris în secțiunea Embedded din Wiki.

### Programare acțiuni

Programarea acțiunilor înseamnă programarea unei acțiuni pentru viitor. Acțiunile pot fi compuse. Acțiunile pot, de asemenea, să ruleze în grupuri ca fire de execuție și fie să aștepte ca următoarea să se termine, fie să se execute imediat.