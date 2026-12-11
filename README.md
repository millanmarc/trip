# P5.1 · Organitza un viatge amb Google

**Alumne/a:** 
**Curs i mòdul:** 0228 Aplicacions Web · RA5
**Comptes utilitzats:** 

---

## 1. Les sis eines de Google

| Eina | Propòsit | Target |
|---|---|---|
| Gmail | Enviar i rebre correu electrònic | Qualsevol usuari, empreses i centres educatius |
| Google Calendar | Gestionar agendes, esdeveniments i recordatoris | Persones i equips que han d'organitzar el temps |
| Google Maps | Cercar llocs i planificar rutes | Viatgers, conductors i negocis locals |
| Google Drive | Emmagatzemar i compartir fitxers al núvol | Estudiants, professionals i equips |
| Google Sheets | Full de càlcul amb fórmules i gràfics | Comptabilitat, estudiants i anàlisi de dades |
| Google Meet | Videotrucades i reunions en línia | Classes, teletreball i reunions d'empresa |

## 2. Diferència entre IMAP i POP3

IMAP manté els missatges al servidor i sincronitza l'estat (llegit, carpetes, etiquetes) entre tots els dispositius. POP3 descarrega els missatges al dispositiu i, normalment, els elimina del servidor. IMAP és millor si es consulta el correu des de diversos llocs; POP3 s'usa per guardar el correu en local. Gmail recomana IMAP.

---

## 3. Fase 1: el correu

### 3.1 Etiqueta «institut» en verd
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2a0f8ee1-1d01-4908-a9ca-878410fe7c23" />


### 3.2 Els cinc filtres
| Filtre | Criteri | Acció |
|---|---|---|
| 1 | Conté «puig» | Etiqueta «institut» |
| 2 | Conté «publicitat» | Etiqueta «promocions» i no passa per l'entrada |
| 3 | De: (professor 1) | Marcar com a important |
| 4 | De: (professor 2) | Marcar com a important |
| 5 | (el cinquè, segons la guia G5.1) | (acció) |

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/98ed92d1-2a47-4a67-bee5-f169bdbba8e3" />


### 3.3 Resposta automàtica de vacances
Assumpte: «Estic de vacances!»

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/95ce02fb-ba69-4cf2-8512-fbc892e8eb3a" />


---

## 4. Fase 2: comprovar l'accés

### 4.1 IMAP actiu
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/57aab80b-e2af-4c22-8794-f3f95f80cc85" />


### 4.2 Paràmetres dels serveis
| Servei | Servidor | Port | Seguretat |
|---|---|---|---|
| IMAP (entrada) | imap.gmail.com | 993 | SSL/TLS |
| POP3 (entrada) | pop.gmail.com | 995 | SSL/TLS |
| SMTP (sortida) | smtp.gmail.com | 465 (SSL) o 587 (STARTTLS) | SSL/TLS o STARTTLS |

### 4.3 Correu entre dos comptes
Missatge enviat des del meu compte i rebut amb l'etiqueta correcta:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cc898d38-a183-4692-8475-f77c384a766f" />


Resposta que torna al meu compte:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6a00c78e-56e2-4171-a370-04653e0d551e" />
### 4.4 Capçaleres SPF, DKIM i DMARC
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0379402c-faaa-4f47-9d19-59bead239237" />


- **SPF:** comprova que el servidor que ha enviat el correu està autoritzat pel domini remitent.
- **DKIM:** signatura digital que demostra que el missatge no s'ha modificat pel camí i que prové del domini.
- **DMARC:** política que diu què fer si SPF o DKIM fallen (acceptar, quarantena o rebutjar) i que els alinea amb el remitent visible.

### 4.5 Llista de proves del correu
| Nº | Prova | Resultat esperat | Resultat real | OK/KO |
|---|---|---|---|---|
| 1 | Enviar correu amb «puig» | Arriba amb etiqueta «institut» | (omple) | |
| 2 | Enviar correu amb «publicitat» | Va a «promocions», no a l'entrada | (omple) | |
| 3 | Enviar correu des del professor 1 | Marcat com a important | (omple) | |
| 4 | Enviar correu des del professor 2 | Marcat com a important | (omple) | |
| 5 | Filtre 5 | (segons el filtre) | (omple) | |
| 6 | Resposta automàtica | L'altre compte rep «Estic de vacances!» | (omple) | |
| 7 | Enviar de A a B | Arriba a B | (omple) | |
| 8 | Respondre de B a A | Arriba a A | (omple) | |
| 9 | IMAP actiu | Ajustos mostren «habilitat» | (omple) | |
| 10 | Original del missatge | SPF, DKIM i DMARC en PASS | (omple) | |

---

## 5. Fase 3: el viatge

**País escollit:** (...)  **Dates:** (...)

### 5.1 Ruta a Google Maps
Enllaç: (enganxa l'enllaç de Maps)
<img width="1920" height="1080" alt="Captura de pantalla de 2026-12-11 13-14-54" src="https://github.com/user-attachments/assets/708c5f5d-c5e8-48cb-b0ee-8c6364fdb4ec" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ef4b2413-3adb-43c6-b3ef-2eeffc0ffa12" />


### 5.2 Pressupost (1.500 €)
Enllaç al full de càlcul: (enganxa l'enllaç)

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/11691a34-2edb-4c92-a222-27b42640f67d" />

**Com funciona la funció IF:** té tres parts: una condició, què passa si és certa i què passa si no ho és. A la meva cel·la, `=IF(B5<=1500; "Dins del pressupost"; "T'has passat")` compara el total amb 1.500 €. Si no el supera, diu «Dins del pressupost»; si el supera, «T'has passat». En català el separador és el punt i coma.

Full compartit amb el professorat amb permís de veure:

[![Compartit](captures/10-compartir-full.png)](https://docs.google.com/spreadsheets/d/1TsA9b8HfnbBchI_UEPDPFsyNN0rCODSyUTqV0hDRIkw/edit?usp=sharing)

### 5.3 Calendari `CALENDARI_NOM_COGNOMS`
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cf7321f2-4996-4c37-8c3d-6f9772ff935c" />


### 5.4 Prestacions
- Esdeveniment repetit amb final: ![Repetit](captures/12-esdeveniment-repetit.png)
- Convidat que respon: ![Convidat](captures/13-convidat.png)
- Recordatori: ![Recordatori](captures/14-recordatori.png)

### 5.5 Llista de tasques
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/50a28beb-59e7-47ae-9834-536af9471e9a" />


---

## 7. Pregunta final

**Quina diferència hi ha entre compartir el full amb «qualsevol que tingui l'enllaç» i amb persones concretes, i quina he triat i per què?**

Amb «qualsevol que tingui l'enllaç» cap persona que tingui l'URL pot obrir el full, encara que no tingui compte ni la tinguem identificada, i l'enllaç es pot reenviar o filtrar. Amb persones concretes només hi accedeixen les adreces que he afegit, i han d'iniciar sessió, de manera que queda constància de qui hi entra i puc retirar el permís a cadascuna. He triat **persones concretes** (el professorat, amb permís de veure) perquè el full és un treball personal amb dades del pressupost i no cal que sigui accessible a ningú més, i perquè així en controlo l'accés.
