# Proiect: Scenă Interactivă 3D - Sistem Solar Realist în Three.js

## 1. Introducere și Obiective
Acest proiect reprezintă o aplicație web interactivă de grafică 3D ce simulează un model simplificat de Sistem Solar. [cite_start]Obiectivul principal al lucrării este demonstrarea capacității de încărcare asincronă, randare și manipulare în timp real a activelor tridimensionale poligonale complexe în browser [cite: 3, 20][cite_start], eliminând limitările geometriei simple generate exclusiv din cod[cite: 8, 9].

## 2. Tehnologii și Concepte Utilizate

### 2.1. Framework-ul și Încărcarea Asincronă
* [cite_start]**Three.js (v0.160.0):** Biblioteca nucleu bazată pe API-ul WebGL, folosită pentru instanțierea scenei, camerei prospective și a motorului de randare (*WebGLRenderer*)[cite: 108, 112, 116, 120].
* [cite_start]**GLTFLoader (Modul Asincron):** Importul modelului s-a realizat prin intermediul extensiei oficiale `GLTFLoader`[cite: 103, 109]. [cite_start]Încărcarea este tratată ca o operațiune complet asincronă prin funcții de tip *callback* (`onLoad`, `onProgress`, `onError`)[cite: 104, 106, 137, 143, 151]. [cite_start]Acest lucru previne blocarea firului principal de execuție al browserului în timpul descărcării datelor binare din rețea[cite: 60, 104, 168].
* [cite_start]**Gestiunea Cadrelor (Render Loop):** Deoarece modelul se descarcă asincron, în primele cadre ale buclei `requestAnimationFrame` obiectul 3D este inițial `null`[cite: 159, 168, 169]. [cite_start]Codul include o verificare defensivă (`if (sistemSolar)`) pentru a preveni erorile de execuție înainte ca evenimentul `onLoad` să atașeze obiectul în scenă[cite: 160, 169, 170].

### 2.2. Formatul de Date: glTF / GLB
[cite_start]S-a optat pentru utilizarea formatului binar **GLB (`.glb`)** [cite: 70][cite_start], recunoscut drept standardul actual și cel mai eficient format de schimb pentru activele web 3D („JPEG-ul lumii 3D”)[cite: 58, 63, 241]. Avantajele majore integrate în proiect includ:
* [cite_start]**Compactitate:** Împachetează ierarhia scenei, datele structurale ale geometriei și texturile mapate într-un singur fișier binar compact [cite: 68][cite_start], reducând drastic dimensiunea transferată și eliminând parsarea redundatului de text JSON[cite: 69].
* [cite_start]**Materiale PBR (Physically Based Rendering):** Modelul utilizează materiale moderne ce imită comportamentul real al luminii (reflexie, rugozitate, absorbiție)[cite: 29, 30].

### 2.3. Sistemul de Iluminare PBR
[cite_start]Materialele complexe din glTF/GLB depind în totalitate de lumină pentru a deveni vizibile corect în browser[cite: 124]. [cite_start]Fără un sistem de iluminare adecvat, suprafețele planetelor s-ar randa complet negre[cite: 124]. În acest sens, scena folosește:
* [cite_start]**AmbientLight:** O lumină ambientală globală albă (intensitate 1.2) care asigură o iluminare minimă uniformă a tuturor fețelor poligonale[cite: 125].
* [cite_start]**DirectionalLight:** O lumină direcțională (intensitate 1.5) plasată pe coordonatele `(10, 35, 20)` ce simulează razele solare directe, generând umbre și evidențiind relieful texturat al corpurilor cerești[cite: 126, 127].

---

## 3. Controlul Interactiv al Camerei (Tastatură WASD + QE)
[cite_start]Spre deosebire de o simplă animație liniară sau statică, interactivitatea reprezintă numitorul comun și elementul decisiv în aplicațiile web grafice[cite: 19, 239]. Pentru o libertate deplină de explorare, am dezvoltat un sistem custom de ascultare a evenimentelor de tastatură (`keydown` și `keyup`) stocate într-o hartă asincronă de stări (`keysPressed`). 

Sistemul calculează dinamic vectorul vizual direct al camerei (`camera.getWorldDirection`) realizând următoarele mișcări fluide:
* **W / S (Zoom In / Zoom Out):** Camera se deplasează înainte sau înapoi strict pe direcția sa de privire, generând un efect cinematic de zoom structural.
* **A / D (Pan Lateral):** Realizează produsul vectorial dintre axa verticală a camerei (`camera.up`) și direcția vizuală pentru a muta camera la stânga sau la dreapta relativ la unghiul curent.
* **Q / E (Deplasare Verticală):** Modifică direct coordonata pe axa `Y` a camerei pentru translații sus/jos.

Actualizarea continuă a țintei `controls.target` previne conflictele dintre mișcarea vectorială a tastelor și controlul nativ prin mouse oferit de pachetul `OrbitControls`.

---

## 4. Structura Fișierelor din Proiect
```text
├── index.html          # Codul sursă principal (HTML5, stiluri CSS și script ES6 Module)
├── preview.jpg         # Captura de ecran obligatorie ce demonstrează randarea scenei
├── README.md           # Prezenta documentație tehnică a proiectului
└── models/             # Folderul alocat resurselor 3D
    └── planet.glb      # Modelul binar optimizat al Sistemului Solar
