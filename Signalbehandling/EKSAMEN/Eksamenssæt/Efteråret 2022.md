
**|1|** 
![[Pasted image 20270102165247.png]]
2: Chebyshev lavpasfilter


**|2|**
![[Pasted image 20270102151319.png]]
Filterorden skal være 3


**|3|**
![[Pasted image 20270102151327.png]]
Nej, da en pol ligger over 1.

**|4|**
![[Pasted image 20270102151335.png]]
3 pol 
2 zero

**|5|**
![[Pasted image 20270102151343.png]]
fs = 10 Hz

**|6|**
![[Pasted image 20270102151350.png]]
![[Pasted image 20270102202620.png|291]]

**|7|**
![[Pasted image 20270102151356.png]]
Nulpunkterne:
Z1 = 1
Z2 = -1

Polerne: 
P1 = 0.2
P2 = -0.9

**|8|**
![[Pasted image 20270102151404.png]]
1/(0.5*1.5) = 1.33 

**|9|**
![[Pasted image 20270102165523.png]]
Svar:
![[Pasted image 20270102202839.png|327]]

**|10|**
![[Pasted image 20270102151413.png]]

Hamming


**|11|**
![[Pasted image 20270102151305.png]]
For at beregne DFT anvendes følgende formel
![[Pasted image 20270102151507.png|297]]
Hvor m går fra 1 til 2, og n går fra 0 til . N er 4
Dermed får vi følgende DFT:
$X = [3-15i, 22]$

**|12|**

![[Pasted image 20270102152139.png]]
**|a|**
Vi z transformerer differensligningen
![[Pasted image 20270102152311.png]]
Vi ved en overføringsfunktion har følgende struktur: 
![[Pasted image 20270102152358.png|122]]
Dermed får vi overføringsfunktionen ved at forlænge med $z²$
![[Pasted image 20270102203015.png|363]]

**|b|**

![[Pasted image 20270102152854.png|394]]


**|13|**
![[Pasted image 20270102152914.png|700]]

![[Pasted image 20270102160902.png|365]]


**|14|**

![[Pasted image 20270102160837.png]]

**|a|**
For at transformere bessel lavpasfilteret skal vi indsætte $s = \frac{1}{s}$
Dermed bliver vores højpasfilter: 
![[Pasted image 20270102161418.png|222]]

**|b|**
Vi skal starte med at prewrap som gøres sådan: 
![[Pasted image 20270102170651.png]]

$\Omega=\frac{2}{T}\tan\left( \frac{\omega}{2} T\right) \approx 7265$


Først starter vi med at denormalizere vores højpasfilter. Det gør vi ved at indsætte $s = \frac{s}{\Omega}$
Dermed får vi:
![[Pasted image 20270102170922.png|339]]
Ved at indsætte $s=\frac{2}{T}\cdot  \frac{1-z^{-1}}{1+z^{-1}}$ går vi fra analogt til diskret.
Dermed får vi:
![[Pasted image 20270102170945.png]]


**|15|**

![[Pasted image 20270102162537.png]]
Vi ved: 
![[Pasted image 20270102162751.png|696]]
![[Pasted image 20270102162741.png]]

Filterets længde er 5 samples så L = 5, M er 2, da $M = \frac{L-1}{2}$.
Vi starter med at regne $C_{0}$
$C_{0} = 1-2T(fa_{2}-fa_{1}) =0.8$
Så kan vi beregne $C_{m}$
For: 
$C_{1} = 1/(1*pi)*(sin(1*pi)+sin(2*pi*1*T*fa_{1})-sin(2*pi*1*T*fa_{2})) = -0.1156$
$C_{2} = 1/(2*pi)*(sin(2*pi)+sin(2*pi*2*T*fa_{1})-sin(2*pi*2*T*fa_{2})) = 0.0578$
Vi ved også 
$C_{-1} = -0.1156$
$C_{-2} = 0.0578$
Dermed er vores $a_{i}$ koefficenter
$a_{i} = [0.0578,-0.1156,0.8,-0.1156,0.0578]$
0.0578