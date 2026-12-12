# Proyecto Semestral: Modelación de techos verdes en Santiago
### Información del Curso
* **Universidad:** Pontificia Universidad Católica de Chile
* **Departamento:** Departamento de Ingeniería Química y Bioprocesos
* **Curso:** IIQ2003- Fenómenos de Transporte 
* **Profesor:** Felipe Huerta Pérez
* **Semestre:** Segundo Semestre del 2026

---

### Detalles de la Entrega
* **Integrantes:** Nicole Bardi, Yosthimay Brito, Martina Pacheco.
* **Ayudante:**  Clemente de Geyter
* **Profesor:** Felipe Huerta 
* **Fecha:** 13 de diciembre de 2026

## Descripción general
Según el Censo 2017, el 87,8 % de la población chilena vive en zonas urbanas, y en la Región Metropolitana la cifra llega al 96,3 % (INE, 2018). Al reemplazar áreas verdes por hormigón y asfalto se intensifica la isla de calor urbana. En Santiago se han medido diferencias nocturnas de hasta 9 °C entre zonas urbanas y rurales (Montaner-Fernández et al., 2020), y su intensidad se relaciona con la cantidad de vegetación y con el nivel socioeconómico de cada sector (Sarricolea et al., 2022). Esto empeora el confort térmico y aumenta la demanda de refrigeración en los edificios.

Los techos verdes son una alternativa reconocida por el MINVU y normada en la NCh 3626:2020. Además, aparecen en los planes sectoriales de mitigación y adaptación al cambio climático para ciudades (MINVU, 2020; MINVU, 2025). Ahora bien, su aporte térmico no depende solo de la aislación del sustrato. Depende de cómo interactúan la radiación solar, la radiación de onda larga, la convección, la evapotranspiración y la conducción a través de las capas del techo.

El objetivo de este proyecto es construir un modelo 1-D transiente de transferencia de calor a través de un techo verde extensivo (15 cm de sustrato sobre una losa de hormigón de 10 cm), con condiciones climáticas representativas del verano en Santiago. El modelo entrega la evolución temporal de la temperatura superficial, los perfiles de temperatura en el espesor del techo y el flujo de calor que llega al interior del edificio. Con esto se puede cuantificar cómo la cobertura vegetal reduce la carga térmica transmitida.

## Sistema modelado
El techo se representa como una columna vertical de espesor $L = L_s + L_c$. La coordenada $z$ parte en la superficie ($z = 0$) y aumenta hacia el interior del edificio. La capa vegetal se trata como una superficie efectiva en $z = 0$ que da sombra al sustrato y participa en el balance de energía.

Los fenómenos de transporte considerados son:

Conducción transiente a través del sustrato ($0 < z < L_s$) y del hormigón ($L_s < z < L$).
Radiación solar absorbida por el sustrato, atenuada por el albedo y por la sombra de la vegetación.
Radiación de onda larga entre la atmósfera y la superficie (ley de Stefan-Boltzmann).
Convección entre la superficie y el aire exterior, y entre la losa y el aire interior.
Evapotranspiración (calor latente), que depende de la temperatura superficial.

### Supuestos
Transporte de energía unidireccional en $z$; se desprecian los gradientes laterales.
Humedad del sustrato constante, por lo que $k_i$, $\rho_i$ y $c_i$ son constantes y cada capa es homogénea e isotrópica.
Contacto térmico perfecto entre sustrato y hormigón (continuidad de temperatura y de flujo). Las capas delgadas (aislante, drenaje e impermeabilizante) se desprecian.
Aire exterior como sumidero infinito con $T_a$ constante y velocidad del viento constante.
Temperatura interior $T_{int}$ constante.
La vegetación no tiene masa térmica: solo intercepta una fracción FVC de la radiación solar. Se desprecian la conducción por los tallos y la energía de fotosíntesis y respiración.
No hay precipitación ni escorrentía durante el período simulado.

## Modelo Matematico
**Ecuación gobernante** (en cada capa $i$):
 
$$\rho_i c_i \frac{\partial T}{\partial t} = \frac{\partial}{\partial z}\left(k_i \frac{\partial T}{\partial z}\right) \quad\Rightarrow\quad \frac{\partial T}{\partial t} = \alpha_i \frac{\partial^2 T}{\partial z^2}, \qquad \alpha_i = \frac{k_i}{\rho_i c_i}, \qquad i = \begin{cases} s, & 0 < z < L_s \\ c, & L_s < z < L \end{cases}$$
 
**Condición inicial:** $T(z, 0) = T_0$
 
**CB1, balance de energía en la superficie ($z = 0$):**
 
$$-k_s \frac{\partial T}{\partial z}\Big|_{z=0} = q_G(T_s,t) = (1-FVC)(1-A_s)\,Q_{sol}(t) + (0.63 + 0.04\sqrt{e_a})\,\sigma T_a^4 - \varepsilon_s\sigma T_s^4 - h_c (T_s - T_a) - \frac{\rho_a C_p}{\gamma (r_s + r_{av})}\left(e_s(T_s) - e_a\right)$$
 
donde la radiación solar es periódica, con $t = 0$ en el amanecer:
 
$$Q_{sol}(t) = \begin{cases} Q_{max}\sin\left(\dfrac{\pi t_d}{t_f}\right), & 0 \le t_d \le t_f \\ 0, & t_f < t_d < 24\ \text{h} \end{cases} \qquad t_d = t \bmod 24\ \text{h}$$
 
y la presión de vapor de saturación se calcula con la ecuación de Tetens:
 
$$e_s(T) = 0.61078\,\exp\left(\frac{17.27\,(T - 273.15)}{(T - 273.15) + 237.3}\right) \quad [\text{kPa}]$$
 
**Condición de interfaz ($z = L_s$):** continuidad de temperatura y de flujo de calor
 
$$T(L_s^-) = T(L_s^+), \qquad -k_s \frac{\partial T}{\partial z}\Big|_{L_s^-} = -k_c \frac{\partial T}{\partial z}\Big|_{L_s^+}$$
 
**CB2, convección con el aire interior ($z = L$):**
 
$$-k_c \frac{\partial T}{\partial z}\Big|_{z=L} = h_{in}(T_L - T_{int}) = q_{int}$$

## Parametros Utilizados
| Parámetro | Símbolo | Valor | Unidad | Fuente |
|---|---|---|---|---|
| Espesor del sustrato | $L_s$ | 0,15 | m | Rango de la literatura |
| Espesor del hormigón | $L_c$ | 0,10 | m | Rango de la literatura |
| Densidad / calor específico / conductividad del sustrato | $\rho_s,\ c_s,\ k_s$ | 1210 / 1307 / 0,27 | kg/m³, J/kg K, W/m K | Aguareles et al. (2023) |
| Densidad / calor específico / conductividad del hormigón | $\rho_c,\ c_c,\ k_c$ | 2300 / 1000 / 1,50 | kg/m³, J/kg K, W/m K | Aguareles et al. (2023) |
| Temperatura del aire exterior | $T_a$ | 22,0 | °C | DMC, Quinta Normal, media de enero (1991-2020) |
| Temperatura interior | $T_{int}$ | 21,0 | °C | Valor representativo |
| Temperatura inicial | $T_0$ | 22,0 | °C | Igual a $T_a$ |
| Coef. convectivo exterior / interior | $h_c,\ h_{in}$ | 15 / 8 | W/m² K | Valores de referencia |
| Irradiancia solar máxima | $Q_{max}$ | 800 | W/m² | Aguareles et al. (2023) |
| Horas de luz | $t_f$ | 14 | h | Enero en Santiago |
| Albedo del sustrato | $A_s$ | 0,26 | - | Aguareles et al. (2023) |
| Fracción de cobertura vegetal | FVC | 0,50 | - | Aguareles et al. (2023) |
| Emisividad del sustrato | $\varepsilon_s$ | 0,92 | - | Valor de referencia |
| Presión de vapor del aire | $e_a$ | 1,8 | kPa | [completar fuente] |
| Resistencia estomática / aerodinámica | $r_s,\ r_{av}$ | 100 / 50 | s/m | Valores de referencia |

## Método numérico
La EDP es parabólica y lineal dentro de cada capa, y la no linealidad está solo en la CB1 (términos $T_s^4$ y $e_s(T_s)$ ). Por eso se usó el método de diferencias finitas explícito FTCS, visto en el Módulo 4 del MOOC (Huerta Pérez, s. f.). La no linealidad de la superficie se resuelve con una iteración de punto fijo (Módulo 3, clase 4) (Huerta Pérez, s. f.).
 
### Discretización
El dominio se divide en $n_z$ nodos equiespaciados, con $\Delta z = L/(n_z - 1)$. Para que la interfaz quede exactamente en un nodo ($i_s = L_s/\Delta z$), se usa $n_z - 1$ múltiplo de 5.
 
**Nodos interiores** (diferencia hacia adelante en el tiempo y central de segundo orden en el espacio):

$$T_i^{n+1} = T_i^n + \frac{\alpha_i \Delta t}{\Delta z^2}\left(T_{i+1}^n - 2T_i^n + T_{i-1}^n\right), \qquad 1 \le i \le n_z - 2$$

Se calcula con un ciclo `for` sobre los nodos interiores. El nodo de la interfaz y los dos nodos de borde se sobrescriben después con sus condiciones.
 
**Estabilidad:** el esquema FTCS es estable si $\mathrm{Fo}_c = \alpha\,\Delta t/\Delta z^2 \le 0.5$. El paso de tiempo se fija con la difusividad más alta (la del hormigón) y $\mathrm{Fo}_c = 0.45$:
 
$$\Delta t = \frac{0.45\,\Delta z^2}{\max(\alpha_s, \alpha_c)}$$
 
**Interfaz ($i = i_s$):** se igualan los flujos usando diferencias de segundo orden hacia atrás en el sustrato y hacia adelante en el hormigón, y se despeja $T_{i_s}$:
 
$$T_{i_s} = \frac{k_s\,(4T_{i_s-1} - T_{i_s-2}) + k_c\,(4T_{i_s+1} - T_{i_s+2})}{3\,(k_s + k_c)}$$
 
**CB1 ($i = 0$):** con una diferencia de segundo orden hacia adelante,
 
$$-k_s\,\frac{-3T_0 + 4T_1 - T_2}{2\Delta z} = q_G(T_0, t) \quad\Rightarrow\quad T_0 = \frac{4T_1 - T_2}{3} + \frac{2\Delta z}{3k_s}\,q_G(T_0, t)$$
 
Como $T_0$ aparece a ambos lados, se itera $T_0^{(k+1)} = \frac{4T_1 - T_2}{3} + \frac{2\Delta z}{3k_s}\,q_G(T_0^{(k)}, t)$ hasta que $|T_0^{(k+1)} - T_0^{(k)}| < 10^{-6}$ K. La iteración converge si $\frac{2\Delta z}{3k_s}\left|\frac{\partial q_G}{\partial T_s}\right| < 1$. Con los parámetros del caso base, $|\partial q_G/\partial T_s| \approx 44$ W/m² K, por lo que se necesita $\Delta z \lesssim 9$ mm. En la práctica, con $n_z = 26$ ($\Delta z = 10$ mm) la iteración diverge, y con $n_z \ge 51$ converge sin problemas.
 
**CB2 ($i = n_z - 1$):** con una diferencia de segundo orden hacia atrás,
 
$$T_L = \frac{c_{borde}\,(4T_{N-2} - T_{N-3}) + h_{in}T_{int}}{3c_{borde} + h_{in}}, \qquad c_{borde} = \frac{k_c}{2\Delta z}$$
 
En cada paso de tiempo se actualizan primero los nodos interiores, luego la interfaz y finalmente las dos condiciones de borde, con las temperaturas nuevas de los nodos vecinos (igual que en los ejemplos del curso).
 
### Régimen periódico
La condición inicial uniforme no representa un día real. El tiempo característico de difusión del sustrato es $L_s^2/\alpha_s \approx 37$ h, así que un solo día de simulación queda dominado por la condición inicial. Por eso se simulan **5 días** y se analiza solo el último, cuando cada día ya se repite igual al anterior.

### Cantidades de interés ingenieril
* Flujo de calor hacia el interior del edificio: $q_{int}(t) = h_{in}(T_L - T_{int})$ [W/m²]. Si es positivo, el techo le entrega calor al edificio; si es negativo, el edificio pierde calor por el techo.
* Energía diaria transmitida al edificio: $E_{int} = \int_{día} q_{int}\,dt$ [kJ/m²], calculada con la regla del trapecio.
* Temperaturas máximas y mínimas de la superficie ($T_s$) y de la cara interior ($T_L$).
 
 ## Independencia de grilla
Se simuló el caso base con 3 grillas (siempre con $\mathrm{Fo}_c = 0.45$), comparando el último día:

| $n_z$ | $\Delta z$ [mm] | $\Delta t$ [s] | $T_{s,max}$ [°C] | $T_{L,max}$ [°C] | $E_{int}$ [kJ/m²] | Cambio de $E_{int}$ |
|---|---|---|---|---|---|---|
| 51 | 5,00 | 17,25 | 23,8339 | 20,9087 | -172,356 | - |
| 101 | 2,50 | 4,31 | 23,8348 | 20,9087 | -172,343 | 0,0073 % |
| 201 | 1,25 | 1,08 | 23,8350 | 20,9087 | -172,351 | 0,0047 % |

Al refinar la grilla, las variables de interés cambian menos de 0,01 %. Se elige $n_z = 101$ como grilla de trabajo, porque los resultados ya no dependen de la grilla y cada simulación tarda solo unos segundos.

 
## Validación
Se usó un caso límite con solución analítica. Con $Q_{max} = 0$ (sin sol), todas las condiciones de borde son constantes y, después de varios días, el techo llega a un estado estacionario. En ese estado se comporta como una pared compuesta en serie: el perfil de temperatura es lineal en cada capa y el flujo es

$$q = \frac{T_s - T_{int}}{R_{tot}}, \qquad R_{tot} = \frac{L_s}{k_s} + \frac{L_c}{k_c} + \frac{1}{h_{in}}$$

Se simularon 20 días sin sol y el resultado se comparó con esta solución, usando la $T_s$ entregada por la simulación. El flujo teórico y el numérico coinciden ($-5{,}7946$ W/m²) y el error máximo en el perfil es del orden de $10^{-10}$ K. Esto confirma que la interfaz y las dos condiciones de borde están bien implementadas.


## Instrucciones ejecución código 

### Requisitos
Se ha utilizado el lenguaje de programación Python, específicamente la versión Python 3. Las librerías necesarias para la ejecución del código corresponden a

* **NumPy:** Utilizada para el manejo matricial y operaciones numéricas.
* **MatPlotLib:** Utilizada para la visualización y generación de gráficos.

Si no cuenta con estas librerías instaladas, debe utilizar el comando ***pip install numpy matplotlib*** en la terminal.

### Ejecución

En primer lugar, se debe crear una copia exacta de este repositorio en su computador. Para esto existen varias opciones, donde la más rápida corresponde a la descarga del archivo ***.zip***. Para esto, se debe hacer click en el botón verde **Code** en la parte superior de la página y seleccionar la opción **Download ZIP**. Posteriormente, se debe descomprimir el archivo descargado, y abrir la nueva carpeta descomprimida en el editor de código utilizado (p. ej. VS Code). De esta manera, al seleccionar el archivo dentro de la carpeta **Código principal** con la extensión ***.ipynb***, se puede ejecutar el código.

### Parámetros modificables
Todos los parámetros físicos están definidos al inicio del notebook. Los más relevantes para explorar el sistema son:
* **`FVC`:** fracción de cobertura vegetal (entre 0 y 1).
* **`T_a`:** temperatura del aire exterior [K].
* **`Q_max`, `t_f`:** irradiancia máxima [W/m²] y horas de luz [s].
* **`L_s`, `L_c`:** espesores de sustrato y hormigón [m]. Si los cambia, verifique que $L_s/\Delta z$ siga siendo un número entero.
** **`n_dias`:** días simulados. El número de nodos se elige al llamar a la función, por ejemplo `simular(101, n_dias)`.


## Resultados
## Resultados

### Caso base (FVC = 0,5; $T_a$ = 22 °C)
* La temperatura superficial oscila entre **16,75 °C** (al amanecer) y **23,83 °C**, unas 7 horas después del amanecer.
* La cara interior de la losa se mantiene casi constante, entre **20,59 y 20,91 °C**. La oscilación de la superficie (~7 °C) llega al interior reducida a ~0,3 °C, y su máximo ocurre varias horas después, ya de noche. Esto muestra la inercia térmica del techo.
* El flujo hacia el interior va entre **-3,25 y -0,73 W/m²**, y la energía diaria es **$E_{int}$ = -172,3 kJ/m²**. En este escenario el techo **saca** calor del edificio todo el día. La razón es que se usó la temperatura media del aire (22 °C) y la superficie se enfría con fuerza por evapotranspiración y radiación de onda larga, por lo que pasa la mayor parte del día bajo la temperatura interior.

<p align="center">
  <img src="./Resultados/fig1_temperaturas.png" alt="Temperaturas" width="420"/>
  <img src="./Resultados/fig3_flujo_interior.png" alt="Flujo interior" width="420"/>
</p>

En el perfil de temperatura se nota el cambio de pendiente en la interfaz. Como $k_c/k_s \approx 5{,}6$, el gradiente en el hormigón es unas 5,6 veces menor que en el sustrato, tal como exige la continuidad de flujo.

<p align="center">
  <img src="./Resultados/fig2_perfil.png" alt="Perfil de temperatura" width="420"/>
</p>

### Efecto de la cobertura vegetal
Se repitió el caso base variando FVC entre 0 y 0,75:

| FVC | $T_{s,max}$ [°C] | $E_{int}$ [kJ/m²/día] |
|---|---|---|
| 0,00 | 29,88 | 113,7 |
| 0,25 | 26,98 | -24,6 |
| 0,50 | 23,83 | -172,3 |
| 0,75 | 20,41 | -330,6 |

Pasar de FVC = 0 a FVC = 0,5 baja la temperatura superficial máxima en unos 6 °C. Además, el techo pasa de entregarle calor al edificio (+113,7 kJ/m² al día) a sacarle calor (-172,3 kJ/m² al día). Cada aumento de 0,25 en la cobertura vegetal reduce la carga térmica diaria en unos 140 a 160 kJ/m².

<p align="center">
  <img src="./Resultados/fig6_cobertura_vegetal.png" alt="Efecto de la cobertura vegetal" width="700"/>
</p>
## Limitaciones

* $T_a$ se considera constante e igual a la temperatura media de enero, por lo que no se representa el ciclo diario de la temperatura del aire. En un día más caluroso, el flujo hacia el interior sería mayor que el obtenido en el caso base.

## Referencias bibliográficas
1. Aguareles, M., Calvo-Schwarzwalder, M., Font, F., & Myers, T. G. (2023). A mathematical model for the energy stored in green roofs. *Applied Mathematical Modelling*, 115, 513-540.
2. Cook, L. M., & Larsen, T. A. (2020). Towards a performance-based approach for multifunctional green roofs: An interdisciplinary review. *Building and Environment*, 188, 107489.
3. Djedjig, R., Ouldboukhitine, S. E., Belarbi, R., & Bozonnet, E. (2012). Development and validation of a coupled heat and mass transfer model for green roofs. *International Communications in Heat and Mass Transfer*, 39, 752-761.
4. Huang, J., Kong, F., Yin, H., Middel, A., Liu, H., & Meadows, M. E. (2023). Green roof effects on urban building surface processes and energy budgets. *Energy Conversion and Management*, 287, 117100.
5. INE. (2018). Síntesis de resultados Censo 2017.
6. MINVU. (2020). Lanzamiento NCh 3626:2020 Techos Verdes - Terminología, clasificación y requisitos.
7. MINVU. (2025). Plan de Adaptación al Cambio Climático para Ciudades (actualización).
8. Montaner-Fernández, D., et al. (2020). [completar referencia según el informe]
9. Sarricolea, P., et al. (2022). [completar referencia según el informe]
10. Tian, Y., Bai, X., Qi, B., & Sun, L. (2017). Study on heat fluxes of green roofs based on an improved heat and mass transfer model. *Energy and Buildings*, 152, 175-184.
11. Dirección Meteorológica de Chile. Normales climatológicas 1991-2020, estación Quinta Normal.
12. Huerta Pérez, F. (s. f.). Transferencia de momentum, calor y masa computacional [Curso en línea]. Coursera. https://www.coursera.org/learn/transferencia-de-momentum-calor-y-masa-computacional