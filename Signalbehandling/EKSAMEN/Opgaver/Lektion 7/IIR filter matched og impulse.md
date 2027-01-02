
![[Pasted image 20270102133545.png]]

**|1|**
Vi starter med at denormalizere. Det gøres ved at indsætte $s = \frac{s}{\omega_{a}}$
Dermed får vi det ene produkt af H(s) til at være
![[Pasted image 20270102144539.png]]
Og det andet til at være
![[Pasted image 20270102144547.png]]
s = tf('s')
Nu kan vi  finde polerne for 2 ordens systemet. 
![[Pasted image 20270102144605.png]]
Vi kan  nu benytte at $z = e^{sT}$ 
Så 

Vi får sat H(s) på overstående form. 

![[Pasted image 20270102141041.png]]

Vi beregner $T = \frac{1}{8000} = 0.000125$
![[Pasted image 20270102141552.png]]
Nu skal vi denormalisere det.
Det kan gøre ved at 