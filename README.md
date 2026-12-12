# Análisis Cinemático de Mecanismo de Cuatro Barras: Posición, Velocidad y Aceleración

> **Enfoque:** Mecánica Aplicada / Cinemática de Mecanismos / Simulación Numérica y Análisis Experimental  
> **Contexto:** Informes desarrollados en equipo en el marco de mi formación en Ingeniería Mecatrónica (Mecanismos — ITM, Medellín, Colombia).

## 📌 Resumen del proyecto
Estudio integral de cinemática de un mecanismo de cuatro barras a través de tres etapas complementarias: **análisis de posición**, **análisis de velocidad** y **análisis de aceleración**[cite: 27, 45, 69]. Se contrastan metodologías teóricas (ecuaciones de lazo vectorial y determinantes), simulaciones numéricas (Siemens NX / NX 12.0), métodos gráficos y validaciones experimentales/comparativas de error[cite: 28, 43, 47, 50, 72, 82].

## 🎯 Objetivos y alcance
- Determinar ángulos de eslabones, ángulo de transmisión ($\mu$) y condiciones de Grashof y posiciones estacionarias/colineales en el análisis de posición[cite: 29, 30, 41].
- Calcular y simular velocidades angulares ($\omega_3$, $\omega_4$) y lineales ($V_A$, $V_B$, $V_{B/A}$) a lo largo del ciclo de movimiento[cite: 47, 50, 51].
- Obtener y contrastar aceleraciones angulares ($\alpha_3$, $\alpha_4$) y lineales ($A_A$, $A_B$, $A_{B/A}$) mediante cálculo teórico y simulación numérica[cite: 72, 74, 82].
- **Alcance:** Análisis cinemático teórico, gráfico, simulado en NX y experimental/comparativo (sin análisis dinámico de fuerzas ni diseño de fabricación industrial)[cite: 28, 39, 47, 72].

## 🛠️ Arquitectura / Metodología / Herramientas
- **Herramientas y software:** Siemens NX / NX 12.0, hojas de cálculo/cálculo numérico (Excel / MATLAB), dibujo técnico en papel milimétrico y prototipo físico en MDF (escala 1:4 en posición)[cite: 28, 39, 51, 82].
- **Metodología:**
  1. **Posición (`INFORME1.Mecanismos.pdf`):** Evaluación de configuraciones abierta y cruzada, límites de $\mu$, posición estacionaria, simulación en NX, trazado gráfico y prototipo en MDF (escala 1:4) con cálculo de errores absoluto y relativo[cite: 27, 29, 30, 39, 43].
  2. **Velocidad (`INFORME2.pdf`):** Planteamiento del lazo vectorial, resolución por determinantes ($2\times2$), simulación en NX 12.0 y triángulos de velocidades en 5 configuraciones, comparando errores frente al método numérico[cite: 45, 47, 48, 50, 51, 67, 68].
  3. **Aceleración (`INFORME3.pdf`):** Formulación de aceleraciones normales y tangenciales por lazo vectorial, cálculo teórico, simulación en NX 12.0 y diagramas en 5 configuraciones con análisis de discrepancias numéricas vs. teóricas[cite: 69, 71, 72, 74, 82].

## 📂 Estructura del repositorio
```text
├── docs/          # Informes técnicos en PDF (posición, velocidad y aceleración)
├── data-models/ # Archivos de cálculo, modelos o evidencias complementarias (si aplica)
└── README.md
