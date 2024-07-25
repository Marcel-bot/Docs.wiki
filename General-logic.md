# Introducere

Chiar dacă codul din Marcel este ceea ce îi permite să efectueze diverse sarcini, a fost nevoie de multă gândire și planificare înainte de a scrie acel cod. Această pagină explică cum funcționează cele mai importante caracteristici ale lui Marcel, cum ar fi:
- Cinematica inversă
- Direcția diferențială
- Sistemul de evenimente
- Detectarea schimbărilor video și procesarea imaginii
- Detectarea schimbărilor audio și STT
- Procesarea textului, modelele de chat și TTS
- Salvarea instanțelor

# Cinematica inversă

Cinematica inversă în Marcel este utilizată pentru a controla poziția brațului. Se rezumă la găsirea poziției cotului la intersecția cercului determinat de cele două sfere formate de cele două segmente ale brațului și punctele de origine și destinație. Pentru mai multe informații și un document care detaliază matematica, puteți consulta [Documentația noastră](https://github.com/Marcel-bot/Docs/blob/main/math/Hands%20Inverse%20Kinematics/Hands%20Inverse%20Kinematics.pdf).

# Direcția diferențială

Direcția diferențială este utilizată pentru a controla modul în care robotul se deplasează folosind roțile sale. Se încearcă transformarea unor parametri de intrare precum viteza și direcția în numere care reprezintă viteza pe care ar trebui să o aibă fiecare roată. Pentru mai multe informații și un document care detaliază matematica, puteți consulta [Documentația noastră](https://github.com/Marcel-bot/Docs).

# Sistemul de evenimente și acțiuni

Putem imagina toate obiectele funcționale din lume ca făcând același lucru: primind intrări și executând acțiuni pe baza acestor intrări pentru a crea ieșiri (rezultate). Acest lucru este adevărat nu doar pentru funcțiile simple din programare, ci pentru orice! Chiar și oamenii sunt, în esență, mașini care primesc tot felul de intrări olfactive, vizuale, auditive, tactile, gustative și multe altele pentru a produce ieșiri, cum ar fi deplasarea, vorbirea, interacțiunea cu lumea etc. Într-un mod similar, robotul umanoid Marcel poate primi informații video, audio și de distanță prin senzorii ultrasonici și le poate folosi pentru a crea ieșiri, cum ar fi afișarea pe ecranul ochilor, mișcarea mâinilor, mișcarea corpului, rotirea capului, producerea de sunete, dar și executarea de comenzi și programarea de evenimente, două modalități prin care Creierul poate comunica cu sine însuși și procesa mai bine.

## Acțiuni
Acțiunile sunt, de departe, cel mai important lucru pe care Marcel îl poate face, deoarece pot influența lumea din jurul lor. Acțiunile pot fi împărțite în diferite categorii:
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

Fiecare este declanșată folosind comenzi adecvate, așa cum este descris în secțiunea Embedded din Wiki.

### Programare acțiuni
Programarea acțiunilor înseamnă programarea unei acțiuni pentru viitor. Acțiunile pot fi compuse. Acțiunile pot, de asemenea, să ruleze în grupuri ca fire de execuție și fie să aștepte ca următoarea să se termine, fie să se execute imediat.

# Detectarea schimbărilor video și procesarea imaginii

# Detectarea schimbărilor audio și STT

# Procesarea textului, modelele de chat și TTS

# Salvarea instanțelor

- Mișcări și acțiuni
- Chat-uri și acțiuni de mediu
- Fotografii
