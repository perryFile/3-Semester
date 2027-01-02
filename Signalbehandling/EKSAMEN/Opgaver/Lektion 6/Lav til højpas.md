![[Pasted image 20270102110530.png]]

|1|
For at finde stopband frequency for normalized low-pass filter
![[Pasted image 20270102111130.png|249]]
![[Pasted image 20270102111137.png|253]]
5 er dermed vores stopband for vores normalized low-pass filter

|2|
Vores normaliserede stopbånd frekvens er 5. Filteret skal cutte ved -50dB. 
![[Pasted image 20270102112251.png]]
Så dermed bruger vi en orden på 4 for at overholde vores krav om mindst 50 dB dæmpning. 
Hvis vi bruger matlab får vi samme resultater: 

```matlab
Wa = 6000;  % Passbåndsfrekvens [rad/s]
Ws = 1200;  % Stopbåndsfrekvens [rad/s]

Ra = 3;     % Maksimal passbåndsdæmpning [dB]
Rs = 50;    % Minimal stopbåndsdæmpning [dB]

[n, Wn] = buttord(Wa, Ws, Ra, Rs, 's')
```

|3|

Vi kan starte med at definere vores standart normaliseret lavpas filter: ![[Pasted image 20270102113238.png]]
Ved at kigge i tabel 8.3 i bogen kan vi få filteret
![[Pasted image 20270102113446.png]]
Vi kan så indsætte $\frac{1}{s}$ på s plads. 
Dermed får vi: 
![[Pasted image 20270102113958.png]]
For at denormalize indsætte vi $\frac{s}{\omega_{a}}$ i overstående, hvor $\omega _a = 6000$ 
Dermed får vi: 
![[Pasted image 20270102114216.png]]
|4| 
Vi tegner et bodeplot i matlab:
```matlab
figure();
options = bodeoptions;
bode(hp,options)
```


![[Pasted image 20270102114819.png]]

|5|
For at simulere signalet 
```matlab
t = 0:0.00001:0.05;
i1 = sin(500*t);
i2 = sin(1200*t);
i3 = sin(6000*t);
i4 = sin(10000*t);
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
500 rad/s
![[Pasted image 20270102115641.png]]

1200 rad/s
![[Pasted image 20270102115653.png]]

6000 rad/s
![[Pasted image 20270102115700.png]]

10000 rad/s

![[Pasted image 20270102115711.png]]

Hvis vi skulle teste et indgangssignal i hånden uden matlab, havde vi fundet en difference ligning og indsat input til forskellige tider.
