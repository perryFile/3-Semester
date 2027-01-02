



![[Pasted image 20261006191927.png|462]]

![[Pasted image 20261006191957.png|594]]

![[Pasted image 20261006192010.png|558]]

![[Pasted image 20261006192032.png|554]]

![[Pasted image 20261006192051.png|538]]



## Chebyshev Type I filter

Chebyshev-filteret har ripple i passbåndet, men en stejlere
overgang til stopbåndet end et Butterworth-filter.

### 1. Bestem filterordenen

$$
N=\left\lceil
\frac{\cosh^{-1}\left(\sqrt{\frac{10^{R_s/10}-1}{10^{R_p/10}-1}}\right)}
{\cosh^{-1}(\Omega_s)}
\right\rceil
$$

### 2. Beregn filterets parametre

$$
\epsilon=\sqrt{10^{R_p/10}-1}
$$

$$
\alpha=\frac{1}{N}\sinh^{-1}\left(\frac{1}{\epsilon}\right)
$$

$$
\theta_k=\frac{(2k-1)\pi}{2N},\quad k=1,\ldots,N
$$

### 3. Bestem polerne

$$
p_k=-\sinh(\alpha)\sin(\theta_k)
+j\cosh(\alpha)\cos(\theta_k)
$$

### 4. Opstil den normaliserede overføringsfunktion

$$
H(s)=\frac{K}{\prod_{k=1}^{N}(s-p_k)}
$$

Forstærkningskonstanten bestemmes som:

$$
K=\begin{cases}
\prod_{k=1}^{N}(-p_k), & N\text{ ulige}\\
\frac{\prod_{k=1}^{N}(-p_k)}{\sqrt{1+\epsilon^2}},
& N\text{ lige}
\end{cases}
$$

### Amplituderespons

$$
|H(j\omega)|^2=
\frac{1}{1+\epsilon^2T_N^2(\omega/\omega_a)}
$$

Hvor:
- $R_p$: Maksimal ripple i passbåndet [dB].
- $R_s$: Minimal dæmpning i stopbåndet [dB].
- $\Omega_s$: Transformerede, normaliserede stopbåndsfrekvens.
- $N$: Lavpasprototypens orden.
- $T_N$: Chebyshev-polynomiet.
- $\epsilon$: Ripplefaktor.

Til sidst transformeres og denormaliseres filteret
til den ønskede filtertype og frekvens.