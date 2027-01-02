![[Pasted image 20270102120158.png]]

**|1|**
Vi ved at $W_{a} = \frac{\Delta \omega _a}{\omega _{c}}$  , $W_{s} = \frac{\Delta \omega _s}{\omega _{c}}$ og F = $\frac{W_{s}}{W_{a}}$  
Vi starter derfor med at finde vinkelfrekvensen
$\omega =2\pi f$
Så 
$\omega _a = 250\cdot 2\pi \approx 1570 \frac{rad}{s}$
$\omega _s = 1000\cdot 2\pi \approx 6283 \frac{rad}{s}$
$\omega _c = 1000\cdot 2\pi \approx 6283 \frac{rad}{s}$
Vi normalisere og får derfor nu: 
$W_{a} = \frac{\omega_{a}}{\omega_{c}} = 0.25 \frac{rad}{s}$
$W_{s} =  \frac{\omega_{s}}{\omega_{c}} = 1 \frac{rad}{s}$
$F = \frac{W_{s}}{W_{a}} = 4$

**|2|**
Vi ved den skal cutte ved 60 dB. Vores F er 4 og dermed kan vi nøjes med en filter orden på 4
![[Pasted image 20270102122751.png|358]]


**|3|**
Vi starter med at lave et 4 ordens chebyshev filter. Chebyshev normaliserede lavpas filter 4 ordens med 3dB ripple.
![[Pasted image 20270102123144.png]]
Kommer fra: 
![[Pasted image 20270102123351.png]]
Opstillet i matlab: 
```matlab
[z,p,k] = cheb1ap(4,3)
[num, den] = zp2tf(z,p,k)
lp = tf(num,den)
```

Nu tager vi og udskifter s med $\frac{1}{W_{a}}\left( s+\frac{1}{s} \right)$ 
Dermed får vi følgende normaliseret bandpass filter:
![[Pasted image 20270102125343.png]]
Følgende matlab kode anvendt: 
```matlab
[z,p,k] = cheb1ap(4,3)
[num, den] = zp2tf(z,p,k)
[bt, at] = lp2bp(num,den,1,0.25)
hp = tf(bt, at)
```

Vi kan nu denormalize ved at indsætte $s = \frac{s}{\omega _{c}}$ Hvor $\omega_{c}$ er den ikke normaliserede cutoff.
Altså $\omega _c \approx 6283 \frac{rad}{s}$
Dermed fåes: 
![[Pasted image 20270102125429.png]]
Følgende matlab kode anvendt: 
```
fa = 250;
fs = 1000;
fc = 1000;
omega_a = fa*pi*2
omega_s = fs*pi*2
omega_c = fc*pi*2

[z,p,k] = cheb1ap(4,3)
[num, den] = zp2tf(z,p,k)

[bt, at] = lp2bp(num,den,omega_c,omega_a)

hp = tf(bt, at)
```

**|4|**
```matlab
t = 0:0.00001:0.05;
i1 = sin(3000*t);
i2 = sin(6000*t);
i3 = sin(9000*t);
i4 = sin(16000*t);
y1 = lsim(hp,i1,t);
y2 = lsim(hp,i2,t);
y3 = lsim(hp,i3,t);
y4 = lsim(hp,i4,t);

figure();
plot(t,y1);

figure();
plot(t,y2);

figure();
plot(t,y3)

figure();
plot(t,y4)

```

3000 rad/s
![[Pasted image 20270102124559.png]]
6000 rad/s 

![[Pasted image 20270102124609.png]]

9000 rad/s 

![[Pasted image 20270102124618.png]]

16000 rad/s
![[Pasted image 20270102124630.png]]