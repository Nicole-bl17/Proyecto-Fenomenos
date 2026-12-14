# Proyecto Semestral: Modelación de techos verdes en Santiago
### Información del Curso
* **Universidad:** Pontificia Universidad Católica de Chile
* **Departamento:** Departamento de Ingeniería Química y Bioprocesos
* **Curso:** IIQ2003- Fenómenos de Transporte 
* **Profesor:** Felipe Huerta Pérez
* **Semestre:** Segundo Semestre del 2026

---

### Detalles de la Entrega
* **Integrantes:** Nicole Bardi, Yothsimay Brito, Martina Pacheco.
* **Ayudante:**  Clemente de Geyter
* **Profesor:** Felipe Huerta 
* **Fecha:** 13 de diciembre de 2026

## Descripción general
Según el Censo 2017, el 87,8 % de la población chilena vive en zonas urbanas, y en la Región Metropolitana la cifra llega al 96,3 % (INE, 2018). Al reemplazar áreas verdes por hormigón y asfalto se intensifica la isla de calor urbana. En Santiago se han medido diferencias nocturnas de hasta 9 °C entre zonas urbanas y rurales (Montaner-Fernández et al., 2020), y su intensidad se relaciona con la cantidad de vegetación y con el nivel socioeconómico de cada sector (Sarricolea et al., 2022). Esto empeora el confort térmico y aumenta la demanda de refrigeración en los edificios.

Los techos verdes son una alternativa reconocida por el MINVU y normada en la NCh 3626. Además, aparecen en los planes sectoriales de mitigación y adaptación al cambio climático para ciudades (MINVU, 2020; MINVU, 2025). Ahora bien, su aporte térmico no depende solo de la aislación del sustrato. Depende de cómo interactúan la radiación solar, la radiación de onda larga, la convección, la evapotranspiración y la conducción a través de las capas del techo.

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
Cielo despejado (condición típica del verano en Santiago).
Temperatura interior $T_{int}$ constante.
La vegetación no tiene masa térmica: solo intercepta una fracción FVC de la radiación solar. Se desprecian la conducción por los tallos y la energía de fotosíntesis y respiración.
No hay precipitación ni escorrentía durante el período simulado.

## Modelo Matematico
**Ecuación gobernante** (en cada capa $i$):
 
$$\rho_i c_i \frac{\partial T}{\partial t} = \frac{\partial}{\partial z}\left(k_i \frac{\partial T}{\partial z}\right) \quad\Rightarrow\quad \frac{\partial T}{\partial t} = \alpha_i \frac{\partial^2 T}{\partial z^2}, \qquad \alpha_i = \frac{k_i}{\rho_i c_i}, \qquad i = \begin{cases} s, & 0 < z < L_s \\ c, & L_s < z < L \end{cases}$$
 
**Condición inicial:** $T(z, 0) = T_0$
 
**CB1, balance de energía en la superficie ($z = 0$):**

$$-k_s \frac{\partial T}{\partial z}\Big|_{z=0} = q_G = (1-FVC)(1-A_s)\,Q_{sol}(t) + \varepsilon_s\,\varepsilon_{atm}\,\sigma T_a^4 - \varepsilon_s\sigma T_s^4 - h_c (T_s - T_a) - \frac{\rho_a C_p}{\gamma (r_s + r_{av})}\left(e_s(T_s) - e_a\right)$$

con:
* Radiación solar periódica, con $t = 0$ al amanecer (Aguareles et al., 2023): $Q_{sol} = Q_{max}\sin(\pi t_d/t_f)$ si $0 \le t_d \le t_f$ y $Q_{sol} = 0$ de noche, donde $t_d = t \bmod 24$ h.
* Emisividad atmosférica de cielo despejado (FAO-56, ec. 39): $\varepsilon_{atm} = 1 - (0.34 - 0.14\sqrt{e_a})$, con $e_a$ en kPa. La superficie absorbe una fracción $\varepsilon_s$ de esa radiación.
* Presión de vapor de saturación (FAO-56, ec. 11): $e_s(T) = 0.61078\,\exp\left(\frac{17.27\,T_c}{T_c + 237.3}\right)$ kPa, con $T_c$ en °C.
* Presión de vapor del aire (FAO-56, ec. 19): $e_a = HR \cdot e_s(T_a)$.

**Condición de interfaz ($z = L_s$):** continuidad de temperatura y de flujo de calor
 
$$T(L_s^-) = T(L_s^+), \qquad -k_s \frac{\partial T}{\partial z}\Big|_{L_s^-} = -k_c \frac{\partial T}{\partial z}\Big|_{L_s^+}$$
 
**CB2, convección con el aire interior ($z = L$):**
 
$$-k_c \frac{\partial T}{\partial z}\Big|_{z=L} = h_{in}(T_L - T_{int}) = q_{int}$$

## Parametros Utilizados
| Parámetro | Símbolo | Valor | Fuente |
|---|---|---|---|
| Espesores de sustrato / hormigón | $L_s,\ L_c$ | 0,15 / 0,10 m | Rango de la literatura |
| Propiedades del sustrato | $\rho_s,\ c_s,\ k_s$ | 1210 kg/m³, 1307 J/kg K, 0,27 W/m K | Aguareles et al. (2023) |
| Propiedades del hormigón | $\rho_c,\ c_c,\ k_c$ | 2300 kg/m³, 1000 J/kg K, 1,50 W/m K | Aguareles et al. (2023) |
| Irradiancia máxima / horas de luz | $Q_{max},\ t_f$ | 800 W/m², 14 h | Aguareles et al. (2023) |
| Albedo / cobertura vegetal | $A_s$, FVC | 0,26 / 0,50 | Aguareles et al. (2023) |
| Temperatura del aire | $T_a$ | 22,0 °C | DMC, Quinta Normal, media de enero 1991-2020 |
| Humedad relativa | $HR$ | 52 % → $e_a$ = 1,37 kPa | climate-data.org, enero 1991-2021; FAO-56 |
| Temperatura interior | $T_{int}$ | 24 °C | Rango de confort de verano 23-26 °C (MINSAL, citado en U. de Chile, 2024) |
| Velocidad del viento | $u$ | 4 m/s | Valor convencional de NCh853 |
| Coef. convectivo exterior | $h_c = 2.8 + 3.0\,u$ | 14,8 W/m² K | Watmuff et al. (1977) |
| Coef. superficial interior | $h_{in} = 1/R_{si}$ | 7,7 W/m² K | NCh853:2014 ($R_{si}$ = 0,13 m² K/W) |
| Emisividad del sustrato | $\varepsilon_s$ | 0,90 | NCh853 (superficies no metálicas) |
| Presión atmosférica (527 m) | $P$ | 95,2 kPa | FAO-56, ec. 7 |
| Constante psicrométrica | $\gamma = 0.665\times10^{-3}P$ | 0,0633 kPa/K | FAO-56, ec. 8 |
| Densidad / calor específico del aire | $\rho_a,\ C_p$ | 1,11 kg/m³, 1013 J/kg K | FAO-56 |
| Resistencia estomática | $r_s$ | 100 s/m | FAO-56 |
| Resistencia aerodinámica | $r_{av} = 208/u$ | 52 s/m | FAO-56 |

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
 
En cada paso de tiempo se actualizan primero los nodos interiores, luego la interfaz y finalmente las dos condiciones de borde, con las temperaturas nuevas de los nodos vecinos.
 
### Régimen periódico
La condición inicial uniforme no representa un día real. El tiempo característico de difusión del sustrato es $L_s^2/\alpha_s \approx 37$ h, así que un solo día de simulación queda dominado por la condición inicial. Por eso se simulan **5 días** y se analiza solo el último, cuando cada día ya se repite igual al anterior.

### Cantidades de interés ingenieril
* Flujo de calor hacia el interior del edificio: $q_{int}(t) = h_{in}(T_L - T_{int})$ [W/m²]. Si es positivo, el techo le entrega calor al edificio; si es negativo, el edificio pierde calor por el techo.
* Energía diaria transmitida al edificio: $E_{int} = \int_{día} q_{int}\,dt$ [kJ/m²], calculada con la regla del trapecio.
* Temperaturas máximas y mínimas de la superficie ($T_s$) y de la cara interior ($T_L$).
 
 ## Independencia de grilla

| $n_z$ | $\Delta z$ [mm] | $\Delta t$ [s] | $T_{s,max}$ [°C] | $T_{L,max}$ [°C] | $E_{int}$ [kJ/m²] | Cambio de $E_{int}$ |
|---|---|---|---|---|---|---|
| 51 | 5,00 | 17,25 | 23,6761 | 23,3384 | -549,102 | - |
| 101 | 2,50 | 4,31 | 23,6770 | 23,3385 | -549,052 | 0,0091 % |
| 201 | 1,25 | 1,08 | 23,6773 | 23,3385 | -549,075 | 0,0041 % |

Al refinar la grilla, los resultados cambian menos de 0,01 %, por lo que se trabaja con **$n_z = 101$**.

<p align="center">
  <img src="./Resultados/fig4_independencia_grilla.png" alt="Independencia de grilla" width="500"/>
</p>

 
## Validación
Se usó un caso límite con solución analítica. Con $Q_{max} = 0$ (sin sol), todas las condiciones de borde son constantes y, después de varios días, el techo llega a un estado estacionario. En ese estado se comporta como una pared compuesta en serie: el perfil de temperatura es lineal en cada capa y el flujo es

$$q = \frac{T_s - T_{int}}{R_{tot}}, \qquad R_{tot} = \frac{L_s}{k_s} + \frac{L_c}{k_c} + \frac{1}{h_{in}}$$

Se simularon 20 días sin sol y el resultado se comparó con esta solución, usando la $T_s$ entregada por la simulación. Tras 20 días simulados, el flujo numérico coincide con el analítico (-10,2554 W/m²) y el error máximo en el perfil es del orden de $10^{-10}$ K. Esto confirma que la interfaz y las dos condiciones de borde están bien implementadas.


## Instrucciones ejecución código 

### Requisitos
Se ha utilizado el lenguaje de programación Python, específicamente la versión Python 3. Las librerías necesarias para la ejecución del código corresponden a

* **NumPy:** Utilizada para el manejo matricial y operaciones numéricas.
* **MatPlotLib:** Utilizada para la visualización y generación de gráficos.

Si no cuenta con estas librerías instaladas, debe utilizar el comando ***pip install numpy matplotlib*** en la terminal.

### Ejecución

En primer lugar, se debe crear una copia exacta de este repositorio en su computador. Para esto existen varias opciones como la descarga del archivo ***.zip***. Para esto, se debe hacer click en el botón verde **Code** en la parte superior de la página y seleccionar la opción **Download ZIP**. Luego, se debe descomprimir el archivo descargado, y abrir la nueva carpeta descomprimida en el editor de código utilizado. De esta manera, al seleccionar el archivo dentro de la carpeta **Código principal** con la extensión ***.ipynb***, se puede ejecutar el código.

### Parámetros modificables
Todos los parámetros físicos están definidos al inicio del notebook. Los más relevantes para explorar el sistema son:
* **`FVC`:** fracción de cobertura vegetal (entre 0 y 1).
* **`T_a`:** temperatura del aire exterior [K].
* **`Q_max`, `t_f`:** irradiancia máxima [W/m²] y horas de luz [s].
* **`L_s`, `L_c`:** espesores de sustrato y hormigón [m]. En numero entero.
** **`n_dias`:** días simulados. El número de nodos se elige al llamar a la función, por ejemplo `simular(101, n_dias)`.


## Resultados
### Caso base (FVC = 0,5; $T_a$ = 22 °C; $T_{int}$ = 24 °C)
* La temperatura superficial oscila entre 16,4 °C (al amanecer) y 23,7 °C (unas 7 h después del amanecer).
* La cara interior de la losa se mantiene entre 23,0 y 23,3 °C. La oscilación superficial (~7,3 °C) llega al interior reducida a ~0,3 °C (un 4,5 %) y con un desfase de casi 10 h.
* El flujo hacia el interior va entre -7,6 y -5,1 W/m², y la energía diaria es $E_{int}$ = -549 kJ/m². El techo saca calor del edificio todo el día, porque la temperatura media del aire (22 °C) es menor que la interior (24 °C) y la superficie se enfría por evapotranspiración y radiación de onda larga.
* En el perfil se ve el quiebre en la interfaz: como $k_c/k_s \approx 5{,}6$, casi toda la caída de temperatura ocurre en el sustrato (~6,3 °C) y muy poca en el hormigón (~0,5 °C).

<p align="center">
  <img src="./Resultados/fig1_temperaturas.png" alt="Temperaturas" width="420"/>
  <img src="./Resultados/fig3_flujo_interior.png" alt="Flujo interior" width="420"/>
</p>
<p align="center">
  <img src="./Resultados/fig2_perfil.png" alt="Perfil de temperatura" width="420"/>
</p>

### Efecto de la cobertura vegetal
Se varió FVC entre 0 y 0,75 con la temperatura media de enero (22,0 °C) y con la máxima media de enero (30,4 °C), que representa un día caluroso:

| $T_a$ [°C] | FVC | $T_{s,max}$ [°C] | $E_{int}$ [kJ/m²/día] |
|---|---|---|---|
| 22,0 | 0,00 | 29,90 | -255,9 |
| 22,0 | 0,25 | 26,92 | -397,5 |
| 22,0 | 0,50 | 23,68 | -549,1 |
| 22,0 | 0,75 | 20,14 | -711,5 |
| 30,4 | 0,00 | 33,02 | +187,3 |
| 30,4 | 0,25 | 30,31 | +59,1 |
| 30,4 | 0,50 | 27,37 | -77,5 |
| 30,4 | 0,75 | 24,17 | -223,6 |

En el día caluroso, sin sombra vegetal el techo le entrega ~187 kJ/m² diarios al edificio. Con FVC = 0,5 la temperatura superficial máxima baja ~5,7 °C y el techo pasa a sacarle calor (-77,5 kJ/m²): una diferencia de ~265 kJ/m² al día, equivalente a ~7,4 kWh de calor diario para un techo de 100 m². El techo deja de transmitir calor en neto a partir de FVC ≈ 0,36. Cada aumento de 0,25 en la cobertura reduce la carga diaria en 130 a 160 kJ/m².

<p align="center">
  <img src="./Resultados/fig6_cobertura_vegetal.png" alt="Efecto de la cobertura vegetal" width="700"/>
</p>

## Limitaciones del modelo
* $T_a$ es constante, así que no se representa el ciclo diario del aire. Los escenarios de 22,0 y 30,4 °C funcionan como referencia de un día medio y uno caluroso.
* Se supone cielo despejado; con nubosidad cambiaría la radiación de onda larga.
* FVC solo controla la sombra: la evapotranspiración no depende de FVC, por lo que FVC = 0 no equivale a un techo sin vegetación.
* La humedad y las propiedades del sustrato son constantes, aunque en realidad dependen del contenido de agua.
* Los parámetros de evapotranspiración ($r_s$, $e_a$) dependen de varias cosas, por lo que pueden no ser tan representativos y son los que más influyen en la temperatura superficial.

## Referencias bibliográficas
1. Aguareles, M., Calvo-Schwarzwalder, M., Font, F., & Myers, T. G. (2023). A mathematical model for the energy stored in green roofs. *Applied Mathematical Modelling*, 115, 513-540. https://doi.org/10.1016/j.apm.2022.10.042
2. Allen, R. G., Pereira, L. S., Raes, D., & Smith, M. (1998). *Crop evapotranspiration: Guidelines for computing crop water requirements* (FAO Irrigation and Drainage Paper 56). FAO.
3. Climate-Data.org. (s.f.). Clima Santiago (Chile). https://es.climate-data.org/location/938/
4. Cook, L. M., & Larsen, T. A. (2020). Towards a performance-based approach for multifunctional green roofs: An interdisciplinary review. *Building and Environment*, 188, 107489.
5. Dirección Meteorológica de Chile. Normales climatológicas 1991-2020, estación Quinta Normal.
6. INE. (2018). Síntesis de resultados Censo 2017.
7. Instituto Nacional de Normalización. (2014). *NCh853:2014. Componentes y elementos para la edificación — Resistencia térmica y transmitancia térmica — Método de cálculo*. INN.
8. MINVU. (2020). Lanzamiento NCh 3626:2020 Techos Verdes - Terminología, clasificación y requisitos.
9. Montaner-Fernández, D., Morales-Salinas, L., Rodriguez, J. S., Cárdenas-Jirón, L., Huete, A., Fuentes-Jaque, G., Pérez-Martínez, W. y Cabezas, J. (2020). Spatio-Temporal Variation of the Urban Heat Island in Santiago, Chile during Summers 2005--2017. \textit{Remote Sensing}, \textit{12}(20), Artículo 3345. https://doi.org/10.3390/rs12203345
10. Sarricolea, P., Smith, P., Romero-Aravena, H., Serrano-Notivoli, R., Fuentealba, M. y Meseguer-Ruiz, O. (2022). Socioeconomic inequalities and the surface heat island distribution in Santiago, Chile. \textit{Science of the Total Environment}, \textit{832}, Artículo 155152. https://doi.org/10.1016/j.scitotenv.2022.155152
11. Universidad de Chile. (2024). *Informe ejecutivo: Evaluación de confort térmico, Facultad de Filosofía y Humanidades* (rangos basados en ORD. B33 N° 4449 del Ministerio de Salud).
12. Watmuff, J. H., Charters, W. W. S., & Proctor, D. (1977). Solar and wind induced external coefficients for solar collectors. *Revue Internationale d'Héliotechnique*, 2, 56.
13. Huerta, F. MOOC Transferencia de Calor y Masa Computacional, Módulos 3 y 4. Pontificia Universidad Católica de Chile.
