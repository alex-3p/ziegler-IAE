
# 🧠 Comparación de Controladores P, PI y PID  
### Métodos Ziegler–Nichols vs IAE

Este proyecto implementa y compara controladores **P, PI y PID** utilizando dos metodologías clásicas de sintonización:

- **Ziegler–Nichols**
- **IAE (Integral of Absolute Error)**

El objetivo es analizar el desempeño dinámico de cada controlador frente a un sistema de primer orden con retardo, evaluando su respuesta ante una señal de referencia común.

---

## ⚙️ Descripción General

El script:
- Define un modelo dinámico del proceso
- Calcula las ganancias de control para P, PI y PID
- Ejecuta simulaciones en **Simulink**
- Grafica y compara los resultados obtenidos

Todo el análisis se realiza bajo las mismas condiciones para garantizar consistencia y trazabilidad.

---

## 🧩 Modelo del Proceso

Sistema de primer orden con retardo:

```matlab
kp  = 1.747;
tao = 28.22;
th  = 4.57;

num = kp;
den = [tao 1];
```

---

## 🔧 Métodos de Sintonización

### 1️⃣ Ziegler–Nichols
- Ajuste rápido
- Respuesta agresiva
- Mayor sobreimpulso

### 2️⃣ IAE (Integral of Absolute Error)
- Minimiza el error absoluto acumulado
- Respuesta más estable
- Mejor desempeño en régimen permanente

---

## 📊 Resultados

Se generan:
- Respuestas individuales para P, PI y PID
- Comparación directa entre Ziegler–Nichols e IAE
- Análisis visual de estabilidad y seguimiento

---

## 🛠️ Requisitos

- MATLAB
- Simulink
- Archivo `ModelosCom.slx`

---

## ▶️ Ejecución

```matlab
run comparacion_PID.m
```

---

## 🎯 Aplicaciones

- Control automático
- Prácticas académicas
- Análisis de desempeño dinámico
- Comparación de métodos de sintonización

---

## 📌 Autor

**Jose Alexander Ríos Trespalacios**  
Software Developer · Python Backend & Integration Engineer · Telecommunications Engineer
