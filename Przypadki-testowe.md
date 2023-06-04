<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/AGNIES~1.PIE/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/AGNIES~1.PIE/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font0
	{color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:238;}
.font5
	{color:black;
	font-size:7.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Times New Roman", serif;
	mso-font-charset:238;}
.font6
	{color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:238;}
.font7
	{color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:italic;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:238;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:238;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;}
.xl66
	{font-size:12.0pt;
	text-align:justify;
	vertical-align:middle;}
.xl67
	{white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



User   Story | Id | Test | Warunki wstepne | Lista krokow | Warunki koncowe /   Oczekiwanie | Termin | Status
-- | -- | -- | -- | -- | -- | -- | --
1.        System powinien umożliwiać tworzenie oczekujących   powiadomień, w oparciu o adres e-mail odbiorcy oraz zadaną datę wysyłki, | 1.1 | Tworzenie nowego maila - wysylka   teraz |   | 1. Nacisnij przycisk Add NEW w glownym menu      2. Uzupelnij dane : Nr rejestracyjny, adres email, tresc, delivery date =   teraz     3.Kliknij Save | Adresat otrzymal e- mail | Sprint1 | Done
1 | 1.2 | Tworzenie nowego maila - wysylka   odroczona |   | 1. Nacisnij przycisk Add NEW w glownym menu      2. Uzupelnij dane : Nr rejestracyjny, adres email, tresc, delivery date =   teraz + 2h      3.Kliknij Save | Adresat otrzymal e- mail w   czasie wyznaczonym przez delivery date | Sprint1 | Done
1 | 1.3 | Tworzenie nowego maila - wysylka   cykliczna |   | 1. Nacisnij przycisk Add NEW w glownym menu      2. Uzupelnij dane : Nr rejestracyjny, adres email, tresc, delivery date =   teraz ;  30 > gap day > 1; 3   >delivery Qty: >1     3.Kliknij Save | Adresat otrzymal e- mail w   czasie wyznaczonym przez delivery date w ustalonym cyklu | Sprint3 | Done
2.  Sortowanie bazy (listy) powiadomień powinno   być możliwe po numerze VIN lub numerze rejestracyjnym, | 2.1 | Wyszukiwanie po Nr   Rejestracyjnym | Istnieja conajmniej 2 rekordy w   bazie danych o roznych numerach rejestracyjnych | 1. Otworz VIEW ALL     2. Uzupelnij SEARCH BY REGISTRATION istniejacym w bazie nr   rejestracyjnym | W liscie oczekujacych maili   wyswietlaja sie te dotyczace zadanego Nr Rejestracyjnego | Sprint2 | Done
  | 2.2 | Usuwanie dodanych e-maili | Istnieje conajmniej 1 rekord w   bazie danych | 1. Otworz VIEW ALL     2. Kliknij na wybrany e- mail     3. Kliknij DELETE | Wybrany e-mail zostal   usuniety | Sprint2 | Done
  | 2.3 | Wysylanie natychmiastowo   dodanych e-maili | Istnieje conajmniej 1 rekord w   bazie danych | 1. Otworz VIEW ALL     2. Kliknij na wybrany e- mail     3. Kliknij Send now | Wybrany e-mail zostal   usuniety | Sprint2 | Done
3   Użytkownik powinien być poinformowany o wysłaniu powiadomienia przez system, | 3.1 | Status wysłane | Istnieje conajmniej 1 rekord w   bazie danych | 1. Otworz VIEW ALL     2. Kliknij na wybrany e- mail     3. Kliknij Send now | Ikona na wybranym mailu zmienia   sie na "check mail" | Sprint2 | Done
4.   System powinien pozwalać na wybór szablonu (templatki) wiadomości, skracając   czas pisania przez użytkownika, | 4.1 | Uzycie templatek przy budowie   maila |   | 1. Otworz ADD NEW     2. Uzupelnij Checkboxy: rodzaj wizyty, typ ukladu     3. Kliknij Send | Adresat otrzymal e- mail z   informacjami wybranymi przez checkboxy | Sprint3 | Done
  |   |   |   |   |   |   |  
  |   |   |   |   |   |   |  



</body>

</html>
