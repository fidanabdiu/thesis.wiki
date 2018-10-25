# 4. Përfundimi
Në këtë kapitull do të shohim se çfarë është arritur, do ta shohim një përmbledhje të zgjidhjes së problemit, pse është zgjedhur lloji i aplikacionit Windows e jo Ueb, si dhe çfarë mbetet të punohet në të ardhmen.

## 4.1. Çfarë është arritur ?
Kemi arritur ta zhvillojmë një aplikacion i cili do të mund të përdorej si model që në të ardhmen duke u bazuar në të do të mund të zhvillohej një sistem më i gjerë dhe më efektiv i cili do t’ua plotësonte kërkesat një numri të madh të agjensioneve turistike për rezervimin e biletave të aeroplanit.

Në këtë punim kemi parë se si ta zbatojmë platformën .NET – C# në zhvillimin e aplikacioneve të shpërndara me anë të ueb shërbimeve. Kemi parë po ashtu edhe zbatimin e teknikave të programimit të orientuar kah objektet në zhvillimin e aplikacioneve në përgjithësi.

## 4.2. Një përmbledhje e zgjidhjes së problemit
Siç kemi thënë në kapitullin e parë – pika 1.1., në mënyrë që të kemi një ndarje të qartë ndërmjet klientit dhe serverit, aplikacionet e shpërndara do të duhej të ndaheshin në këto shtresa:

* Shtresa e GUI-së
* Shtresa e të dhënave
* Shtresa e përpunimit

Ajo se çfarë kemi bërë në këtë punim është pikërisht zbatimi i parimit të mësipërm. Praktikisht e kemi ndarë aplikacionin në këto pjesë:

* Biznes logjika (Librari e klasave)
* Shtresa e të dhënave (Librari e klasave)
* Baza e të dhënave
* Ueb shërbimi Aeroporti (GUI)
* Agjensioni turistik (GUI)

Ku funksionalitetin e secilës prej pjesëve të aplikacionit mund ta kuptojmë përmes
figurës së mëposhtme:

<img src="images/2_19.png">

**Figura 4.1: Funksionaliteti i aplikacionit**

Pra në shtresën e GUI-së bënë pjesë aplikacioni i agjensionit (aty ndodhen format për
manipulimin me të dhënat), në shtresën e përpunimit bënë pjesë ueb shërbimi (së
bashku me biznes logjikën dhe shtresën e të dhënave që të dyja librari të klasave) dhe në
shtresën e të dhënave bënë pjesë baza e të dhënave në “MS SQL Server”.

Të mirat e ndarjes së aplikacioneve sipas parimit të mësipërm janë të shumta. Po i
shohim vetëm dy prej tyre:

* Menaxhimi i lehtë i kodit
* Zgjerimi i aplikacionit

Themi se kemi menaxhim të lehtë të kodit për arsye sepse të gjitha pjesët e aplikacionit
janë përgjegjëse për funksione të caktuara. Nëse një funksion nuk do të punonte për
shkaqe të gabimeve (të cilat u ndodhin shumë shpesh zhvilluesve të softuerit gjatë
zhvillimit të aplikacioneve), atëherë do të kishim ndërhyrë në pjesën e aplikacionit e cila
është përgjegjëse për atë funksion.

Po të kërkohej më vonë që të shtohet një entitet i ri, atëherë krejt çka do të nevojitej të
bëhej është zbatimi i algoritmit të mëposhtëm:

* Krijohet tabela përkatëse dhe procedurat e ruajtura në bazë, për entitetin në fjalë
* Modelohet objekti në biznes logjikë për entitetin në fjalë
* Modelohen objektet në shtresën e të dhënave për entitetin në fjalë
* Shkruhen ueb metodat në ueb shërbim për manipulim me entitetin në fjalë

## 4.3. Pse është zgjedhur lloji i aplikacionit Windows e jo Ueb ?
Në këtë punim kemi mundur t’i shohim shumë kuptime të rëndësishme siç janë:

* Analizë e modelit “Client-Server” në praktikë
* Shtresëzimi i aplikacioneve në praktikë
* Elemente të programimit të orientuar kah objektet
* Serializimi i objekteve
* Menaxhimi i kodit me lehtësi
* Zgjerimi i aplikacioneve, etj.

Normalisht që do të mund të zhvillohej një ueb aplikacion me tri faqe ku përdoruesit e agjensioneve do të mund të kyçeshin dhe të rezervonin fluturime, dhe në faqen e tretë ku punëtorët e aeroportit do të mund të shtonin fluturime në bazën e të dhënave. Në këtë rast nuk do të mundnim t’i shohim shumicën e kuptimeve të mësipërme. Për më tepër, ky punim na ndihmon t’i kuptojmë më mirë parimet e funksionimit të ueb aplikacioneve.

## 4.4. Çfarë mbetet për të ardhmen ?
Nëse do të duhej në të ardhmen të zhvillohej një aplikacion i tillë, fillimisht do të merreshin të gjitha kërkesat nga klienti në mënyrë që aplikacioni t’ia plotësojë të gjitha nevojat klientit. Më pas, rolet dhe privilegjet do t’i liheshin në përgjegjësi sistemit për menaxhim të shënimeve “MS SQL Server”. Një gjë shumë me rëndësi është edhe siguria e të dhënave gjatë transmetimit nëpërmjet rrjetës, me këtë rast të dhënat do të mund të enkriptoheshin me ndonjë prej algoritmeve për enkriptim apo të përdorej protokolli i sigurt HTTPS. Pastaj, do të studiohej edhe konkurrenca e proceseve, përkatësisht çka nëse dy agjensione turistike tentojnë që në të njëjtën kohë ta bëjnë rezervimin e njëjtë.

## 4.5. Çfarë kam mësuar nga ky punim ?
Nga ky punim kam mësuar shumë gjëra. Gjëja më kryesore që e kam mësuar ka qenë të menduarit në mënyrë të pavarur. Meqë më është dashur ta zhvilloj një aplikacion të tërë vetëm, duke filluar që nga faza e analizës e deri tek faza e testimit, kjo më ka shtyrë të mendoj më shumë për aspektet e përgjithshme (e më pak për aspektet e implementimit) të sistemit siç janë: A do të jetë sistemi i aplikueshëm në jetën e përditshme, a do të mund t’ua lehtësojë njerëzve punën ? A do të jetë funksional ? A do të jetë i sigurt ?

Normalisht, pyetjet e mësipërme do të mbesin sfidë për të ardhmen.

## Literatura

[1]

Titulli: “Distributed Systems – Principles and Paradigms”;
Autorët: Andrew S. Tanenbaum, Maarten Van Steen;
Botuesi: Prentice Hall, SHBA;
ISBN: 0-13-088893-1

[2]

Titulli: “Object-Oriented Analysis & Design”;
Autori: Mike O’Docherty;
Botuesi: John Wiley & Sons, SHBA;
ISBN: 0-470-09240-8

[3]

Titulli: “Teach Yourself Object Oriented Programming in 21 Days”;
Autori: Tony Sintes;
Botuesi: Sams, SHBA;
ISBN: 0-672-32109-2

[4]

Titulli: “C# Class Design Handbook – Coding Effective Classes”;
Autori: Richard Conway;
Botuesi: Apress, SHBA;
ISBN: 1590592573

[5]

Titulli: “Microsoft Distributed Applications – Integrating XML Web Services and .NET Remoting”;
Autori: Matthew MacDonald;
Botuesi: Microsoft Press, SHBA;
ISBN: 0-7356-1933-6

[6]

Titulli: “Learning XML”;
Autori: Erik T. Ray;
Botuesi: O’Reilly, SHBA;
ISBN: 0-59600-046-4

[7]

Titulli: “Professional Visual Studio 2008”;
Autorët: Nick Randolph, David Gardner;
Botuesi: Wiley, SHBA;
ISBN: 978-0-470-229880

[8]

Titulli: “Professional SQL Server 2005 Programming”;
Autori: Robert Vieira;
Botuesi: Wiley, SHBA;
ISBN: 0-7645-8434-0