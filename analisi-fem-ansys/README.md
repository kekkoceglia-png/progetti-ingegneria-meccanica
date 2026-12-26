# Analisi FEM di strutture meccaniche

**Progetto universitario, laurea magistrale** (Università degli Studi di Napoli Federico II).

Nove esercitazioni in ANSYS APDL per l'esame di Progettazione assistita di strutture meccaniche. Dove esiste una soluzione di riferimento, il risultato FEM è confrontato con quella teorica o tabulata.

**[Scarica il PDF](https://github.com/kekkoceglia-png/progetti-ingegneria-meccanica/raw/main/analisi-fem-ansys/Analisi_FEM_ANSYS.pdf)**

## Confronto con la teoria

| Caso | Grandezza | FEM | Riferimento | Scarto |
|---|---|---|---|---|
| Spallamento a T | Kt | 5,57 | 5,50 | 1,3% |
| Lastra intagliata a flessione | Kt | 1,73 | 1,71 | 1,3% |
| Albero con gola a flessione | Kt | 1,93 | 2,01 | 4% |
| Provino CT con cricca | K_I (MPa·√mm) | 2658 | 2654 | 0,2% |
| Trave caricata di punta | Carico critico (kN) | 187,6 | 187,8 | 0,1% |
| Contatto sfera-semispazio | Pressione massima (MPa) | 4391 | 4400 | 0,2% |
| Contatto sfera-semispazio | Avvicinamento (mm) | 0,165 | 0,168 | 2% |

Nel contatto, il raggio dell'area è stimato in 2,5 mm contro 2,01 mm teorici: con nodi ogni 0,5 mm la mesh è troppo rada per leggerlo con precisione.

## Esercitazioni

### 1. Struttura per monorotaia
Telaio con elementi BEAM188 per i profilati e LINK per i controventi, con tre condizioni di carico. Nella più gravosa la tensione di Von Mises massima è 123 MPa, con coefficiente di sicurezza 1,30 rispetto a 160 MPa.

![Tensione di Von Mises nella struttura](img/01-struttura-von-mises.png)

### 2. Spallamento a T
Modello piano con simmetria e mesh infittita sul raccordo, per ricavare il fattore di concentrazione delle tensioni.

![Prima tensione principale](img/02-spallamento-tensione-principale.png)

### 3. Lastra intagliata a flessione
Elementi shell, vincoli di simmetria e gradi di libertà accoppiati sul lato caricato.

![Spostamento fuori dal piano](img/03-intaglio-deformata.png)

### 4. Albero con gola a flessione
Mesh piana (PLANE183) estrusa attorno all'asse in elementi SOLID186, con piani di simmetria e antisimmetria.

![Prima tensione principale nella gola](img/04-albero-gola-tensione-principale.png)

### 5. Meccanica della frattura
Provino CT con elementi quarter-point all'apice della cricca. K_I è ricavato dagli spostamenti e verificato con l'integrale J.

![Mesh del provino](img/05-provino-ct-mesh.png)

### 6. Piastra in composito
Laminato con elementi SHELL281 sotto forza e momento. L'analisi della matrice ABD mostra l'accoppiamento tra trazione e flessione, poi annullato con una disposizione simmetrica degli strati.

![Spostamento fuori dal piano del laminato](img/06-laminato-spostamento.png)

### 7. Buckling
Instabilità della struttura dell'esercitazione 1 con effetto del prestress, iterando sul carico fino a un moltiplicatore vicino a 1. Seconda parte su una trave caricata di punta, confrontata con Eulero.

### 8. Analisi modale di un albero con due dischi
Modello a travi con masse concentrate e modello solido 3D, in tre condizioni: libero, incastrato e con carrelli alle estremità. Nel caso libero compaiono i sei moti rigidi attesi.

![Forma modale dell'albero con due dischi](img/08-albero-dischi-modo.png)

### 9. Contatto di Hertz
Contatto tra sfera e semispazio con modello assialsimmetrico, confrontato con la teoria di Hertz.

![Tensione verticale nella zona di contatto](img/09-contatto-hertz.png)
