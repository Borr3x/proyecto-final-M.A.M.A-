# M.A.M.A. – Manejo Activo de Mejoras y Administración

Aplicación web para registrar ingresos y gastos y generar un **presupuesto mensual y un plan de ahorro adaptados al perfil del usuario**: joven, estudiante, adulto o adulto mayor.

> Proyecto final · Individual
> **Autor:** Manuel Emiliano Borrego Guzmán · Matrícula 26070741

---

## Problema

Mucha gente no sabe a dónde se va su dinero y llega a fin de mes sin ahorro y sin haber planeado gastos fijos como renta, luz, agua, internet y despensa. Las herramientas actuales (memoria, libretas, hojas de cálculo, apps genéricas) asumen que todos los usuarios son iguales y piden configurar todo desde cero.

M.A.M.A. parte de un cuestionario corto y propone un presupuesto realista según la situación de cada persona.

## Beneficiarios

Personas de la comunidad en Tamaulipas que quieren ordenar sus finanzas personales y familiares. El prototipo se valida con cinco usuarios de prueba reales que cubren los cuatro perfiles:

| Usuario | Perfil | Situación |
|---|---|---|
| Apolonia | Adulto mayor | Ingresos fijos (campo y apoyos); gastos de salud y hogar |
| Ramiro | Adulto, ingreso variable | Contratista; cobra por obra terminada |
| Ada | Adulto sin ingreso propio | Ama de casa; gasto asignado por el hogar |
| César | Joven con empleo y estudiante | Ayudante de mantenimiento; cursos propedéuticos |
| Nadyeli | Adulto, madre soltera | Supervisora; renta, colegiaturas y emergencias |

## Cómo funciona

1. Registro / inicio de sesión
2. Cuestionario de perfil (8 a 10 preguntas)
3. Motor de reglas y presupuesto (variantes del esquema 50/30/20 ajustadas por perfil)
4. Panel principal con ingresos, gastos y ahorro
5. Alertas y reporte mensual

## Alcance

**Mínimo (se entrega sí o sí)**
- Registro e inicio de sesión
- Cuestionario de perfil
- Captura de ingresos y gastos por categoría
- Presupuesto mensual estimado según perfil
- Una meta de ahorro con avance
- Resumen mensual (ingresos, gastos, saldo)

**Esperado**
- Varias metas de ahorro y gastos planeados
- Gráficas por categoría y alertas al acercarse al límite
- Canasta básica editable con precios del usuario
- Ingresos variables por obra o proyecto (promedio de últimos meses)
- Separar gastos personales de gastos del negocio o cuadrilla
- Usuarios sin ingreso propio (gasto asignado por el hogar)
- Modo de letra grande para adultos mayores
- Exportar reporte a PDF/CSV

**Ideal (si hay tiempo)**
- Recordatorios de pagos fijos
- Simulador «¿qué pasa si…?»
- Consejos personalizados con IA
- Captura rápida desde el celular (PWA)
- Perfil familiar compartido y comparación mes contra mes

## Estado actual: prototipo 0.1

El archivo [`prototipo/index.html`](prototipo/index.html) es un **prototipo de interfaz** que funciona solo en el navegador, sin servidor ni base de datos. Los datos se guardan en el `localStorage` del navegador.

Ya incluye:
- Cuestionario de perfil y carga de los 5 usuarios de ejemplo
- Motor de reglas de presupuesto por perfil, tipo de ingreso, dependientes y vivienda
- Presupuesto con montos editables
- Registro de ingresos y gastos
- Resumen mensual con barras por categoría, alertas al 80 % y al 100 % y avance de meta de ahorro
- Modo de letra grande y tema claro/oscuro automático

Aún falta: autenticación, base de datos SQLite, gráficas con Chart.js, canasta básica editable y exportación.

> Los montos de los usuarios de ejemplo son ilustrativos, no datos reales.

Para verlo, abre `prototipo/index.html` en cualquier navegador.

## Tecnologías

- **Backend:** Python + Flask
- **Frontend:** HTML, CSS y JavaScript; Chart.js para gráficas
- **Base de datos:** SQLite
- **Herramientas:** Git/GitHub, VS Code, Figma o papel para bocetos
- **IA:** Claude / ChatGPT como apoyo para código, reglas de presupuesto y textos

## Estructura prevista del repositorio

```
mama/
├── README.md
├── prototipo/
│   └── index.html        # Prototipo de interfaz (versión actual)
├── app.py                # Servidor Flask (por construir)
├── requirements.txt
├── templates/            # Plantillas HTML
├── static/               # CSS, JS y Chart.js
├── data/
│   └── referencia.json   # Canasta básica y servicios (INEGI, CONEVAL, CFE)
└── mama.db               # Base SQLite (se genera al iniciar)
```

## Instalación (cuando exista el backend)

```bash
git clone https://github.com/<tu-usuario>/mama.git
cd mama
python -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate
pip install -r requirements.txt
flask run
```

Después abre `http://127.0.0.1:5000` en el navegador.

## Seguridad y privacidad

- No se piden datos bancarios reales.
- Las contraseñas se guardan cifradas.
- En pruebas se usan solo los datos mínimos necesarios.

## Cronograma

| Semana | Fechas | Entregable |
|---|---|---|
| 1 | 16 – 22 nov | Bocetos, modelo de datos y proyecto base |
| 2 | 23 – 29 nov | Nivel mínimo casi completo |
| 3 | 30 nov – 6 dic | Nivel esperado y retroalimentación |
| 4 | 7 – 11 dic | Prototipo final y presentación |

## Riesgos principales

| Riesgo | Mitigación |
|---|---|
| Alcance demasiado grande | Priorizar el nivel mínimo antes de pasar al siguiente |
| Reglas que no se ajustan a la realidad | Validar con usuarios y dejar todos los montos editables |
| Montos de referencia desactualizados | Valores de INEGI, CONEVAL y CFE como punto de partida; precios propios editables |
| Seguridad de datos financieros | Sin datos bancarios; contraseñas cifradas |
| Fallas el día de la presentación | Respaldo en GitHub, versión local y datos de demostración |

## Licencia

Proyecto académico. Define aquí la licencia que prefieras (por ejemplo, MIT).
