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
La EDP es parabólica y lineal dentro de cada capa, y la no linealidad está solo en la CB1 (términos $T_s^4$ y $e_s(T_s)$). Por eso se usó el **método de diferencias finitas explícito FTCS**, visto en el Módulo 4 del MOOC. La no linealidad de la superficie se resuelve con una **iteración de punto fijo** (Módulo 3, clase 4).
 
### Discretización
El dominio se divide en $n_z$ nodos equiespaciados, con $\Delta z = L/(n_z - 1)$. Para que la interfaz quede exactamente en un nodo ($i_s = L_s/\Delta z$), se usa $n_z - 1$ múltiplo de 5.
 
**Nodos interiores** (diferencia hacia adelante en el tiempo y central de segundo orden en el espacio):
 
$$T_i^{j+1} = T_i^j + \frac{\alpha_i \Delta t}{\Delta z^2}\left(T_{i+1}^j - 2T_i^j + T_{i-1}^j\right), \qquad 1 \le i \le n_z - 2,\ i \ne i_s$$
 
Esto se implementa en forma matricial, $\mathbf{T}^{j+1} = \mathbf{T}^j + \Delta t\,\mathbf{A}\,\mathbf{T}^j$. Las filas de $\mathbf{A}$ correspondientes a $i = 0$, $i = i_s$ e $i = n_z - 1$ quedan vacías, porque esos nodos se obtienen despejando sus condiciones.
 
**Estabilidad:** el esquema FTCS es estable si $\mathrm{Fo}_c = \alpha\,\Delta t/\Delta z^2 \le 0.5$. El paso de tiempo se fija con la difusividad más alta (la del hormigón) y $\mathrm{Fo}_c = 0.45$:
 
$$\Delta t = \frac{0.45\,\Delta z^2}{\max(\alpha_s, \alpha_c)}$$
 
**Interfaz ($i = i_s$):** se igualan los flujos usando diferencias de segundo orden hacia atrás en el sustrato y hacia adelante en el hormigón, y se despeja $T_{i_s}$:
 
$$T_{i_s} = \frac{k_s\,(4T_{i_s-1} - T_{i_s-2}) + k_c\,(4T_{i_s+1} - T_{i_s+2})}{3\,(k_s + k_c)}$$
 
**CB1 ($i = 0$):** con una diferencia de segundo orden hacia adelante,
 
$$-k_s\,\frac{-3T_0 + 4T_1 - T_2}{2\Delta z} = q_G(T_0, t) \quad\Rightarrow\quad T_0 = \frac{4T_1 - T_2}{3} + \frac{2\Delta z}{3k_s}\,q_G(T_0, t)$$
 
Como $T_0$ aparece a ambos lados, se itera $T_0^{(k+1)} = \frac{4T_1 - T_2}{3} + \frac{2\Delta z}{3k_s}\,q_G(T_0^{(k)}, t)$ hasta que $|T_0^{(k+1)} - T_0^{(k)}| < 10^{-6}$ K. La iteración converge si $\frac{2\Delta z}{3k_s}\left|\frac{\partial q_G}{\partial T_s}\right| < 1$. Con los parámetros del caso base, $|\partial q_G/\partial T_s| \approx 44$ W/m² K, por lo que se necesita $\Delta z \lesssim 9$ mm. En la práctica, con $n_z = 26$ ($\Delta z = 10$ mm) la iteración diverge, y con $n_z \ge 51$ converge en menos de 25 iteraciones.
 
**CB2 ($i = n_z - 1$):** con una diferencia de segundo orden hacia atrás,
 
$$T_L = \frac{c_{borde}\,(4T_{N-2} - T_{N-3}) + h_{in}T_{int}}{3c_{borde} + h_{in}}, \qquad c_{borde} = \frac{k_c}{2\Delta z}$$
 
En cada paso de tiempo se actualizan primero los nodos interiores, luego la interfaz y finalmente las dos condiciones de borde, con las temperaturas nuevas de los nodos vecinos (igual que en los ejemplos del curso).
 
### Régimen periódico
La condición inicial uniforme no representa un día real. El tiempo característico de difusión del sustrato es $L_s^2/\alpha_s \approx 37$ h, así que un solo día de simulación queda dominado por la condición inicial. Por eso se simulan **5 días** y se analiza solo el último. Entre el día 4 y el día 5, la energía diaria transmitida al interior cambia menos de 0,5 % y $T_{s,max}$ cambia en 0,001 °C.
 
### Cantidades de interés ingenieril
* Flujo hacia el interior: $q_{int}(t) = h_{in}(T_L - T_{int})$ [W/m²].
* Energía diaria transmitida al edificio: $E_{int} = \int_{día} q_{int}\,dt$ [kJ/m²], calculada con la regla del trapecio.
* Energía almacenada en el techo: $E(t) = \rho_s c_s\int_0^{L_s} T\,dz + \rho_c c_c\int_{L_s}^{L} T\,dz$.
* Amortiguamiento y desfase entre la oscilación de $T_s$ y la de $T_L$.
 
 ## Independencia de grilla
Se simuló el caso base con 4 grillas (siempre con $\mathrm{Fo}_c = 0.45$), comparando el último día:
 
| $n_z$ | $\Delta z$ [mm] | $\Delta t$ [s] | $T_{s,max}$ [°C] | $T_{L,max}$ [°C] | $q_{int,min}$ [W/m²] | $E_{int}$ [kJ/m²] | Error rel. $E_{int}$ |
|---|---|---|---|---|---|---|---|
| 51 | 5,00 | 17,250 | 23,8339 | 20,9087 | -3,2470 | -172,320 | - |
| 101 | 2,50 | 4,312 | 23,8348 | 20,9087 | -3,2475 | -172,343 | 1,3·10⁻⁴ |
| 201 | 1,25 | 1,078 | 23,8350 | 20,9087 | -3,2476 | -172,351 | 4,7·10⁻⁵ |
| 401 | 0,62 | 0,270 | 23,8351 | 20,9087 | -3,2476 | -172,352 | 2,2·10⁻⁶ |
 
Desde $n_z = 101$, las variables de interés cambian menos de 0,01 %. Se elige **$n_z = 101$** como grilla de trabajo: es independiente de la grilla y cada simulación de 5 días tarda unos pocos segundos.
 

 
## Validación
1. **Caso límite estacionario.** Con $Q_{max} = 0$, todas las condiciones de borde son constantes y el techo alcanza un estado estacionario. Ese estado tiene solución analítica: un perfil lineal en cada capa, con flujo $q = (T_s - T_{int})/R_{tot}$ y $R_{tot} = L_s/k_s + L_c/k_c + 1/h_{in}$. $T_s$ se obtiene resolviendo $q_G(T_s) = (T_s - T_{int})/R_{tot}$ por bisección. La solución numérica, llevada 20 días, coincide con la analítica: $T_s = 16{,}670$ °C y $q = -5{,}795$ W/m² en ambas, con un error máximo en el perfil del orden de $10^{-9}$ K. Esto verifica la implementación de la interfaz y de las dos condiciones de borde.
2. **Balance macroscópico de energía.** Durante el último día, el cambio de energía almacenada coincide con la diferencia entre el calor que entra por $z = 0$ y el que sale por $z = L$, con un error relativo del orden de $10^{-7}$.
 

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
* **`n_z`, `n_dias`:** número de nodos y días simulados.
 
**Precaución:** si se usan grillas gruesas ($n_z \le 26$) o parámetros que aumenten mucho $|\partial q_G/\partial T_s|$ (por ejemplo, $h_c$ o la evapotranspiración), la iteración de punto fijo de la CB1 puede dejar de converger. En ese caso el código imprime una advertencia y hay que refinar la grilla.

## Resultados
