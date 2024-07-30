### Descriere

Aplicația MARCEL este o aplicație desktop destinată controlului robotului umanoid MARCEL. Are 6 pagini principale (**Acasă**, **Debug**, **Cameră**, **Chat**, **Mâini**, **Ochi**), fiecare controlând o anumită caracteristică.

### Tehnologii


- NextJS
- React
- Tailwind
- Electron

## Pagini

### **Home**

![Untitled](https://github.com/user-attachments/assets/e2377884-3a7e-4fa2-b01a-eeadcd0712d2)

### Home

Home este destinată utilizatorului pentru a interacționa rapid cu MARCEL. Prezintă următoarele widget-uri:

- Chat
    - O modalitate rapidă și convenabilă de a vorbi direct cu MARCEL
    - Afișează contextul actual al conversației
- Gesturi
    - O listă de gesturi de mișcare care pot fi declanșate direct, făcându-l pe MARCEL să execute anumite mișcări prestabilite folosind capul și mâinile
- Acțiuni rapide
    - O listă de acțiuni care au efect imediat, făcându-l pe MARCEL să execute acțiuni mai complexe
- Vorbește
    - Un mediu de testare prin care putem face ca MARCEL să vorbească direct
- Status
    - Starea actuală a lui MARCEL
- Cameră
    - Un widget unde putem vedea ce vede MARCEL, precum și statusul și numărul de cadre pe secundă
- Bara de unelte
    - O bară de unelte cu acces rapid pe care o putem folosi pentru a porni sau opri camera, microfonul, difuzorul sau întregul robot

### Debug

![Untitled](https://github.com/user-attachments/assets/2a3ed146-ffda-4395-a752-54d76fa8533c)

Pagina Debug este destinată depanării în interacțiunea cu MARCEL. Prezintă mai multe ferestre terminale:

- Terminal
    - Un terminal Linux la care MARCEL are acces constant și poate executa orice dorește
- Consolă serială - Mână
    - Ieșirea UART a ESP32 care gestionează mișcarea mâinii
- Consolă serială - Ochi
    - Ieșirea UART a ESP32 care gestionează afișajul ochilor
- Jurnale
    - Afișează jurnalele lui MARCEL, toate evenimentele declanșate, practic un istoric mare

### Camera

Pagina Cameră este destinată să ofere mai mult control asupra modului în care funcționează și afișează camera:

- Cameră
    - Widgetul principal
    - Afișează imaginea, statusul și numărul de cadre pe secundă ale camerei
- Schimbare rezoluție
    - Schimbă rezoluția camerei
- Schimbare model de recunoaștere
    - Schimbă modelul utilizat pentru recunoaștere
- Captură
    - Capturează instantaneu o imagine prin camera
- Încărcare imagine
    - Încarcă o imagine pentru ca MARCEL să o vadă

### Chat

![Untitled](https://github.com/user-attachments/assets/a0fc9ecc-3518-4813-b094-1464a62f45b2)

### Chat

Chatul permite utilizatorului să controleze modul în care MARCEL se comportă în conversație, precum și să controleze audio-ul și gestionarea conversației:

- Chat
    - Permite utilizatorului să comunice cu MARCEL fie ca Sistem, Utilizator sau Bot, în funcție de modul selectat. MARCEL va răspunde doar comenzilor de la Utilizator
- Încărcare, Ștergere, Salvare conversație
    - Permite utilizatorului să gestioneze conversațiile
- Intrare / ieșire audio
    - Afișează audio-ul de intrare și ieșire și gestionează volumul
- Setări model
    - Controlează limba și modelul de chat pentru MARCEL

### Mâini

Permite controlul manual al mâinilor, precum și programarea gesturilor și a acțiunilor rapide.

### Ochi

Controlează și afișează ceea ce este prezentat pe ochi
