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

SSH instalatzeko 

```
 apt install openssh 
```

SSH zerbitzuaren konfigurazio-fitxategian sartzeko:

```
sudo nano /etc/ssh/sshd.config
```

SSH konfigurazioa:


<img width="810" height="664" alt="Captura de pantalla 2025-11-19 133038" src="https://github.com/user-attachments/assets/09a8b1be-1565-4e5e-bd7c-79e4811d0091" />


- Portua 22-ean ezarri da. 
- Autentifikazio denbora: 3 minutu (180 segundu) 
- Root logeatu daiteke: ez
- Erabiltzaile kopurua, gehienez: 2 
- Erabiltzaile baimenduak: backuser
- Pasahitz bidezko saioa desgaitzen du
- Sortutako key-rekin saioa hastea usten du.

<img width="1202" height="756" alt="Captura de pantalla 2025-11-18 085830" src="https://github.com/user-attachments/assets/9bcda6cf-3ac5-4a52-84be-e78e8134d9a1" />

- Teklatuzko autentifikazio interaktiboa desgaitzen du.
- Aplikazio grafikoen ejekuzioa aktibatuko dugu, “X11Forwarding”-a aktibatuz. 
- PAM bidezko autentifikazioa gaitzen du.
- Saio-hasierako mezu estandarra ez erakustea agintzen du.
- Bezeroaren bizirik-egotearen egiaztapena 300 segundoro bidaltzen du.
- Bezeroak bidaltzen dituen hizkuntza-ingurune aldagaiak onartzen ditu.
- SFTP azpisistemarako exekutagarria zein den ezartzen du.

SSH key sortu

```
sudo -u backuser ssh-keygen -t rsa -b 4096 -C "backuser"

/home/backuser/.ssh/id_rsa #hau da fitxategia
 
```
Sortu ondoren gure bezeroan kopiatu behar dugu C:\Users\Usuario\.ssh\ karpetan.


SSH zerbitzua kontrolatzeko komandoak


```
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl status ssh
```


### HTTPS

```
apt install apache2
```
HTTP zerbitzuaren konfigurazio-fitxategian sartzeko:

```
sudo nano etc/apache2/sites-available/front.conf
```


Front konfigurazioa:

<img width="979" height="695" alt="Captura de pantalla 2025-11-18 085447" src="https://github.com/user-attachments/assets/f86563b2-9834-476f-abe2-b5db5abb0212" />

- Izena ipintzen du.
- Ruta ipintzen dugu, views karpetara.
- Baimena denoei ematen dugu.
- Ziurtasunaren ruta ipintzen dugu.
- Errore ruta ipintzen dugu.

Back konfigurazioa:

<img width="1119" height="696" alt="Captura de pantalla 2025-11-18 085612" src="https://github.com/user-attachments/assets/500ac485-bfcd-4038-a0c0-d1b16d5ca76c" />


- Izena ipintzen du.
- Ruta ipintzen dugu, src karpetara.
- Baimena denoei ematen dugu.
- Ziurtasunaren ruta ipintzen dugu.
- Errore ruta ipintzen dugu.


Aktibatzeko komando hauek ipiniko dugu

```
sudo a2ensite fron/back.conf
sudo systemctl reload apache2
sudo systemctl restart apache2
sudo systemctl enable apache2
```

HTTP zerbitzua kontrolatzeko komandoak
```
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl restart apache2
sudo systemctl reload apache2
sudo systemctl status apache2
```


 
### FTP
FTP zerbitzua instalatzeko:

```
apt install vsftpd
```

FTP zerbitzuaren konfigurazio-fitxategian sartzeko:

```
sudo nano /etc/vsftpd.conf
```

Hurrengo konfigurazioak aplikatu ditugu:
<img width="774" height="701" alt="Captura de pantalla 2025-11-18 081016" src="https://github.com/user-attachments/assets/4480d26e-d39d-48fe-b0b1-914e802fab14" />


- listen=YES: ipv4 protokolotik entzun ahal izateko
- listen_ipv6=NO: ipv6 protokolotik ez entzuteko
- anonymous_enable=YES: erabiltzaile anonimoak logeatu ahal izateko
- local_enable=YES: erabiltzaile lokalak logeatu ahal izateko
- write_enable=YES: ftp-tik fitxategiak/direktoriak idazteko habilitatuta
- anon_upload_enable=YES: erabiltzaile anonimoak fitxategiak igo ahal izateko
- anon_mkdir_write_enable=YES: erabiltzaile anonimoak direktorioak sortzeko
- dirmesssage_enable=YES: direktorioetan ipinitako mezuak funtzionatzeko
- use_localtime=YES: lokaleko denbora erakusteko
- xferlog_enable=YES: egiten diren akzioen registro bat eramateko


<img width="698" height="371" alt="Captura de pantalla 2025-11-18 080806" src="https://github.com/user-attachments/assets/48d2647e-3f16-4665-8936-9cdcb90cbf7b" />

# Segurtasuna
- secure_chroot_dir=/var/run/vsftpd/empty
- pam_service_name=vsftpd
# Erabiltzaile zerrenda
- userlist_enable=YES
- userlist_file=/etc/vsftpd.userlist
- userlist_deny=NO

Erabiltzeileei zerbitzarira sarbidea ukatzeko lista hau sortzen dugu:


<img width="1168" height="320" alt="Captura de pantalla 2025-11-18 090258" src="https://github.com/user-attachments/assets/0d76d429-1cac-48b3-8913-b866b79eaaa9" />

FTP zerbitzua kontrolatzeko komandoak

```
sudo systemctl start vsftpd
sudo systemctl stop vsftpd
sudo systemctl restart vsftpd
sudo systemctl status vsftpd
```





