https://www.youtube.com/watch?v=2IV08sP9m3U

#  1 - Relatove Padding

Using de [min()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/min) function

Inplaats van dit:

<img width="343" height="302" alt="Scherm­afbeelding 2026-01-11 om 22 03 41" src="https://github.com/user-attachments/assets/625615bf-f329-4562-9f4a-9821349f24bc" />

Dit:

<img width="524" height="234" alt="Scherm­afbeelding 2026-01-09 om 11 58 45" src="https://github.com/user-attachments/assets/f82c1110-69a4-4809-9e40-9e4f0c92739c" />


`padding: min(5em, 8%);`

5em is een fixed unit en met de komma is de 8% een tweede waarde. Dit is nu een 
relatieve eenheid. This function will calculate welke of values is smaller. on a desktop screen wat is realy wide 5em is smaller dan 8^\% paren element en dat is in this case the body. dus 8% van screen maar als je resize window smaller design er is een punt dat 8% van screeen is smaller dan 5em dus min function swtich en kiest 8& voor de padding en omdat 8% een relevant unit is wordt het smaller en smaller als het scherm smaller wordt

#  2 - Responsive font-sizes

dont use px maar rem

rem = "The root element font-size"

font-=size: 1.5ren; is 16px x 1,5 = 24px


10vw skates the font size to 10% of the viewport

<img width="344" height="108" alt="Scherm­afbeelding 2026-01-11 om 22 43 13" src="https://github.com/user-attachments/assets/b4d47035-bd4d-4916-a313-d82d42768939" />

maar als je dit toepast is 10% op dekstop heel groot en op mobiel weer veelste klein dus hebben we een minimum size nodig en de beste oplossing daarvoor is een [clamp](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/clamp) function

<img width="628" height="138" alt="Scherm­afbeelding 2026-01-11 om 22 50 23" src="https://github.com/user-attachments/assets/3c76e1a9-fa6f-4c03-b6d8-8c038ea62662" />

met clamp you can provide three values
1. minium valjue - 1.8rem
1. prefend value - 10vw
1. max value - 5rem

clamp funtion will always use 10vw width as long as our minimum of maximum value is mot reached

er is alleen een probleem zodra je gaat inzoomen en uitzoomen met je muis bijv dan schaalt hij niet mee groot of klein omdat viewport is based on the viewport en nothing else other untis like rem and pixels for example they can zoom in. dus om dit te fixen moeten we vw combineren met een zoomable unit zoasl rem bijv. Daarvoor gebruik je de [Calc](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/calc) function in CSS. 

<img width="751" height="139" alt="Scherm­afbeelding 2026-01-11 om 23 00 41" src="https://github.com/user-attachments/assets/eaa40f47-d0b9-4345-9b62-03c5b54d24a3" />


#  3 - Responsive images

by default html img are not responsive. je zou dan je img een max widtg 100% geven maar de img zal dan dunner mee stretchen or disort en dat is vanwege de height and width attribute in html 
for SE) reasons is het toegestaan om  to defind de heigth en widt in HTML.

<img width="800" height="382" alt="Scherm­afbeelding 2026-01-11 om 23 12 50" src="https://github.com/user-attachments/assets/30acfab4-5368-4a89-ab21-d723344194a4" />
\\

aspect-ratio:
<img width="797" height="392" alt="Scherm­afbeelding 2026-01-11 om 23 14 06" src="https://github.com/user-attachments/assets/55b5778a-8078-46f6-8777-bcdc1f79db38" />

aspect-ratio: 1/1
<img width="794" height="393" alt="Scherm­afbeelding 2026-01-11 om 23 14 25" src="https://github.com/user-attachments/assets/a9b2ca40-773c-47db-9a39-95b6f5e122fb" />

aspect-ratio: 16/9
<img width="770" height="385" alt="Scherm­afbeelding 2026-01-11 om 23 15 01" src="https://github.com/user-attachments/assets/875cbf9b-98b6-48df-870d-542ae5d7e065" />

aspect-ratio 9/16
<img width="794" height="398" alt="Scherm­afbeelding 2026-01-11 om 23 15 29" src="https://github.com/user-attachments/assets/bef3bb91-91eb-462c-9c7b-c16e2827c73e" />

bij de laatste gaan de fotos zien de fotos er stretched uit omdat ze de ruimte willen vullen. als dit gebeurt moet je de [object-fit](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-fit) gebruiken.

<img width="794" height="449" alt="Scherm­afbeelding 2026-01-11 om 23 19 30" src="https://github.com/user-attachments/assets/08fec0ec-c552-452a-b5e7-47cf4395a355" />

maar dan gebeurt er dit met "contain" omdat de aspect-radio 9/16 is .

<img width="650" height="359" alt="Scherm­afbeelding 2026-01-11 om 23 20 36" src="https://github.com/user-attachments/assets/836d903c-b424-4eaa-b6b3-899b07f3d698" />

als je object-fit: cover; gebruikt gaat het wel goed. maar als je dan 1/1 doen zoomt hij wel de foto in en snijd hij dingen af

<img width="798" height="451" alt="Scherm­afbeelding 2026-01-11 om 23 21 19" src="https://github.com/user-attachments/assets/6f15bd1d-655a-4258-8e31-5347bf0a4059" />
 


#  4 - Dynamic viewport height

100vh

als je dit invult "height: 100vh" wordrt het hele scherm bedenkt.

<img width="792" height="451" alt="Scherm­afbeelding 2026-01-11 om 23 43 00" src="https://github.com/user-attachments/assets/5e984841-a434-4f8b-8dcb-02dbef4e07bd" />

maar het probleem is als je op mobiel kijkt je naar beneden moet scrollen. hier is het element groter dan het beeldscherm. je kan dit alleen testen en zien op een echte telefoon, want in browser development ziet het er goed uit. Dit gebeurt omdat mobiele browsers reserve space voor de UI elementen zoals de addres bar en die is niet accounted bij de 100 viewport.

<img width="265" height="487" alt="Scherm­afbeelding 2026-01-11 om 23 44 06" src="https://github.com/user-attachments/assets/813566c2-5079-4dc0-b0d6-f646c8b544c8" />

om dit te fixen heeft CSS iets nieuws "dvh = dynamic viewport height"
Je kan ziet dat de blauwe border nu te zien is ook onderin.


<img width="784" height="506" alt="Scherm­afbeelding 2026-01-11 om 23 48 31" src="https://github.com/user-attachments/assets/8332b002-7fd1-4e22-93c6-a172bbc1f646" />


als je twijfelt over browser compatibility kan je altijd ze beide opschrijven en de browser zal degene negeren dat niet werkt.


<img width="336" height="283" alt="Scherm­afbeelding 2026-01-11 om 23 50 27" src="https://github.com/user-attachments/assets/cafe2cff-36f2-4d42-b1f2-f9360f0e879e" />


#  5 - HTML inert attribuut

dit is een tool voor je hamburger menu. 

normaal zet je je memus op hidden zodat je ze niet zien, maar voor toegangelijkheid is dit niet handig want de tab zal er alsnog doorheen zien.

hidden elements are stil table and remain the accessibility tree. oplossing je kan `<nav inert>` gebruiken.

<img width="491" height="259" alt="Scherm­afbeelding 2026-01-11 om 23 55 01" src="https://github.com/user-attachments/assets/f46277ff-1b12-48c2-bed8-6727d2b91869" />

make sure in javascript to add or remove the inert attribute  whenever you hide or show the element. 

<img width="443" height="265" alt="Scherm­afbeelding 2026-01-11 om 23 55 25" src="https://github.com/user-attachments/assets/e8427610-2d71-452c-b3f8-ecfe9081befe" />


<img width="579" height="287" alt="Scherm­afbeelding 2026-01-11 om 23 56 07" src="https://github.com/user-attachments/assets/e28c6596-204b-4ec1-ad8b-ae5650cc838d" />

this is a more advanced techniek.  om een goed en gebruikvriendelijke hamburger menu te maken check deze video!

https://www.youtube.com/watch?v=m7YDWNz65iI


