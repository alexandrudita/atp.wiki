
Buna ziua, 

Conform planificarii pe care o avem la aceasta disciplina, in seminarul 5 ar trebui sa facem exercitii ce implica utilizarea fisierelor binare si text. Toate informatiile au fost predate in saptamanile precedente. 

Prin urmare, va propun urmatoarea abordare:
- in timpul alocat pentru desfasurarea seminarului o sa lucrati la un exercitiu de laborator, iar la finalul acestuia o sa incarcati solutia pe online.
- in sectiunea cu teme ar trebui sa gasiti o intrare cu numele "Exercitiu laborator Seminar 5 - Grupa 1014/1015". 
- puteti folosi in rezolvarea exercitiului orice materiale doriti: git (https://github.com/alexandrudita/atp), cursuri, cartea materiei sau google.

Daca aveti intrebari ma puteti contacta fie ca raspuns la ceasta postare, fie in chat-ul de pe online sau fie pe adresa de email alexandru.dita@csie.ase.ro

O zi frumoasa,
Asist. drd. Alexandru DITA

## Exercitiu Grupa 1015, ora 10:30-11:50: 
Se da urmatoarea structura: 

struct Student{

	int cod; //cheie relativa 

	char nume[30];

	char an_studiu;//valori posibile: I, II, III

	float note[10];

};

Cerinte:  

1. Sa se scrie un subprogram care sa asigure crearea unui fisier binar relativ, cu informatii preluate de la tastatura. Cheia relativa a fisierului este data de atributul cod. Pozitia in fisier este introdusa de catre utilizator.

2. Sa se implementez o functie care calculeaza amplitudinea(diferenta dintre max si min) mediilor studentilor dintr-un an de studiu specificat de la tastatura. Studentii sunt preluati din fisierul creat anterior. Rezultatul este scris intr-un fisier text astfel: prima linie numele si notele studentului cu media cea mai mare, a doua linia numele si notele studentului cu media cea mai mica, a treia linie amplitudinea celor doua medii.  

Conditii minime pentru evaluarea:
- sa nu existe erori de compilare;
- toate metodele implementate sunt testate in aceeasi functie main;
- toate cerintele sunt rezolvate intr-un singur fisier cpp/c;

## Exercitiu laborator Seminar 5 - Grupa 1014, ora 12:00-13:20:
Se da urmatoarea structura: 

struct Curier{

	int cod;//cheie relativa

	char nume[30];

	char tip_vechicul;//valori posibile: B, M, S unde B-bicicleta, M-masina, S-scuter 

	float valoare_fara_tva[10];

};

Cerinte:  

1. Sa se scrie un subprogram care sa asigure crearea unui fisier binar relativ, cu informatii preluate de la tastatura. Cheia relativa a fisierului este data de atributul cod. Pozitia in fisier este introdusa de catre utilizator.

2. Sa se implementez o functie care determina valoare totala cu tva pentru fiecare tip de vehicul in partea, precum si valoarea medie incasata cu tva de catre toti curierii din fisierul anterior. Valoarea TVA-ului este considerata 16% din valoarea totala a fiecarui curier. Rezultatele obtinute sunt scrise intr-un fisier text astfel: prima linie valoarea totala cu tva pentru tipul B, a doua linie valoarea totala cu tva pentru tipul M, a treia linie valoarea totala cu tva pentru tipul S si a patra linie valoarea medie incasata de catre toti curieri cu tva.    

Conditii minime pentru evaluarea:
- sa nu existe erori de compilare;
- toate metodele implementate sunt testate in aceeasi functie main;
- toate cerintele sunt rezolvate intr-un singur fisier cpp/c;