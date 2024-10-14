# Descriere

Aplicația MARCEL este o interfață interactivă prin intermediul căreia utilizatorul poate monitoriza și interacționa cu robotul MARCEL.

Aceasta permite interacționarea cu serviciile ce se ocupă de:

- Mișcarea prin intermediul roților
- Mișcarea mâinilor și a capului
- Feedback vizual prin intermediul ochilor
- Comunicare vocală / prin text
- Gestionarea camerelor și detecție
- Debug
- Setări de bază

# Tehnologii

Aplicația este realizată în framework-ul Electron folosind NextJS cu TypeScript. Stilizarea este realizată folosind Tailwind CSS, iar animațiile sunt făcute cu Framer Motion. Aplicația utilizează ca biblioteci de componente NextUI și ShadCN.

# Structură

Scheletul paginii este format din 2 bucăți, bara laterală și conținutul principal.

## Bara laterală

![image](https://github.com/user-attachments/assets/e1b098f0-73fe-4239-aca4-89fdbaa4daf9)

Bara conține 3 părți:

### Navigație

Secțiunea de navigație facilitează navigarea printre diferite taburi ale aplicației

![image](https://github.com/user-attachments/assets/1fdea04c-7183-4a40-9b10-65da82dfc3ba)

### Acțiuni rapide

Secțiunea de acțiuni rapide prezintă câteva butoane pentru acțiuni ce trebuie făcute rapid și des. Prin intermediul acestei secțiuni, utilizatorul poate să:

- Pornească / oprească microfonul
- Pornească / oprească difuzorul lui MARCEL

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/72cbfc3d-38c3-45c3-89f3-cbd4a5c17e74/b1801970-270e-4a09-957d-296b8807018e/image.png)

### Acțiuni speciale

![image](https://github.com/user-attachments/assets/9d209c47-93ed-4e1c-99b4-9d9d90e2351e)

Acțiunile speciale reprezintă două tab-uri speciale prin intermediul cărora utilizatorul poate accesa anumite facilități administrative. Printre acestea se numără:

![image](https://github.com/user-attachments/assets/c7a909fd-ad59-46d4-a3f3-d116648ca611)

- Interfața de debug
- Pagina de setări

## Conținut

Conținutul principal variază în funcție de pagină și este împărțit după cum urmează:

- Dashboard
- Chat
- Eyes
- Vision
- Movement
- Gesture
- Debug
- Settings

Toate paginile sunt formate din unul sau mai multe componente funcționale pe care le vom numi în continuare widget-uri

### Dashboard

Dashboard este o pagină generală menită să faciliteze acces rapid la diferitele funcționalități ale lui MARCEL. 

![image](https://github.com/user-attachments/assets/4f7ee8ce-c448-4e96-82ec-dbc9cc378440)
Pagina conține 5 widget-uri des accesate, după cum urmează:

- Chat - folosit pentru a vizualiza conversația curentă cu MARCEL și pentru a transmite mesaje text

![image](https://github.com/user-attachments/assets/478fa01b-a548-4acd-946a-c41fc30517a5)

- Bara de sunet - indică faptul și modul în care MARCEL vorbește

![image](https://github.com/user-attachments/assets/7e9c35ca-c69d-44aa-b717-28eec5c3b4ce)

- Meniul de acțiuni - reprezintă o colecție de acțiuni des folosite manual de către utilizator pentru accesare rapidă

![image](https://github.com/user-attachments/assets/c8193349-ea3b-4b00-972c-25f4e4c64c07)

- Camera - ce vede MARCEL
- Consola - este o interfață de debug rapidă și afișează log-uri

![image](https://github.com/user-attachments/assets/cad2578e-2f08-43a2-9912-1e18daec581a)

### Chat

Chatul permite utilizatorului să controleze modul în care MARCEL se comportă în conversație, precum și să controleze audio-ul și gestionarea conversației:

![image](https://github.com/user-attachments/assets/fc64c757-86ee-435b-bac1-f70b345541d3)

- Chat
    - Permite utilizatorului să comunice cu MARCEL fie ca Sistem, Utilizator sau Bot, în funcție de modul selectat. MARCEL va răspunde doar comenzilor de la Utilizator
- Încărcare, Ștergere, Salvare conversație
    - Permite utilizatorului să gestioneze conversațiile
- Intrare / ieșire audio
    - Afișează audio-ul de intrare și ieșire și gestionează volumul
- Setări model
    - Controlează limba și modelul de chat pentru MARCEL

### Debug

![image](https://github.com/user-attachments/assets/7cd7f73e-d4ff-4e17-9545-817742cf6347)

Pagina Debug este destinată depanării în interacțiunea cu MARCEL. Prezintă mai multe ferestre terminale:

- Terminal
    - Un terminal Linux la care MARCEL are acces constant și poate executa orice dorește
- Consolă serială - Mână
    - Ieșirea UART a ESP32 care gestionează mișcarea mâinii
- Consolă serială - Ochi
    - Ieșirea UART a ESP32 care gestionează afișajul ochilor
- Jurnale
    - Afișează jurnalele lui MARCEL, toate evenimentele declanșate, practic un istoric mare

### Eyes

Pagina eyes oferă utilizatorilor posibilitatea de a selecta și afișa emoții vizuale predefinite, cum ar fi fericirea, tristețea, surpriza și furia. Utilizatorii pot încărca imagini personalizate (în formate precum JPEG și PNG) care vor fi afișate pe cele două ecrane rotunde ale robotului, cu opțiunea de a le ajusta pentru a se potrivi formatului ecranelor. Aplicația permite sincronizarea celor două ecrane pentru a afișa aceeași imagine sau emoție pe ambele ecrane simultan, oferind și control independent pentru fiecare ecran în parte.

Interfața aplicației este intuitivă și organizată în secțiuni dedicate pentru emoții și imagini. Secțiunea "Emoții" afișează o listă de emoții predefinite cu o previzualizare a fiecăreia. De asemenea, utilizatorul poate vizualiza conținutul curent al ochiilor

### Vision

Pagina **Vision** din aplicația lui Marcel permite utilizatorilor să acceseze fluxul video în timp real prin cele două camere ale robotului. Funcționalitatea principală a acestei pagini este aplicarea de overlay-uri care facilitează detectarea în timp real a elementelor din mediul înconjurător. Utilizatorii pot activa detecții precum: detectarea umană, detectarea facială, detectarea mâinilor și detectarea obiectelor.

De asemenea, aplicația oferă opțiunea de stratificare a diferitelor tipuri de detecții. Astfel, utilizatorii pot vizualiza simultan mai multe tipuri de informații suprapuse peste fluxul video, oferindu-le o imagine completă a mediului și a interacțiunilor.

### Movement

Pagina **Movement** din aplicația lui Marcel oferă utilizatorilor posibilitatea de a vizualiza și controla mișcările robotului prin intermediul roților sale. Aceasta permite ajustarea vitezei roților, oferind un control precis al deplasării robotului în diverse direcții. Utilizatorii pot monitoriza în timp real parametrii de mișcare și efectua ajustări rapide, asigurând o navigare fluidă și personalizată în funcție de nevoi.

### Gesture

Pagina **Gesture** din aplicația lui Marcel este responsabilă de controlul mișcărilor capului și ale mâinilor robotului, oferind utilizatorilor un grad ridicat de personalizare și flexibilitate. Utilizatorii pot seta puncte specifice în spațiu la care mâinile robotului trebuie să ajungă, ceea ce permite un control foarte precis al poziționării. Această funcționalitate este esențială pentru sarcini care necesită coordonare și acuratețe în mișcări.

Pe lângă controlul manual al mișcărilor, aplicația include și posibilitatea de a crea **motion-uri**. Acestea sunt secvențe predefinite de mișcări care pot fi repetate sau declanșate automat, fiind utile în scenarii în care sunt necesare mișcări standardizate sau acțiuni recurente. Motion-urile pot fi configurate și salvate, astfel încât utilizatorul să le poată folosi ulterior fără a trebui să seteze manual fiecare punct sau gest. Această funcționalitate permite o utilizare eficientă și rapidă a mișcărilor complexe sau repetitive.

### Settings

Pagina de settings permite modificarea anumitor constante / moduri de funcționare ale lui Marcel