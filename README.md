# Calibración econométrica del modelo de Vasicek (1977) sobre el bono del Tesoro de EE. UU. a 10 años

Este proyecto calibra el modelo de Vasicek (1977) con datos reales del rendimiento del Tesoro de EE. UU. a 10 años (`^TNX`, Yahoo Finance, 2021–2026). Se deriva la solución exacta de la ecuación diferencial estocástica de Ornstein-Uhlenbeck, que equivale a un AR(1) en tiempo discreto. Ese AR(1) se estima por MCO con datos diarios, y de sus coeficientes se recuperan los parámetros estructurales (κ, θ, σ). Después se contrastan los supuestos del modelo y se simulan trayectorias de la tasa a un año.

![Rendimiento del Tesoro a 10 años](01_serie_tnx.png)

## La idea: teoría + econometría

**Vasicek** es la teoría. Propone que la tasa corta se mueve hacia un nivel de equilibrio:

```
dr_t = κ(θ − r_t) dt + σ dW_t
```

Esa ecuación está en tiempo continuo y tiene tres parámetros que nadie observa. Los datos de mercado son diarios. La **econometría** es lo que conecta ambas cosas:

1. **Discretización.** Con el lema de Itô se obtiene la solución exacta, que es un AR(1): `r_t = β₀ + β₁ r_{t−1} + η_t`.
2. **Estimación.** Se estima el AR(1) por MCO con los datos del `^TNX`.
3. **Recuperación de parámetros.** Con el mapeo analítico entre ambos modelos:

   | Parámetro de Vasicek | Fórmula |
   |---|---|
   | κ (velocidad de reversión) | `−ln(β₁) / Δt` |
   | θ (tasa de equilibrio) | `β₀ / (1 − β₁)` |
   | σ (volatilidad) | `σ_η · √( −2 ln(β₁) / (Δt (1 − β₁²)) )` |

   con Δt = 1/252 (días hábiles).
4. **Validación.** Se contrastan estacionariedad, autocorrelación, heterocedasticidad y normalidad de los residuos, y se corrige la inferencia donde hace falta.

## Resultados

Muestra: 1.421 observaciones diarias (1.420 transiciones), enero de 2021 a agosto de 2026. Última tasa observada: 4,76 %.

| Estimación | Valor |
|---|---|
| β₀ | 0,0001245 (t = 2,40) |
| β₁ | 0,997205 (t = 705,4) |
| σ_η (desv. residual diaria) | 0,000603 (≈ 6 pb) |
| **κ** | **0,7054** anual |
| **θ** | **4,46 %** anual |
| **σ** | **0,96 %** anual |
| Vida media del shock | 247,6 días hábiles (≈ 0,98 años) |

**Diagnósticos de los residuos**

| Prueba | Resultado |
|---|---|
| ADF (raíz unitaria) | t = −1,87, p = 0,347: no se rechaza raíz unitaria |
| Breusch-Godfrey (5 y 10 rezagos) | p = 0,130 y 0,350: sin autocorrelación |
| Breusch-Pagan | p = 0,036: heterocedasticidad |
| ARCH de Engle (5 rezagos) | p ≈ 0: agrupamiento de volatilidad |
| Jarque-Bera | p ≈ 5,5×10⁻¹⁷: no normalidad (curtosis 4,09) |

**Correcciones aplicadas**
- Errores estándar robustos **HC3** (MacKinnon-White) frente a la heterocedasticidad. Los estimadores puntuales no cambian, solo la inferencia.
- **Bootstrap residual** en la simulación frente a la no normalidad, para conservar las colas pesadas sin cambiar la estructura de Vasicek.

![Residuos y Q-Q plot](02_residuos_qq.png)

## Simulación a 1 año

Se simulan 100 trayectorias a 252 días con Euler-Maruyama, partiendo de r₀ = 4,76 %. Se comparan shocks gaussianos contra shocks por bootstrap residual.

| | Media a 1 año | Intervalo 95 % |
|---|---|---|
| Shocks gaussianos | 4,60 % | [3,08 %, 5,88 %] |
| Bootstrap residual | 4,65 % | [3,32 %, 6,08 %] |

La deriva de Vasicek empuja la tasa desde 4,76 % hacia θ = 4,46 %, pero con una vida media cercana a un año la convergencia es lenta.

![Trayectorias simuladas](03_trayectorias_gauss_vs_bootstrap.png)

![Distribución terminal](04_distribucion_terminal.png)

## Limitaciones

- **La reversión a la media es débil en esta muestra.** El ADF no rechaza la raíz unitaria (p = 0,35) y β₁ = 0,9972 está muy cerca de 1. Por eso κ se estima con poca precisión.
- **θ es sensible.** Como `1 − β₁ ≈ 0,0028`, cambios muy pequeños en β₁ mueven mucho a θ = β₀ / (1 − β₁).
- **Volatilidad constante.** Vasicek supone σ fija, pero los residuos muestran efectos ARCH.
- **Normalidad.** Los residuos tienen colas más pesadas que la normal. El bootstrap lo mitiga en la simulación, pero el modelo base sigue siendo gaussiano.
- **Tasas negativas.** La difusión no depende del nivel, así que el modelo asigna probabilidad positiva a tasas negativas.
- **Un solo factor.** No permite modelar por separado pendiente y curvatura de la curva de rendimientos.
- **Simulación pequeña.** Con 100 trayectorias los intervalos tienen ruido de muestreo; para uso serio conviene aumentar `N_sim`.

Estas limitaciones motivan extensiones como el modelo CIR (1985) o modelos de volatilidad estocástica.

## Cómo ejecutarlo

```bash
git clone https://github.com/Hans-gama13/vasicek-ar1-econometrics.git
cd vasicek-ar1-econometrics
pip install -r requirements.txt
jupyter notebook vasicek_us10y.ipynb
```

El notebook descarga los datos en vivo con `yfinance`. Los resultados de este README corresponden a la ejecución del 24/09/2026; si lo corres más adelante, Yahoo Finance puede haber revisado datos y los números pueden diferir ligeramente.

## Estructura

```
vasicek-ar1-econometrics/
├── README.md
├── requirements.txt
├── vasicek_us10y.ipynb                      # derivación, estimación, diagnósticos y simulación
├── 01_serie_tnx.png                         # figuras del notebook
├── 02_residuos_qq.png
├── 03_trayectorias_gauss_vs_bootstrap.png
└── 04_distribucion_terminal.png
```

## Referencia

Vasicek, O. (1977). *An equilibrium characterization of the term structure*. Journal of Financial Economics, 5(2), 177–188.

## Autor

Hans Freyy Gavidia Magallanes
