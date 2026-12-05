---
title: "Tranziția către mentenanța bazată pe stare (CBM): Cum transformă monitorizarea în timp real service-ul flotelor de curățenie"
dek: "Depășirea reviziilor la interval fix prin analiza telemetrică a parametrilor critici reduce intervențiile neplanificate și maximizează durata de viață a grupurilor motrice și a acumulatorilor."
category: "Tendințe"
author: "Redacția Cleaning Journal"
date: 2026-12-05
tags:
  - "mentenanță echipamente"
  - "service flote"
  - "telemetrie"
  - "facility management"
---

Modelul clasic de mentenanță preventivă din sectorul de curățenie profesională – bazat pe intervale rigide de timp sau pe estimări grosiere ale orelor de funcționare – își atinge limitele operaționale. În contractele actuale de facility management, unde ritmul de exploatare variază enorm între un depozit logistic cu trei schimburi și o clădire terțiară cu ocupare hibridă, planificarea reviziilor la fiecare 30 sau 60 de zile generează fie intervenții inutile, fie opriri neprevăzute din cauza degradării accelerate a componentelor între două inspecții.

Tendința dominantă la nivel european este adoptarea **mentenanței bazate pe starea tehnică reală (Condition-Based Maintenance - CBM)**. Datorită coborârii pragului de cost pentru senzoristica IoT și integrării native a modulelor de telemetrie de către producătorii de top, operatorii pot monitoriza direct solicitarea mecanică, termică și electrică a echipamentelor, intervenind exclusiv atunci când parametrii operaționali deviază de la standard.

## Mentenanță la interval fix vs. Mentenanță bazată pe stare

Trecerea la CBM nu înseamnă eliminarea rutinei de curățare zilnică efectuată de operator, ci redistribuirea inteligentă a resurselor tehnice calificate.

| Indicator operațional | Mentenanță preventivă clasică | Mentenanță bazată pe stare (CBM) |
| :--- | :--- | :--- |
| **Declanșator intervenție** | Calendar (lunar/trimestrial) sau contor orar | Praguri de avertizare depășite (vibrații, temperatură, curent) |
| **Piese de schimb** | Înlocuire conform duratei medii teoretice | Înlocuire bazată pe uzura fizică reală documentată |
| **Risc de avarie critică** | Mediu-ridicat între ciclurile de inspecție | Minim (detectare incipientă prin deviații de flux) |
| **Cost manoperă tehnică** | Ridicat (vizite recurente de calibrare de rutină) | Optimizat (deplasări strict la utilaje cu risc iminent) |

## Parametrii critici monitorizați în arhitecturile CBM moderne

Pentru ca mentenanța predictivă să fie aplicabilă în teren și să nu genereze doar alerte nesemnificative, sistemele telemetrice din flotele moderne se concentrează pe trei subsisteme vitale:

### 1. Managementul termic și degradarea chimică a acumulatorilor (BMS)
Odată cu generalizarea bateriilor Li-Ion (în special LiFePO4 și NMC), sănătatea flotei depinde de modulul BMS (Battery Management System). În CBM, service-ul nu mai verifică doar tensiunea generală a bancului la revizie. Telemetria transmite în timp real tensiunea pe fiecare celulă în fazele de încărcare rapidă (*opportunity charging*), numărul de cicluri echivalente complete și temperatura internă a pachetului. O abatere termică repetată de peste 8–10°C la nivelul unui modul celular avertizează tehnicianul asupra unei rezistențe interne crescute, permițând reechilibrarea sau înlocuirea celulei defecte înainte de blocarea completă a utilajului pe șantier.

### 2. Sarcina și curentul absorbit de motoarele electrice (BLDC)
Motoarele de acționare a periilor și turbinele de aspirație generează semnături electrice precise. Un motor de perie calibrat să lucreze la 18–22 A într-un regim normal de frecare care începe să consume constant 27–30 A indică fie o presiune mecanică excesivă nesemnalizată, fie începutul unei gripări a rulmenților din puntea reductorului, fie uzura garniturilor de etanșare împotriva apei. CBM detectează această curbă ascendentă cu zeci de ore înainte ca motorul să ajungă la decuplarea termică de urgență.

### 3. Dinamica presiunii și debitele de lichid
La mașinile de spălat-aspirat, senzorii de presiune diferențială pe traseul racletei și al furtunului de recuperare identifică pierderile treptate de vacuum (cauzate de micro-fisuri, lamele uzate neuniform sau colmatări parțiale). Astfel, echipa tehnică este notificată să inspecteze traseul fluidelor înainte ca mașina să lase dâre de apă pe pardoseală, evitând reclamațiile din partea beneficiarului spațiului.

## Pași operaționali pentru implementarea CBM într-un contract FM

Tranziția tehnică nu necesită înlocuirea completă a parcului auto existent, ci o abordare etapizată:

1. **Ierarhizarea activelor după impactul operațional:** Echipamentele din categoriile ride-on sau mașinile mari de spălat pardoseli din nodurile logistice reprezintă prima linie de prioritizare, având cel mai mare cost per oră de inactivitate.
2. **Standardizarea protocoalelor de comunicare:** Se recomandă selectarea echipamentelor ale căror date telemetrice pot fi extrase prin interfețe deschise (API) pentru a fi agregate direct în softul de gestiune a mentenanței (CMMS) utilizat de companie, evitând dependența de platforme proprietare fragmentate.
3. **Definirea matricelor de alertă (Warning vs. Critical):** Alertele trebuie calibrate pentru a nu crea oboseală operațională. O alertă de tip „Warning” (ex. uzură de 70% a periilor sau ușoară dezechilibrare a debitului) intră în planul de intervenție al tehnicianului mobil pentru următoarea trecere prin zonă, în timp ce alerta „Critical” (ex. supracurent la turbină) blochează echipamentul prin software pentru a salva grupul motric de la distrugere.

## Impactul asupra contractelor de service cu furnizorii externi

Această evoluție tehnică modifică fundamental relația comercială dintre companiile de FM și dealerii de echipamente. Contractele tradiționale de garanție extinsă bazate pe „revizii trimestriale obligatorii” sunt înlocuite treptat de contracte de performanță bazate pe **disponibilitate garantată (SLA >97–98%)**.

Când furnizorul de service are acces direct la telemetria utilajului, acesta își optimizează rutele echipelor de intervenție mobilă și comenzile de piese direct pe baza stocurilor previzionate automat de datele de uzură. Rezultatul este eliminarea timpilor morți asociați diagnosticului la fața locului și creșterea substanțială a ratei de remediere de la prima vizită (First Time Fix Rate).
