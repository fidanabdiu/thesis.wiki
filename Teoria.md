#1. Teoria
Në këtë kapitull do t’i studiojmë kuptimet bazë në të cilat do të bazohet ky punim, siç janë: përkufizimi i sistemeve të shpërndara, programimi i orientuar kah objektet dhe .NET – C# platforma, ueb shërbimet.

##1.1. Hyrje në sistemet e shpërndara
([1])
Sistemet kompjuterike janë duke përjetuar një revolucion të madh. Prej vitit 1945 deri në vitet e 80-ta kompjuterët kanë qenë të mëdhenj dhe shumë të shtrenjtë. Këta kompjuterë kanë punuar të pavarur ndërmjet tyre. Duke filluar në vitet e 80-ta teknologjia kompjuterike përjetoi dy avancime të cilat ndërruan situatën e mësipërme. Avancimi i parë ishte prodhimi i mikro-procesorëve të fuqishëm, ku fillimisht kishte makina 8-bitëshe duke pasuar makinat me 16, 32 dhe 64 bitë. Avancimi i dytë ishte shpikja e rrjetave kompjuterike. Rrjetat lokale kompjuterike LAN1 mundësonin që qindra makina brenda një ndërtese të shkëmbenin të dhëna për një kohë shumë të shkurtë, ndërsa rrjetat e gjera WAN2 mundësonin që miliona makina nga i tërë globi të lidheshin dhe të shkëmbenin të dhëna me një shpejtësi prej 64 Kbps3 deri në giga bitë për sekondë. E gjithë kjo rezultoi me shpikjen e konceptit të sistemeve të shpërndara.

Sistemet e shpërndara mund të përkufizohen si një bashkësi e kompjuterëve të pavarur nga njëri-tjetri dhe të cilët i paraqiten përdoruesit si një sistem i vetëm dhe koherent.

Përkufizimi i mësipërm karakterizohet nga dy aspekte. Aspekti i parë është hardueri: makinat janë autonome dhe aspekti i dytë është softueri: përdoruesit mendojnë se kanë të bëjnë me një sistem të vetëm.

Si shembull të sistemeve të shpërndara mund ta marrim rrjetën globale WWW ku përdoruesi mund ta shohë me shumë lehtësi një dokument i cili ndodhet në ndonjë lokacion të caktuar në botë. Në këtë rast përdoruesit i nevojitet që ta japë vetëm URL-në dhe do të mund ta shikojë dokumentin në fjalë, pa qenë nevoja të dihet se nga cili lokacion është duke u lexuar dokumenti.

Ekzistojnë disa parime të cilat sistemi i shpërndarë duhet t’i plotësojë: sistemi duhet t’i lidhë me lehtësi përdoruesit dhe resurset, sistemi duhet ta fshehë faktin se të dhënat janë të shpërndara në rrjetë, sistemi duhet të jetë i hapur dhe duhet të jetë zgjerueshëm.

Qëllimi kryesor i një sistemi të shpërndarë është që përdoruesve t’ua mundësojë me lehtësi qasjen në resurse nga distanca. Këto resurse mund të jenë shtypës, dokumente, etj. Ekzistojnë shumë arsye për nevojën e ekzistencës së resurseve të përbashkëta. E para mund të jetë kursimi. Për shembull shumë më lirë mund të kushtojë që të blihet vetëm një shtypës brenda një objekti se sa t’i blihet secilit përdorues nga një shtypës.

Sistemi i shpërndarë duhet ta fshehë faktin se resurset janë të shpërndara në rrjetë. Nëse një sistem i shpërndarë është në gjendje që përdoruesve të tij tu paraqitet si një sistem i vetëm themi se një sistem i tillë është transparent.

Një sistem i shpërndarë është i hapur nëse ai sistem ofron shërbime të cilat bazohen në rregulla standarde të cilat e përshkruajnë sintaksën dhe semantikën e atyre shërbimeve. Për shembull, në rrjetat kompjuterike disa rregulla standarde e përcaktojnë formatin, përmbajtjen dhe semantikën e mesazheve të pranuara apo të dërguara. Këto rregulla më vonë formalizohen në protokolle. Në sistemet e shpërndara, shërbimet në përgjithësi përshkruhen nga “interfejsat” të shkruara në gjuhët “Interface Definition Language” apo IDL. Përkufizimet e “interfejsave” të shërbimeve të shkruara në IDL përfshijnë vetëm sintaksën e shërbimeve. Me fjalë të tjera, ato përcaktojnë saktësisht emrat e funksioneve me tipet e parametrave, tipet që do të kthehen, e kështu me radhë. Një kuptim me shumë rëndësi në këtë drejtim është “interoperabiliteti”. Me anë të këtij kuptimi mundësohet që dy implementime të sistemeve nga prodhues të ndryshëm të mund të bashkëpunojnë duke u bazuar në shërbimet e njëri-tjetrit të cilat përcaktohen nga standarde të përbashkëta. Siç shihet këtu e kemi fjalën për Ueb Shërbimet për të cilat do të flasim gjerësisht në pikën 1.3. të këtij kapitulli.

Në vazhdim do të flasim për modelin “Client-Server”6. Në modelin “Client-Server” proceset7 ndahen në dy grupe: serveri dhe klienti. Serveri është procesi i cili i realizon kërkesat e klientit. Komunikimi8 ndërmjet serverit në njërën anë dhe klientit në anën tjetër realizohet me anë të mesazheve.

Në figurën e mëposhtme mund ta shohim komunikimin ndërmjet serverit dhe klientit:

<img src="images/1_1.png" width="400" height="300">

**Figura 1.1: Modeli “Client-Server”**

Siç mund të shihet, në rastin kur klienti e kërkon një shërbim nga serveri, ai thjeshtë e
“paketon” mesazhin ku përshkruhet shërbimi të cilin e kërkon së bashku me të dhënat
hyrëse dhe i dërgohet ky mesazh serverit. Në anën tjetër serveri gjithnjë është duke
pritur kërkesa nga klientët, dhe nëse ka ndonjë të tillë atëherë serveri i përpunon ato
duke ia bashkëngjitur rezultatet mesazhit të cilin ia dërgon klientit.

Njëri prej problemeve kryesore në modelin “Client-Server” ka qenë ndarja e qartë
ndërmjet klientit dhe serverit. Arsyeja për këtë mund të jetë shembulli kur një server e
luan gjithnjë rolin e klientit duke marrë kërkesa nga klientët dhe duke ua dërguar ato
kërkesa serverëve të tjerë ku ndodhen të dhënat. Për ta shmangur këtë problem shumica
e studiuesve të sistemeve të shpërndara mendojnë se aplikacionet e shpërndara do të
duhej të ndahen në shtresat e mëposhtme:

* Shtresa e GUI9-së
* Shtresa e përpunimit
* Shtresa e të dhënave

Kuptimin e secilës prej shtresave do ta analizojmë gjerësisht në kapitullin e dytë të këtij
punimi.

##1.2. Programimi i orientuar kah objektet dhe platforma .NET – C(Sharp)
Programimi i orientuar kah objektet është një paradigmë10 për të cilën mund të flitet shumë. Në këtë punim do t’i shohim vetëm kuptimet themelore. Në vazhdim, për programimin e orientuar kah objektet do ta përdorim shkurtesën OOP e cila është shkurtesë angleze për “Object-Oriented Programming”.

Kuptimi themelor në OOP është objekti.

Çfarë është objekti ?

Objekti është një entitet, është një emër, është gjithçka që mund ta imagjinojmë që ka identitetin e tij. Disa prej objekteve jetojnë, disa jo. Mund të marrim shumë shembuj të objekteve nga jeta e përditshme siç janë: njeriu, vetura, shtëpia, etj. Të gjitha objektet kanë atributet e tyre siç mund të jenë: njeriu ka gjatësinë, vetura ka prodhuesin e tij, shtëpia ka dimensionet e saj, etj. Objektet kanë po ashtu edhe sjelljen: vetura mund të lëvizë prej një vendi në vendin tjetër, etj.[2] Objekti në mënyrë formale mund të përkufizohet si një konstruksion softueri që enkapsulon11 gjendjen dhe sjelljen. Objektet na e mundësojnë modelimin e softuerit sipas parimeve dhe abstraksioneve të jetës së përditshme.[3]

Sikurse jeta e përditshme që përbëhet prej objekteve ashtu përbëhet edhe softueri i orientuar kah objektet. Në një gjuhë programuese të orientuar kah objektet, çdo gjë është objekt, duke filluar prej tipeve12 më të thjeshta deri te ato më komplekset.[3]

<img src="images/1_2.png" width="400" height="300">

**Figura 1.2: Objekte nga jeta e përditshme[2]**

Sikurse në jetën e përditshme, ashtu edhe në OOP objektet klasifikohen sipas atributeve dhe sjelljeve të tyre të ngjashme. Edhe në botën e softuerit klasat bëjnë grupimin e objekteve sipas atributeve dhe sjelljeve të tyre të përbashkëta. Klasa i përkufizon të gjitha karakteristikat që janë të zakonshme për një objekt të një tipi. Pra klasa i përkufizon të gjitha atributet dhe sjelljet të cilat ekspozohen nga një objekt. Thënë shkurt objekti është një instancë klase.[3]

Çfarë kuptojmë me thënien objekti është një instancë klase ?

Gjatë zhvillimit të softuerit të orientuar kah objektet, së pari identifikohen objektet të cilat do të përdoren në softuer. Për shembull gjatë zhvillimit të një softueri për librari, si objekte do të mund të identifikoheshin: librat, faturat, furnitorët, etj. Pasi të identifikohen objektet pason faza kur shkruhen klasat për ato objekte, siç u pa më sipër klasat modelojnë objektet. Pasi të shkruhet klasa, ajo mund të instancohet dhe me këtë rast krijohet një “vend” në memorie ku do të ruhet gjendja (atributet) e objektit që modelohet nga klasa në fjalë.

Meqë në këtë punim si gjuhë programuese do ta përdorim gjuhën Visual C#, të shohim se si shkruhet një klasë në Visual C# dhe më pas se si të instancohet ajo, me fjalë të tjera se si të modelohet një objekt.

Le të supozojmë se e kemi një objekt me emrin “Personi” i cili i ka atributet e tij siç janë emri, mbiemri dhe “din”13 t’i mbledhë dy numra të plotë. Klasa e mëposhtme e modelon objektin në fjalë:

```csharp
public class Personi {
 private string emri;
 private string mbiemri;
 public Personi(string emri, string mbiemri) {
  this.emri = emri;
  this.mbiemri = mbiemri;
 }
 public int TregojeShumen(int a, int b) {
  return (a + b);
 }
}
```
**Kodi 1.1: Modelimi i një objekti**

Siç shihet, klasa e mësipërme modelon objektin e personit që ka si atribute emrin dhe mbiemrin dhe sjellja e tij është se “din” ta tregojë shumën e dy numrave të plotë kur i jepen për llogaritje. Në vazhdim do të shohim se si të instancohet klasa e mësipërme, pra se si të krijohet një “vend” në memorie për objektin në fjalë:

```csharp
class Program {
 static void Main(string[] args) {
  Personi objekti = new Personi("Filan", "Fisteku");
 }
}
```
**Kodi 1.2: Instancimi i klasës**

Në këtë rast e kemi krijuar një objekt të tipit “Personi”, emri dhe mbiemri i të cilit janë “Filan, Fisteku” përkatësisht, d.m.th. është krijuar një “vend” në memorie për objektin në fjalë, dhe përderisa programi është duke u ekzekutuar gjendja e objektit ruhet aty (d.m.th. emri dhe mbiemri në këtë rast). Të shohim se si i mbledhë dy numra ky objekt:

```csharp
Personi objekti = new Personi("Filan", "Fisteku");
int shuma = objekti.TregojeShumen(3, 4);
Console.WriteLine("Shuma është " + shuma);
Console.ReadKey();
```
**Kodi 1.3: Ekspozimi i sjelljes së objektit**

Si rezultat në “Console”14 do të shohim:

<img src="images/1_3.png" width="400" height="300">

**Figura 1.3: Rezultati në “Console”**

Meqë tani i kemi të qarta kuptimet: objekt, klasë dhe tip, në vazhdim do të flasim për dy kuptime të cilat e veçojnë OOP-në nga paradigmat e tjera. Këtu e kemi fjalën për trashëgiminë dhe polimorfizmin.

Çfarë është trashëgimia ?

Trashëgimia mundëson krijimin e hierarkive ndërmjet klasave. Hierarkitë
klasore janë një grup klasash të lidhura për shkak se ato kanë “gjëra të përbashkëta”. Për
shembull, ne do të mund ta definonim një hierarki klasore duke u bazuar në gjitarë, ku
do të kishim njeriun, elefantin dhe miun si tri lloje të gjitarëve. Secili prej tyre ndryshon
prej tjetrit, por që të tretë janë të tipit të “gjitarit”. Rrjedhimisht, ne do të mund ta
definonim një hierarki klasore për ta modeluar sjelljen e gjitarëve me klasën e gjitarit në
krye, të cilës i referohemi si klasë bazë dhe të tri klasat tjera si klasa të derivuara. Me
këtë rast, klasat e derivuara do t’i trashëgojnë të gjitha atributet dhe sjelljet e klasës bazë
(deri sa ato nuk janë private15).[4] Shohim figurën:

<img src="images/1_4.png" width="400" height="300">

**Figura 1.4: Trashëgimia**

Trashëgimia mënjanon duplifikimin e kodit dhe mundëson ri-përdorimin e tij. Ne mund
ta përdorim trashëgiminë dhe të krijojmë kategori të “gjërave” dhe raporte me anë të
cilave ne do të mund t’i ndajmë problemet komplekse në pjesë më të vogla të
zgjidhshme.[4]

Çfarë është polimorfizmi ?

Polimorfizmi mundësohet nga trashëgimia. Meqë të gjitha klasat e derivuara e
trashëgojnë funksionalitetin bazë të klasës bazë, ne mund t’i trajtojmë instancat e
klasave të derivuara si instanca të klasës bazë. Ky është parimi i “ndërrueshmërisë”,
d.m.th. ne mund ta nxjerrim një instancë të klasës bazë të cilën mund ta ndërrojmë me
një instancë të klasës së derivuar. Aftësia e një objekti të një tipi të trajtohet si të
ishte instancë e një tipi tjetër quhet polimorfizëm.[4]

Çfarë është platforma .NET ?

Platforma .NET është platformë e zhvilluar nga “Microsoft” për zhvillimin e
aplikacioneve. Me anë të .NET-it ne mund të zhvillojmë aplikacione të ndryshme siç
janë: ueb aplikacione, ueb shërbime, etj.

Platforma .NET në fakt është librari e klasave të cilat mund të shfrytëzohen nga një
numër i madh gjuhësh programuese siç janë: C#, Visual Basic, J#, C++, etj. Në .NET të
gjitha tipet janë të derivuara nga tipi “System.Object” e cila mund të shihet në figurën e
mëposhtme:

<img src="images/1_5.png" width="400" height="300">

**Figura 1.5: Hierarkia e tipeve në .NET**

Klasifikimi i tipeve në platformën .NET bëhet në tri lloje:

* “Interfaces”
* “Value Types”
* Tipe të referencës

Klasifikimi i mësipërm i tipeve në .NET njihet si “Common Type System” apo shkurt
CTS. Secili prej tipeve të mësipërme i përmban nën-tipet e tij si më poshtë:

<img src="images/1_6.png" width="400" height="300">

**Figura 1.6: Klasifikimi i tipeve në .NET**

Në kapitullin e dytë do të shohim gjerësisht se si të përdoren disa prej tipeve të gatshme të .NET-it dhe se si të modelojmë tipe të tonat të cilat na duhen gjatë zhvillimit të softuerit.

##1.3. Ueb Shërbimet
Ekzistojnë shumë përkufizime mbi ueb shërbimet. Si do që të jetë, ueb shërbimet mund të përkufizohen si aplikacione të cilat mundësojnë komunikimin ndërmjet aplikacioneve. Ueb shërbimet mundësojnë bashkëpunimin e dy implementimeve të sistemeve nga prodhues të ndryshëm duke u bazuar në standarde të përbashkëta. Në platformën .NET, ueb shërbimet quhen “ASP.NET Web Services”.

ASP.NET ueb shërbimet bazohen në disa standarde të hapura. Disa prej tyre janë[5]: 

* “Web Services Descripition Language” apo WSDL.
* “Hypertext Transfer Protocol” apo HTTP.
* “Simple Object Access Protocol” apo SOAP.[5]

Para se t’i analizojmë standardet e mësipërme, të shohim fillimisht se çfarë është “Extensible Markup Language” apo XML.

Nëse pyesim se çfarë është XML, kjo është një pyetje e vështirë për tu përgjigjur. Në një pikëpamje, XML është një protokoll i cili përmban të dhëna dhe i menaxhon ato. Në një pikëpamje tjetër, XML është një familje e teknologjive që mund të “bëjë gjithçka” prej formatimit të dokumenteve deri te filtrimi i të dhënave. Në një pikëpamje më të lartë, XML është një filozofi për menaxhimin e të dhënave që kërkon kualitet maksimal dhe fleksibilitet duke i “gdhendur” të dhënat në formën më të pastër dhe më të strukturuar.[6]

WSDL është një standard i bazuar në formatin XML që përshkruan gjithçka që ka nevojë klienti për interakcion me një ASP.NET ueb shërbim. Kjo përfshin metodat e ASP.NET ueb shërbimit, tipet e të dhënave për parametrat e metodave dhe tipet që do të kthehen.[5]

HTTP është një standard që paraqet protokollin e komunikimit që përdoret për dërgimin e kërkesave të ASP.NET ueb shërbimit dhe për dërgimin e përgjigjeve me anë të internetit.[5]

SOAP është një standard i bazuar në formatin XML për kodimin e të dhënave në mesazhet e ASP.NET ueb shërbimit. SOAP paraqet një mënyrë të pasur që mundëson “interoperabilitet”.[5]

Në kuptimin më të thjeshtë, ASP.NET ueb shërbimet janë aplikacione që përmbajnë ueb
metoda 16 të cilat mund të invokohen nga distanca.

ASP.NET ueb shërbimet funksionojnë si në figurën e mëposhtme:

<img src="images/1_7.png" width="400" height="300">

**Figura 1.7: Funksionimi i ASP.NET ueb shërbimeve**

Siç shihet klienti ia dërgon një kërkesë serverit, e cila i dërgohet serverit me SOAP – në
formatin XML dhe më pas përgjigja do t’i kthehet klientit nga serveri nga i njëjti
protokoll, pra SOAP – në formatin XML.

Le të shohim në praktikë se si të zhvillohet një ASP.NET ueb shërbim dhe se si të
konsumohet ai ueb shërbim nga aplikacioni i klientit. Për ta thjeshtuar problemin,
supozojmë se aplikacioni i klientit është shumë i thjeshtë – është një aplikacion i llojit
“Windows Forms Application” me një formë të vetme ku jepen dy numra të plotë për
mbledhje, dhe më pas ky aplikacion lidhet me anë të internetit me ASP.NET ueb
shërbimin e cila e përmban një ueb metodë e cila kthen shumën e dy numrave të plotë
kur i jepen për llogaritje.

Hapim “Visual Studio”17-n dhe krijojmë një aplikacion të llojit “Windows Forms Application”, e emërojmë për shembull “Klienti” si më poshtë:

<img src="images/1_8.png" width="400" height="300">

**Figura 1.8: Krijimi i një aplikacioni të llojit “Windows Forms Application”**

Forma e vetme e aplikacionit të klientit do të duket kështu:

<img src="images/1_9.png" width="400" height="300">

**Figura 1.9: Aplikacioni i klientit**

Më pas, krijojmë ASP.NET ueb shërbimin d.m.th. një “ASP.NET Web Service Application” si më poshtë:

<img src="images/1_10.png" width="400" height="300">

**Figura 1.10: Krijimi i ASP.NET ueb shërbimit**

Në këtë rast e kemi një solucion18 me dy aplikacione: d.m.th. aplikacioni i klientit në njërën anë dhe aplikacioni i ueb shërbimit:

<img src="images/1_11.png" width="400" height="300">

**Figura 1.11: Pjesët e solucionit në “Visual Studio”**

Fillojmë së pari ta programojmë ueb shërbimin:

```csharp
public class Service1: System.Web.Services.WebService {
 [WebMethod]
 public int Shuma(int a, int b) {
  return (a + b);
 }
} 
```
**Kodi 1.4: Ueb metoda që kthen shumën e dy numrave të plotë**

Le të shohim se si të invokohet ueb metoda e mësipërme:

<img src="images/1_12.png" width="400" height="300">

**Figura 1.12: Lista e ueb metodave pas ekzekutimit**

Klikojmë mbi ueb metodën e mësipërme dhe kemi:

<img src="images/1_13.png" width="400" height="300">

**Figura 1.13: Invokimi i metodës me parametrat përkatës**

Pas invokimit të metodës rezultati do të kthehet nga serveri me SOAP – në formatin XML:

<img src="images/1_14.png" width="400" height="300">

**Figura 1.14: Rezultati nga serveri me SOAP – në formatin XML**

Tani le të shohim se si do të lidhet aplikacioni i klientit me ueb shërbimin. Së pari ia shtojmë aplikacionit të klientit referencën e ueb shërbimit:

<img src="images/1_15.png" width="400" height="300">

**Figura 1.15: Shtimi i referencës së ueb shërbimit**

Dhe më pas e zgjedhim ueb shërbimin:

<img src="images/1_16.png" width="400" height="300">

**Figura 1.16: Zgjedhja e ueb shërbimit**

Pra, ueb shërbimin e kemi shtuar si referencë me emrin “ServiceReference1”, me këtë rast e kemi krijuar një “Namespace”19 me emrin “ServiceReference1” ku ndodhet klasa me emrin “Service1SoapClient” e cila gjenerohet automatikisht nga “Visual Studio” me anë të së cilës i shfrytëzojmë ueb metodat e ueb shërbimit në fjalë.

Tani le ta programojmë aplikacionin e klientit. Klikojmë dy herë mbi butonin “Shuma” në formën e aplikacionit të klientit dhe e shkruajmë kodin (e programojmë ngjarjen me rastin e klikimit në butonin “Shuma” në aplikacionin e klientit):

```csharp
private void btnShuma_Click(object sender, EventArgs e) {
 Service1SoapClient sc = new Service1SoapClient();
 int a = Convert.ToInt16(txtNumri1.Text);
 int b = Convert.ToInt16(txtNumri2.Text);
 lblShuma.Text += " " + sc.Shuma(a, b);
}
```
**Kodi 1.5: Programimi i formës së aplikacionit të klientit**

Tani le ta ekzekutojmë aplikacionin e klientit dhe ta shohim rezultatin:

<img src="images/1_17.png" width="400" height="300">

**Figura 1.17: Ekzekutimi i aplikacionit të klientit**

Në vazhdim do të shohim se si të zhvillohet një aplikacion i tërë duke i përdorur ueb shërbimet dhe në praktikë do ta shohim rëndësinë, efikasitetin, lehtësinë e zhvillimit të aplikacioneve të shpërndara me anë të ueb shërbimeve.