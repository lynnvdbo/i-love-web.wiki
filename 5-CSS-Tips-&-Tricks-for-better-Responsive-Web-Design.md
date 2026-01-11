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

#  4 - Dynamic viewport height

#  5 - HTML inert attribuut## 

