# VOICE FACEBOOK TEXT (VFT)

**CONCEPT ȘI ARHITECTURĂ — ÎNAINTE DE ÎNCEPEREA DEZVOLTĂRII**

> Cât mai multă inteligență în interior. Cât mai puțină complexitate pentru utilizator.  
> Apasă pe Redare și ascultă.

VFT este o propunere pentru o aplicație gratuită, multilingvă, cu sursă deschisă. Scopul este să poți asculta o postare de pe Facebook, un articol de pe internet, un fragment selectat sau subtitrările unui videoclip, folosind voci neuronale naturale care ar funcționa offline. Acest depozit conține doar documentație. Toate funcțiile și pachetele sunt în stadiul de proiect. Nu există încă o aplicație disponibilă.

[English](README.md) · [Deutsch](README.de.md)

## Cum ar funcționa redarea

Pe o postare compatibilă, butonul **Redare** ar porni citirea textului autorului. Citirea s-ar opri la sfârșitul postării și ar omite meniurile, reacțiile, comentariile și postările vecine. Dacă textul nu poate fi delimitat cu precizie, ai putea selecta manual fragmentul dorit. Pentru videoclipuri, citirea subtitrărilor ar urma poziția curentă de redare.

Sunt planificate un browser pentru calculator bazat pe Chromium, un browser pentru Android și extensii pentru Chrome, Edge și Firefox. Managerul de voci ar permite instalarea unei voci cu un singur clic. Aplicația ar detecta automat limba și ar propune o voce pentru română, germană sau engleză. Ai putea schimba alegerea manual.

După instalarea vocilor, Piper ar genera sunetul local. Accesarea paginilor online și descărcarea vocilor ar necesita în continuare o conexiune la internet.

## Distribuție planificată

Windows EXE și ZIP portabil, Android APK, Linux DEB și TAR.GZ, Python WHL, o extensie Chromium pentru Chrome și Edge și o extensie Firefox.

Documentație în engleză · [Arhitectură](docs/ARCHITECTURE.md) · [Etape de dezvoltare](docs/ROADMAP.md) · [Confidențialitate](docs/PRIVACY.md)

VFT este un proiect independent, fără afiliere la Meta sau Facebook. Nu este susținut sau sponsorizat de aceste companii.
