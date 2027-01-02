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