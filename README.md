\# Securite Reseaux SCADA



Projet universitaire - Reseaux Industriels SCADA

Universite Cadi Ayyad, FST Marrakech -2025



\## Description



Etude des systemes SCADA (Supervisory Control and Data Acquisition) utilises pour le controle des infrastructures critiques : electricite, eau, petrole, gaz, transports.



\## Architecture



Couches du systeme SCADA :

\- IHM : Interface operateur

\- MTU : Serveur central de supervision

\- RTU/PLC/IED : Automates de terrain

\- Capteurs/Actionneurs : Equipements physiques



\## Protocoles



\- Modbus (RTU/TCP) : simple, economique, pas de securite native

\- DNP3 : temps reel, fiable, complexe

\- PROFIBUS : process industriels, normes ISO

\- IEC 60870-5 : energie electrique

\- OPC : inter-operabilite



\## Securite



Cas Stuxnet (2010) : attaque par USB infecte modifiant les commandes PLC, causant destruction physique d'equipements.



Proprietes requises : disponibilite, authenticite, integrite, confidentialite, surete, tracabilite.



Points d'attaque :

\- Applications web et postes operateur

\- Protocoles sans authentification (Modbus, DNP3)

\- Communications sans fil

\- Acces physique aux capteurs/actionneurs



Normes : IEC 62443, ISO 27019, NIST SP 800-82



\## Simulation Labo



Systeme pompe-reservoir supervise par SCADA.



Outils : InTouch, SCADA BR, Modbus Poll/Slave, Wireshark, Excel



Scenarios :

\- Bouton vert : remplissage reservoir (niveau 0 a 99)

\- Bouton rouge : vidange reservoir (niveau 100 a 0)

\- Suivi temps reel dans Excel



Resultats : regulation stable, communication fonctionnelle, latence WiFi constatee.



\## Fichiers



\- docs/Rapport\_Projet\_Module.pdf : rapport theorique

\- docs/Rapport\_Simulation\_Labo.pdf : rapport simulation

\- simulation/ : fichiers InTouch et Modbus

\- images/ : captures d'ecran

\- presentation/ : soutenance



\## References



Wali \& Alshehry (2024), Do (2015), Yadav \& Paul (2021), Puys (2018), Fortinet, Symantec/Kaspersky (Stuxnet).







Note : L'IA a ete utilisee uniquement pour traduction et correction. Le contenu technique est original.

