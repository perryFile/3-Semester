![[Pasted image 20261001095532.png]]


Kan anvende options til at få et bodeplot med ikke logaritmisk skale, ikke dB og Hz i stedet for rad/s
```matlab
figure();
options = bodeoptions;
options.FreqUnits = 'Hz';
options.MagUnits = 'abs';
options.FreqScale = 'linear';
options.MagScale = 'linear';
options.XLim = {[0 4000]}; % Hvis vi gerne vil sætte en x lim
bode(Hz, options)

```
![[Pasted image 20261223124929.png]]
vs
![[Pasted image 20261223124938.png]]