#2. Problemi
Në këtë kapitull do ta përkufizojmë problemin
dhe do të shohim se si të zgjidhet ai duke i
përdorur teknikat e programimit të orientuar
kah objektet si dhe ueb shërbimet.

#2.1. Përkufizimi i problemit
Duke marrë parasysh numrin e madh të agjensioneve turistike si dhe nevojën e tyre për
të qenë të informuar në lidhje me fluturimet e aeroplanëve dhe rezervimin e tyre, është
kërkuar nga një aeroport që të zhvillohet një aplikacion i shpërndarë (për rezervimin e
biletave të aeroplanit), me anë të cilit klientët (agjensionet turistike) do të mund t’i
shfrytëzojnë të dhënat në bazën e të dhënave të aeroportit nga distanca. Të dhënat janë:

* Aeroplanët
* Fluturimet
* Rezervimet
* Udhëtarët

#2.2. Zgjidhja e problemit

Sistemet e shpërndara në rastin tonë do ta kenë arkitekturën si në figurën e mëposhtme:

<img src="images/2_1.png" width="400" height="300">

**Figura 2.1: Arkitektura e sistemeve**

Siç mund të shihet nga figura e mësipërme, punëtorët e aeroportit duke qenë në kontakt të drejtpërdrejtë me serverin ku ndodhet baza e të dhënave, bëjnë shtimin e fluturimeve në bazë, ndërsa klientët (agjensionet turistike) nga distanca me anë të internetit lidhen me serverin ku ndodhet baza e të dhënave me ndërmjetësimin e ueb serverit (ku ndodhet ueb shërbimi) dhe i shfrytëzojnë të dhënat (bëjnë rezervimin e fluturimeve).

Teknologjia e përdorur do të jetë platforma .NET. Baza e të dhënave do të zhvillohet në “MS SQL Server 2005”20:

<img src="images/2_2.png" width="400" height="300">

**Figura 2.2: “MS SQL Server 2005”**

Ndërsa aplikacioni do të zhvillohet në “Visual Studio 2008”:

<img src="images/2_3.png" width="400" height="300">

**Figura 2.3: “Visual Studio 2008”**

Lloji i aplikacionit do të jetë “Windows Forms Application”.

Baza e të dhënave do të përbëhet prej tabelave të cilat do të caktohen në varësi të numrit dhe natyrës së entiteteve, si dhe procedurat e ruajtura me anë të cilave të dhënat do të lexohen, ndryshohen, shtohen dhe fshihen. Shohim figurën:

<img src="images/2_4.png" width="400" height="300">

**Figura 2.4: Baza e të dhënave**

Në mënyrë që aplikacioni të funksionojë në mënyrë efikase, të dhënat të mund të transmetohen shpejtë, aplikacioni ynë do të ndahet në këto shtresa:

* Biznes logjika (librari e klasave)
* Shtresa e të dhënave (librari e klasave)
* Aeroporti (GUI)
* Agjensioni turistik (GUI)
* Ueb Shërbimi (bashkësi e ueb metodave)

<img src="images/2_5.png" width="400" height="300">

**Figura 2.5: Aplikacioni**

Biznes logjika është librari e klasave të cilat modelojnë-definojnë objektet. Biznes logjika paraqet themelin e aplikacionit dhe shfrytëzohet si referencë nga të gjitha pjesët e tjera të aplikacionit.

Edhe shtresa e të dhënave është librari e klasave, klasat e së cilës marrin për atribute objekte (listë objektesh) të biznes logjikës dhe i mbushin me vlera nga baza e të dhënave.

Aeroporti dhe agjensioni turistik paraqesin “fytyrën” e sistemit, aty do të jenë format për manipulimin me të dhënat.

Me anë të ueb shërbimit gjendja e objekteve do të shndërrohet në formatin XML (objektet do të serializohen – gjendja e tyre do të transmetohet me anë të rrjetës) dhe këto gjendje (vlera) do të shfrytëzohen më vonë sipas nevojës.

Në rastin tonë, vetëm GUI-a e agjensionit do t’i instalohet makinës së klientit, ndërsa të gjitha pjesët e tjera të aplikacionit do të mbesin në anën e serverit, në mënyrë që të kemi një ndarje të qartë ndërmjet klientit dhe serverit. 

Gjatë zhvillimit të softuerit do të përdoren teknikat e zhvillimit të softuerit të orientuar kah objektet (siç u pa më lartë) gjë që do të na mundësojë pastrimin e “insekteve” në sistem me shumë lehtësi dhe profesionalizëm.

Në vijim do ta bëjmë një analizë më të detajuar të sistemit. Në këtë pikë do ta shohim diagramin relacional të bazës së të dhënave si dhe diagramin e klasave të biznes logjikës, shtresës së të dhënave, GUI-së së aeroportit dhe të GUI-së së agjensionit. Shohim diagramin relacional të bazës së të dhënave:

<img src="images/2_6.png" width="400" height="300">

**Figura 2.6: Diagrami relacional i bazës së të dhënave**

Siç mund të shihet baza e të dhënave përbëhet prej këtyre entiteteve:

* Linjat ajrore Tipet e aeroplanëve (Mund të jetë p.sh. Boeing)
* Markat e aeroplanëve (Mund të jetë p.sh. 777)
* Aeroplanët
* Shtetet
* Qytetet
* Përdoruesit e aeroportit
* Agjensionet
* Përdoruesit e agjensioneve
* Udhëtarët
* Fluturimet
* Rezervimet
* Ulëset (Cilit aeroplan i takon, cilin numër e ka, a është e lirë ulësja)

Shohim diagramin e klasave të biznes logjikës:

<img src="images/2_7.png" width="400" height="300">

**Figura 2.7: Personi (klasë abstrakte), udhëtari dhe përdoruesit**

Shohim diagramin e klasave të shtresës së të dhënave:

<img src="images/2_9.png" width="400" height="300">

**Figura 2.9: Shtresa e të dhënave**

Shohim organizimin e pjesëve të GUI-së aeroportit:

<img src="images/2_10.png" width="400" height="300">

**Figura 2.10: Organizimi i GUI-së së aeroportit**

Shohim organizimin e pjesëve të GUI-së agjensionit:

<img src="images/2_11.png" width="400" height="300">

**Figura 2.11: Organizimi i GUI-së së agjensionit**

Shohim organizimin e Ueb Shërbimit:

<img src="images/2_12.png" width="400" height="300">

**Figura 2.12: Organizimi i Ueb Shërbimit**

Shohim në detaje disa prej ueb metodave të ueb shërbimit. Ueb metoda e mëposhtme ua mundëson përdoruesve të agjensioneve kyçjen në sistem:

```csharp
[WebMethod]
public PerdoruesiAgjensionit Kycu(string pseudonimi, string fjalekalimi) {
 List < PerdoruesiAgjensionit > lpa = new List < PerdoruesiAgjensionit > ();
 PerdoruesitAgjensionitDB padb = new PerdoruesitAgjensionitDB(lpa);
 padb.Lexo("");
 foreach(PerdoruesiAgjensionit pa in lpa) {
  if (pa.Pseudonimi == pseudonimi && pa.Fjalekalimi == fjalekalimi) return pa;
 }
 return null;
}
```
**Kodi 2.1: Ueb metoda e kyçjes së përdoruesve të agjensionit**

Ueb metoda e mëposhtme mundëson regjistrimin e përdoruesve të ri: 

```csharp
[WebMethod]
public PerdoruesiAgjensionit PerdoruesiAgjensionitShkruaj(PerdoruesiAgjensionit pa) {
 PerdoruesiAgjensionitDB padb = new PerdoruesiAgjensionitDB(pa);
 padb.Shkruaj();
 return pa;
}
```
**Kodi 2.2: Ueb metoda që mundëson regjistrimin e përdoruesit të ri**

Ueb metoda e mëposhtme mundëson ndryshimin e të dhënave të përdoruesve:

```csharp
[WebMethod] public PerdoruesiAgjensionit PerdoruesiAgjensionitNdrysho(PerdoruesiAgjensionit pa) {
 PerdoruesiAgjensionitDB padb = new PerdoruesiAgjensionitDB(pa);
 padb.Ndrysho();
 return pa;
}
```
**Kodi 2.3: Ueb metoda që mundëson ndryshimin e të dhënave të përdoruesve**

Shohim ekzekutimin e ueb shërbimit:

<img src="images/2_13.png" width="400" height="300">

**Figura 2.13: Ekzekutimi i ueb shërbimit**

Le ta shohim se si të invokohet metoda e kyçjes së përdoruesve të agjensioneve. Japim të dhënat si në figurën e mëposhtme:

<img src="images/2_14.png" width="400" height="300">

**Figura 2.14: Invokimi i ueb metodës kyçu me parametrat përkatës**

Nëse të dhënat janë të sakta si në rastin e mësipërm, atëherë ueb metoda e kyçjes kthen objekt të tipit të përdoruesit të agjensionit (shih kodin 2.1), i cili objekt tani është i serializuar dhe i kthehet klientit në formatin XML si më poshtë:

<img src="images/2_15.png" width="400" height="300">

**Figura 2.15: Kthimi i objektit në formatin XML**

Nëse të dhënat i japim gabim si më poshtë:

<img src="images/2_16.png" width="400" height="300">

**Figura 2.16: Invokimi i ueb metodës së kyçjes me parametra gabim**

Atëherë klientit si përgjigje do t’i kthehet objekt “null” dhe me këtë rast përfundojmë se përdoruesi me të dhëna të tilla nuk ekziston në bazën e të dhënave:

<img src="images/2_17.png" width="400" height="300">

**Figura 2.17: Kthimi i objektit “null”**

Problemi kryesor deri më tani është se si aplikacioni i klientit do t’i konsumojë ueb metodat e ueb shërbimit. Për ta kuptuar këtë më mirë, si shembull do ta marrim vetëm formën e kyçjes së klientit (agjensionit turistik) e cila duket si më poshtë:

<img src="images/2_18.png" width="400" height="300">

**Figura 2.18: Dritarja e kyçjes së agjensioneve turistike**

Përdoruesi me këtë rast i jep të dhënat si në figurën e mësipërme dhe klikon mbi butonin “Ekzekuto” dhe kyçet në sistem. Ajo se çfarë ndodhë me të vërtetë kur përdoruesi klikon mbi butonin “Ekzekuto” për tu kyçur në sistem, më së miri mund të shihet nga kodi i mposhtëm:

```csharp
private void btnOK_Click(object sender, EventArgs e) {
 if (txtPseudonimi.Text.Length == 0 || txtFjalekalimi.Text.Length == 0) {
  Mesazhi("Të gjitha fushat duhet të plotësohen");
 } else {
  WSSoapClient sc = new WSSoapClient();
  PerdoruesiAgjensionit pa = sc.Kycu(txtPseudonimi.Text, txtFjalekalimi.Text);
  if (pa != null) {
   Veglat.Veglat.PerdoruesiIKycur = pa;
   DialogResult = DialogResult.OK;
   return;
  }
  Mesazhi("Gabim pseudonimi apo fjalëkalimi");
 }
}
```
**Kodi 2.4: Ngjarja me rastin e kyçjes së klientëve në sistem**

Siç mund të shihet nga kodi i mësipërm, algoritmi është ky:

* Shikohet nëse fusha e pseudonimit dhe fjalëkalimit janë të zbrazëta, nëse po atëherë paraqitet mesazhi ku i tregohet klientit që t’i japë të dhënat e tij.
* Përndryshe, instancohet referenca e ueb shërbimit (krijohet një objekt me anë të cilit do t’i konsumojmë ueb metodat e ueb shërbimit).
* Meqë ueb shërbimi e ka të definuar ueb metodën e kyçjes së përdoruesve të agjensioneve, e cila në rastin kur të dhënat e përdoruesit janë të sakta kthen objekt të tipit të përdoruesit të agjensionit apo “null” në rastin kur të dhënat janë jo të sakta (shih kodin 2.1), atëherë e krijojmë një objekt të tipit të përdoruesit.
* Nëse objekti është i ndryshëm nga “null” (d.m.th. përdoruesi ekziston në bazë), atëherë objektin e tillë e ruajmë si atribut publik në klasën “Veglat” në mënyrë që pas kyçjes së përdoruesit të mund t’i ruajmë veprimet e tij në sistem (sikurse sesionet në ueb aplikacione), përndryshe paraqitet mesazhi që të dhënat janë gabim.

Siç u pa deri më tani aplikacioni funksionon në këtë mënyrë:

<img src="images/2_19.png" width="400" height="300">

**Figura 2.19: Funksionaliteti i aplikacionit**

Le të supozojmë se klienti dëshiron ta marrë komplet listën e fluturimeve nga baza e të
dhënave të aeroportit. Nga figura e mësipërme shohim se algoritmi do të jetë:

* Klienti klikon mbi butonin “Fresko” që ndodhet në dritaren e fluturimeve dhe ky
mesazh i dërgohet ueb serverit ku ndodhet ueb shërbimi.
* Ueb shërbimi e përmban ueb metodën e leximit të fluturimeve, e cila në rastin
kur vjen kërkesa nga klientët, krijon një listë me objekte të tipit të fluturimit
(objektet i merr nga biznes logjika) dhe më pas kjo listë me objekte pa vlera i
dërgohet shtresës së të dhënave e cila ka për detyrë komunikimin me serverin ku
ndodhet baza e të dhënave - i mbushë objektet me vlera nga baza e të dhënave
dhe kjo listë e objekteve tani me objekte të mbushura i kthehet ueb shërbimit ku
ueb shërbimi të gjitha objektet në listë i kthen në formatin XML – i serializon
(gjendja e tyre përcillet me anë të rrjetës) dhe ia dërgon klientit. Dërgimi i
objekteve në formatin XML siç shihet realizohet nga protokolli SOAP.