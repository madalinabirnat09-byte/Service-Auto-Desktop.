# Service-Auto-Desktop.

https://www.figma.com/design/sDEAcs8bAi5JuOfaa24cpG/Service-Auto-%E2%80%93-Eviden%C8%9Ba-comenzilor?node-id=0-1&t=mk8j1EielJgkWITm-1
Service Auto: ciclul de viață și cerințele aplicației

1. Scopul aplicației
Aplicația ține evidența comenzilor de reparație dintr-un service auto: înregistrarea clientului și a automobilului, urmărirea stării lucrărilor și calcularea devizului. Utilizatorii vizați sunt recepționerul, mecanicul și administratorul.
2. Etapele ciclului de viață
2.1. Analiză
Se studiază modul de lucru al service-ului: primirea automobilului, constatarea defectelor, aprobarea devizului, reparația și predarea. Se identifică utilizatorii, datele gestionate (clienți, automobile, comenzi, manopere, piese) și problemele evidenței pe hârtie: comenzi pierdute, erori de calcul, căutare lentă.
Rezultat: lista cerințelor funcționale și non-funcționale și scenariile de utilizare.
2.2. Proiectare
Se stabilesc arhitectura (interfață, logică de calcul, bază de date), entitățile și relațiile dintre ele.
Rezultat: prototipul Figma, schema bazei de date și documentația de proiectare.
2.3. Implementare
Se creează baza de date, apoi modulele pentru clienți și automobile, comenzi, devize și rapoarte. Interfața respectă prototipul aprobat.).
Rezultat: o versiune funcțională a aplicației.
2.4. Testare
•	Testarea de integrare verifică salvarea și citirea datelor din baza de date.
•	Testarea funcțională parcurge scenariul complet: comandă nouă, deviz, finalizare.
•	Testarea de utilizabilitate și de acceptanță se face cu angajații service-ului.
Rezultat: raportul de testare și erorile corectate.
2.5. Mentenanță
După instalare se corectează erorile (mentenanță corectivă), se adaptează aplicația la schimbări de sistem de operare sau de cotă TVA (adaptivă), se adaugă funcții noi (perfectivă) și se fac copii de rezervă și optimizări (preventivă).
