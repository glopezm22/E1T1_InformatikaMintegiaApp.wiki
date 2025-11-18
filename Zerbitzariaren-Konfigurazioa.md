# Zerbitzariaren Konfigurazioa

Hurrengo atalean proiektua exekutatzeko behar den zerbitzariaren konfigurazioa azaltzen da.

## Sistema Eragilea
- Ubuntu 22.04

## Beharrezko softwarea
- Php
- MySQL
- Git  
- JavaScript 

## Instalazio urratsak
### SSH


### HTTPS


### FTP
FTP zerbitzua instalatzeko:
- apt install vsftpd
FTP zerbitzuaren konfigurazio-fitxategian sartzeko:
- sudo nano /etc/vsftpd.conf
Hurrengo konfigurazioak aplikatu ditugu:
<img width="774" height="701" alt="Captura de pantalla 2025-11-18 081016" src="https://github.com/user-attachments/assets/4480d26e-d39d-48fe-b0b1-914e802fab14" />


- listen=YES: ipv4 protokolotik entzun ahal izateko
- listen_ipv6=NO: ipv6 protokolotik ez entzuteko
- anonymous_enable=YES: erabiltzaile anonimoak logeatu ahal izateko
- local_enable=YES: erabiltzaile lokalak logeatu ahal izateko
- write_enable=YES: ftp-tik fitxategiak/direktoriak idazteko habilitatuta
- anon_upload_enable=YES: erabiltzaile anonimoak fitxategiak igo ahal izateko
- anon_mkdir_write_enable=YES: erabiltzaile anonimoak direktorioak sortzeko
<img width="698" height="371" alt="Captura de pantalla 2025-11-18 080806" src="https://github.com/user-attachments/assets/48d2647e-3f16-4665-8936-9cdcb90cbf7b" />


- dirmesssage_enable=YES: direktorioetan ipinitako mezuak funtzionatzeko
- use_localtime=YES: lokaleko denbora erakusteko
- xferlog_enable=YES: egiten diren akzioen registro bat eramateko
- connect_from_port_20=YES: ftp-aren portua 20 da, gaituta


Erabiltzeileei zerbitzarira sarbidea ukatzeko lista hau sortzen dugu:


<img width="1168" height="320" alt="Captura de pantalla 2025-11-18 090258" src="https://github.com/user-attachments/assets/0d76d429-1cac-48b3-8913-b866b79eaaa9" />


### MySQL konfigurazioa
- Sortu datu-basea  
- Aldatu `user`, `password` eta `host` `.env` fitxategian  

## Ingurune Aldagaiak (`.env`)


DB_HOST=localhost
DB_USER=root

DB_PASS=******
DB_NAME=proiektua
PORT=3000

