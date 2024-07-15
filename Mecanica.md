## Design Structural

Cadrul bazei este realizat din țeavă rectangulară de oțel și sudată în formă octagonală. Acest cadru este acoperit în partea de sus cu o placă de aluminiu, iar pe laterale cu panouri printate 3D. Am ales oțelul datorită necesității unei structuri rigide și rezistente, iar panourile au fost printate 3D pentru a evita utilizarea unei mașini CNC pentru găurirea acestora.

![Cadru](https://github.com/Marcel-bot/Docs/blob/main/Gallery/Marcel%20Cadru.jpg)

Partea superioară este integral printată 3D și construită în jurul unei piese structurale care se ocupă de suspendarea corpului și montarea capului și a brațelor. Corpul este printat 3D deoarece acesta este unul dintre puținele procese de fabricație la îndemâna noastră care ne permite să realizăm forme complexe.

![Head](https://github.com/Marcel-bot/Docs/blob/main/Gallery/Head%20good.png)

Zona abdominală este o carcasă printată 3d și este acoperită cu 

## Actuatori

Robotul este acționat electric și include:

- 2 motoare pas cu pas Nema 23
- 10 servomotoare MG966R
- 4 servomotoare MG90S

### Motoare Pas cu Pas Nema 23

Motoarele Nema 23 sunt utilizate pentru acționarea bazelor mobile ale robotului. Aceste motoare sunt alese datorită cuplului lor ridicat și preciziei în poziționare, esențiale pentru o mișcare controlată și stabilă. Motoarele pas cu pas permit controlul precis al poziției, vitezei și accelerației prin comenzi digitale.

![Wheel assembly](https://github.com/Marcel-bot/Docs/blob/main/Gallery/Wheel%20assembly.png)

### Servomotoare MG966R și MG90S

Servomotoarele MG966R sunt utilizate în articulațiile brațelor robotului, oferind cuplu mare și stabilitate necesară pentru manipularea obiectelor. Aceste servomotoare sunt esențiale pentru mișcările complexe și precise ale brațelor. Servomotoarele MG90S, mai mici și mai ușoare, sunt folosite pentru mișcările care necesită mai puțină forță, cum ar fi încheietura și clesoștele robotului.

![arm](https://github.com/Marcel-bot/Docs/blob/main/Gallery/Marcel%20Arm.jpg)
## Mișcare

Brațele robotului prezintă fiecare 5 grade de libertate, fiind controlate cu ajutorul cinematicii inverse. Aceasta metodă permite calcularea unghiurilor articulațiilor necesare pentru a poziționa capătul brațului într-o locație specifică în spațiu. Aceste grade de libertate oferă brațelor o gamă largă de mișcări, incluzând rotații și translații complexe.

Capul robotului are 2 grade de libertate, permițând mișcări de rotație pe axa x si y. Aceste mișcări sunt controlate prin servomotoare, oferind flexibilitatea necesară pentru interacțiuni și exprimare.

Pentru a asigura durabilitatea și stabilitatea încheieturilor, sunt utilizați rulmenți 625ZZ pentru a susține și stabiliza servomotoarele. Acești rulmenți nu doar că preiau sarcinile mecanice, dar reduc și frecarea, asigurând mișcări fluide și precise.

## Mobilitate

Robotul are o bază mobilă, acționată de motoarele pas cu pas și funcționează pe baza direcției diferențiale. Această metodă implică controlul vitezei fiecărui motor individual pentru a permite rotația și deplasarea robotului. Baza mobilă este esențială pentru deplasarea autonomă a robotului într-un mediu variat, permițând navigația precisă și evitarea obstacolelor.

Direcția diferențială permite robotului să facă viraje prin varierea vitezei de rotație a roților de pe fiecare parte a bazei. Aceasta oferă o manevrabilitate excelentă și abilitatea de a se roti pe loc, ceea ce este crucial pentru operarea în spații restrânse.

## Alimentare

Robotul poate funcționa atât conectat la priză, cât și pe baterii, asigurându-i flexibilitate și adaptabilitate în diverse situații.

### Alimentare de la Priză

În modul legat la priză, robotul este alimentat de o sursă de 24V 10A. Această sursă de alimentare este ideală pentru scenarii staționare, cum ar fi atunci când robotul servește la recepția unui hotel sau într-un punct fix de lucru. Sursa de 24V 10A furnizează o putere constantă și suficientă pentru toate componentele robotului, asigurând funcționarea continuă fără întreruperi.

### Alimentare pe Baterii

Pentru situațiile în care este necesară mobilitatea, robotul este alimentat de un acumulator format din celule 18650, configurat într-o structură de 7s 5p. Aceasta înseamnă că bateriile sunt aranjate în 7 seturi de câte 5 celule paralele, oferind un echilibru optim între tensiune și capacitate.

- **Tensiune**: Configurația 7s (7 celule în serie) oferă o tensiune nominală de 25.2V (3.6V per celulă), compatibilă cu cerințele robotului.
- **Capacitate**: Aranjamentul 5p (5 celule paralele) crește capacitatea totală a bateriei, asigurând o durată de funcționare extinsă atunci când robotul este în mișcare.

### Avantajele Sistemului Dual de Alimentare

- **Flexibilitate**: Robotul poate comuta între alimentarea de la priză și cea pe baterii, în funcție de necesități.
- **Continuitate**: În cazul întreruperii alimentării de la priză, robotul poate continua să funcționeze pe baterii, asigurând o operare neîntreruptă.
- **Eficiență**: Alimentarea de la priză este utilizată în scenarii unde mobilitatea nu este esențială, economisind ciclurile de încărcare ale bateriilor.

Prin utilizarea unui sistem dual de alimentare, robotul își mărește versatilitatea și poate opera eficient atât în medii fixe, cât și în cele care necesită mobilitate.

## Eficiența în Construcție

Eficiența în construcția robotului a fost un aspect important, reflectându-se în toate etapele de design și asamblare.

### Design Modular

- **Flexibilitate și Ușurință în Asamblare**: Designul modular permite ca fiecare componentă să fie construită, testată și modificată independent. Acest lucru a fost foarte important în perioada de prototipare în care trebuia să printăm anumite componente înainte ca tot modelul sa fie gata.
- **Adaptabilitate**: Componentele modulare pot fi înlocuite sau actualizate ușor, oferind posibilitatea de a integra noi tehnologii fără a reconstrui întregul sistem. Acest lucru s-a dovedit important cand am actualizat modelul mâinilor.

### Utilizarea Tehnologiei de Printare 3D

- **Reducerea Costurilor**: Printarea 3D a panourilor laterale și a corpului a permis evitarea costurilor ridicate asociate cu prelucrarea CNC și alte metode tradiționale de fabricație.
- **Complexitate a Formelor**: Printarea 3D oferă posibilitatea de a crea forme complexe și personalizate, esențiale pentru funcționalitatea și estetica robotului, fără a necesita scule speciale.
- **Prototipare Rapidă**: Permite testarea și modificarea rapidă a componentelor, accelerând ciclul de dezvoltare.