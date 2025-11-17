# Zerbitzariaren Konfigurazioa

Hurrengo atalean proiektua exekutatzeko behar den zerbitzariaren konfigurazioa azaltzen da.

## Sistema Eragilea
- Ubuntu 22.04 / Windows 10 / macOS (erabili duzuena zehaztu)

## Beharrezko softwarea
- Node.js 18+  
- MySQL / MariaDB  
- Git  
- NPM / Yarn  

## Instalazio urratsak
### Node.js




### MySQL konfigurazioa
- Sortu datu-basea  
- Aldatu `user`, `password` eta `host` `.env` fitxategian  

## Ingurune Aldagaiak (`.env`)



# Proiektuaren Hasierako Konfigurazioa

Hemen azaltzen da nola deskargatu, instalatu eta abiarazi proiektua.

## 1. Errepositorioa klonatu
git clone https://github.com/TU-USUARIO/TU-REPOA.git

cd TU-REPOA

## 2. Mendekotasunak instalatu
npm install



## 3. Ingurunea konfiguratu
- Sortu `.env`
- Sartu datu-basearen eta zerbitzuen konfigurazioa

## 4. Proiektua abiarazi

npm start

## 5. Funtzionamendua egiaztatu
- Bisitatu: `http://localhost:3000`


# Git eta GitHub Erabilera

Proiektu honen garapenean Git eta GitHub erabiliko dira bertsioen kontrolerako eta dokumentazio kolaboratiborako.

---

## Adarrak sortzea
Lan berri bat hasteko:




---

## 📌 Issues
Issues erabiliko dira:
- Zereginak sortzeko  
- Akatsak dokumentatzeko  
- Hobekuntzak proposatzeko  

Issue batek eduki behar du:
- Izen argia  
- Deskribapen zehatza  
- Etiketak (bug, feature, enhancement…)  

---

## 🔁 Pull Request-ak (PR)
PR-en bidez igoko da kode guztia.

### Prozedura:
1. Aldaketak egin adar batean  
2. Kommit garbiak sortu  
3. Push egin  
git push origin izena/eginbeharra


4. GitHub-en *Pull Request* sortu  
5. Beste kide batek berrikusi arte itxaron  
6. “Merge” egin daiteke onartu ondoren  

---

## ✔️ Commits gomendioak
- Mezu labur eta argiak  
- Ekintza + elementua:  
  - `fix: arazoa X konpondua`  
  - `add: funtzio berria Y`  
  - `update: logika hobetua Z`  



# Garapen Prozesua

Proiektuaren garapena egituratu eta antolatzeko metodologia honako hau izango da:

## 🔄 Metodologia
- Kanban edo Scrum sinplifikatua  
- Taulak GitHub Projects-en

## 🧩 Zereginak
- Issues bidez antolatu  
- Lehentasunak etiketekin markatu  
- Erabiltzaile arduradunak esleitu

## 🔍 Kodearen berrikuspena
- PR guztiak berrikusi behar dira  
- Gutxienez pertsona 1ek onartu  
- Estiloa eta egitura koherente mantendu

## 🚀 Deploy
- Zerbitzariaren dokumentazioan oinarritua  



# API eta Arkitektura

## API Endpoints
Hemen jasoko dira proiektuak eskaintzen dituen endpoint guztiak.

### GET /api/elementuak
- Itzultzen du: elementu zerrenda

### POST /api/elementuak
- Sortzen du: elementu berria

### PUT /api/elementuak/:id
- Egiten du: eguneraketa

### DELETE /api/elementuak/:id
- Egiten du: ezabatzea

---

## Arkitektura
- Backend: Node.js / PHP / beste zerbitzari logika  
- Frontend: HTML/CSS/JS edo framework bat  
- Datu-basea: MySQL

Fitxategien egitura ere azaldu dezakezu hemen.



# README Hedatua

README nagusia laburra izango da, eta hemen azalpen sakonagoak jarriko dira.

## Edukia
- Zerbitzariaren konfigurazio sakona  
- Instalazio osoa  
- Arazo ohikoen konponbideak  
- Kontzeptu garrantzitsuen azalpen teknikoa  

## FAQ
### Nola sortu `.env`?
→ Zerbitzariaren konfigurazioan bertan dago adibidea.

### Zergatik ez du abiatzen?
→ Egiaztatu datu-basearen konexioa.

