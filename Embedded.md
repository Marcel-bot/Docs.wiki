# Descriere

Există o mulțime de microcontrolere care alcătuiesc MARCEL, unele mai importante decât altele. În această secțiune veți înțelege utilizarea fiecăruia și modul în care funcționează.

# Tehnologii

Toate microcontrolerele au fost dezvoltate folosind framework-ul Arduino, urmând structura proiectului PlatformIO.

# Scop

Deoarece MARCEL necesită multă putere de calcul, a trebuit să împărțim întregul corp în diferite sarcini pe care microcontrolerele individuale le-ar putea procesa pentru a asigura o performanță bună și un timp de răspuns aproape de 0. Având în vedere acest lucru, credem că următoarea schemă se potrivește cel mai bine.

![Group 9](https://github.com/user-attachments/assets/83f2f542-cb2f-49af-ad50-e1fca8c11ed5)

Creierul întregii operațiuni, așa cum sugerează și numele său, este un Raspberry PI 5 situat în baza lui Marcel. Acesta comunică direct cu 2 dispozitive care controlează părțile superioară și inferioară ale robotului:

- ESP32 Bază
- ESP32 Torso

ESP32 Bază comunică direct cu alte 2 microcontrolere care gestionează mișcarea directă:

- ESP32 Roți
- Arduino Nano Ultrasonic

Scopul unic al ESP32 Torso este de a transmite informații către mâini sau ochi. După cum probabil ați ghicit, acesta controlează:

- ESP32 Ochi
- Arduino Nano Mâna dreaptă
- Arduino Nano Mâna stângă

Pentru simplitate, această documentație va folosi doar numele părților pentru a se referi la diferitele microcontrolere, după cum urmează:

- Creier
    - Bază
        - Ultrasonic
        - Roți
    - Torso
        - Mâna dreaptă
        - Mâna stângă
        - Ochi

# Sistem de comunicații încorporat

Datorită numărului mare de microcontrolere care comunică între ele, este necesară o comunicare eficientă și rapidă. Pentru a beneficia de distanța mică dintre unele microcontrolere, folosim următoarele protocoale:

- Creier - Bază (UART)
    - Bază - Ultrasonic (I2C)
    - Bază - Roți (I2C)
- Creier - Torso (UART)
    - Torso - Mâna dreaptă (I2C)
    - Torso - Mâna stângă (I2C)
    - Torso - Ochi (UART)

Datorită complexității ridicate a unor module și complexității reduse a altora, folosim 2 modalități principale de comunicare:

- Transmisie brută
- Comunicare bazată pe comenzi

## Transmisie brută (RT)

Prin transmisie brută, ne referim la trimiterea directă a datelor brute prin protocol pentru ca microcontrolerul să le proceseze. În cele mai multe cazuri, RT ar fi un flux continuu sau necontinuu de date de dimensiune fixă care vor veni și pleca, făcându-l ușor de utilizat datorită formatului datelor, fără adăugiri personalizate.

## Comunicare bazată pe comenzi (CBC)

Comunicarea bazată pe comenzi este mai complexă decât RT, utilizând un sistem similar cu modul în care funcționează mașinile de control numeric computerizat (CNC). Utilizează un șablon predefinit pe care fiecare lot de date individuale ar trebui să îl urmeze, permițând date de dimensiuni dinamice.

Toate datele trebuie trimise folosind comenzi. O comandă are următorul șablon:

