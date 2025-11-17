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
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

markdown
Copiar código

### MySQL konfigurazioa
- Sortu datu-basea  
- Aldatu `user`, `password` eta `host` `.env` fitxategian  

## Ingurune Aldagaiak (`.env`)
DB_HOST=localhost
DB_USER=root
DB_PASS=******
DB_NAME=proiektua
PORT=3000