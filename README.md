<p align="center">
  <img src="docs/readme/banner.jpg" alt="Cuentas Claras: tus cuentas, claras en 30 segundos" width="100%">
</p>

# Cuentas Claras

**Tus cuentas, claras en 30 segundos.** Plataforma de inteligencia financiera para tiendas pequeñas en México: sube tus Excel y entiende si estás ganando, qué producto te deja más, dónde gastas de más y si te va a alcanzar el efectivo.

![Estado](https://img.shields.io/badge/estado-prototipo%20local-orange)
![React](https://img.shields.io/badge/React-19-61DAFB)
![Vite](https://img.shields.io/badge/Vite-8-646CFF)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1)
![Ollama](https://img.shields.io/badge/Ollama-local-black)

Cuentas Claras convierte los archivos de una tienda —ventas, compras, gastos y catálogo— en un tablero claro para quien no es contador. El dueño ve primero un **Inicio sencillo** con tarjetas en lenguaje llano y puede pasar a un **modo avanzado** con resumen, finanzas, productos, flujo de efectivo, alertas, proyecciones, impuestos y deudas.

> **El código calcula, la IA explica.** Todas las cifras salen de SQL y Python. La IA local (Ollama) solo redacta; una **guardia de cifras** descarta cualquier oración que incluya un número que no venga de los datos.

Funciona para abarrotes, papelerías, boutiques y otros negocios pequeños. El asistente **Clara** responde por texto o voz con hechos ya calculados, y la app sigue funcionando sin IA usando textos de plantilla.

## Capturas

| Acceso | Inicio sencillo |
| :---: | :---: |
| [![Acceso](docs/readme/acceso.jpg)](docs/readme/acceso.jpg) | [![Inicio sencillo](docs/readme/sencillo.jpg)](docs/readme/sencillo.jpg) |
| Sesión con accesos rápidos a la demostración. | Cómo te fue, ventas por mes y lo que viene en lenguaje llano. |

| Resumen | Finanzas |
| :---: | :---: |
| [![Resumen](docs/readme/resumen.jpg)](docs/readme/resumen.jpg) | [![Finanzas](docs/readme/finanzas.jpg)](docs/readme/finanzas.jpg) |
| Ventas, ganancia y gastos con comparación e indicadores. | Estado de resultados, equilibrio y margen de seguridad. |

| Productos | Flujo de efectivo |
| :---: | :---: |
| [![Productos](docs/readme/productos.jpg)](docs/readme/productos.jpg) | [![Flujo de efectivo](docs/readme/flujo.jpg)](docs/readme/flujo.jpg) |
| Margen por producto, top 5 y semáforo de inventario. | Saldo real y proyección a 30 días con rango probable. |

| Alertas | Asistente Clara |
| :---: | :---: |
| [![Alertas](docs/readme/alertas.jpg)](docs/readme/alertas.jpg) | [![Asistente Clara](docs/readme/asistente.jpg)](docs/readme/asistente.jpg) |
| Reglas deterministas, umbrales y avisos por urgencia. | Preguntas por texto o voz con cifras calculadas. |

Las capturas se tomaron ejecutando el proyecto en local (`localhost:5173`, API en `:8000`) con los datos de demostración.

## Qué incluye

- **Inicio sencillo:** «cómo te fue», ventas por mes, lo que viene, compras, impuestos y deudas en tarjetas y palabras de todos los días.
- **Resumen avanzado:** ventas, ganancia y gastos del periodo con comparación contra el trimestre anterior, datos clave y seis indicadores.
- **Finanzas:** estado de resultados, punto de equilibrio, margen de seguridad y distribución de los gastos.
- **Productos e inventario:** margen por producto, top 5 por ganancia, semáforo de existencias y dinero inmovilizado.
- **Flujo de efectivo:** entradas y salidas, saldo real y proyección a 30 días con rango pesimista-optimista.
- **Alertas:** reglas deterministas con umbrales configurables, ordenadas por urgencia y redactadas por IA.
- **Proyecciones:** pronóstico de 4, 8 o 12 semanas, escenarios «¿qué pasa si…?», utilidad, efectivo diario, presupuesto de compra y reparto de la utilidad.
- **Impuestos:** estimación de ISR e IVA, comparación RESICO / Actividades Empresariales, calendario y clasificador de deducciones.
- **Deudas:** tarjetas, créditos y proveedores; indicadores, amortización, ahorro por pago extra y estrategias avalancha y bola de nieve.
- **Importar y equipo:** Excel/CSV con mapeo por IA, revisión de filas con problemas, deshacer y accesos de solo lectura.
- **Asistente Clara:** preguntas por texto o voz, respuestas con cifras calculadas y guardia numérica.
- **Modo sin IA:** la app funciona con textos de plantilla si Ollama no está disponible.

## Cómo funciona

1. **Sube tus archivos.** Empieza por el catálogo de productos y después carga ventas, compras y gastos.
2. **Revisa el mapeo.** La IA propone qué columna es qué viendo solo encabezados y cinco filas de muestra; tú confirmas.
3. **Mira tus números.** El backend calcula KPIs, estado de resultados, equilibrio, inventario, flujo y alertas.
4. **Pregunta o actúa.** Clara explica las cifras, revisa proyecciones, impuestos y deudas, y te ayuda a decidir el siguiente paso.

## Stack tecnológico

| Capa | Tecnología | Uso |
| --- | --- | --- |
| Frontend | React 19 · Vite 8 · TypeScript 7 | Aplicación, rutas, estado y tipado. |
| Interfaz | Recharts · Framer Motion · Lucide · Inter | Gráficas, movimiento, iconos y tipografía. |
| Voz | Web Speech API | Dictado y lectura en español en Chrome y Edge. |
| Backend | FastAPI · Pydantic · SQLAlchemy Core | API REST, validación y acceso a datos. |
| Base de datos | MySQL 8 · PyMySQL · Alembic | Datos del negocio y migraciones versionadas. |
| Ingesta | pandas · openpyxl | Lectura y limpieza de Excel/CSV. |
| IA local | Ollama · llama3.2:3b | Mapeo de columnas y redacción de alertas y respuestas. |
| Pronóstico | ForecastService | Promedio móvil en fase 1, preparado para Prophet o ARIMA. |

## Requisitos

- **Python 3.12 o superior** (probado con 3.14).
- **Node.js 20 o superior** y npm (probado con 24).
- **MySQL 8** para la experiencia completa con datos de demostración.
- **Ollama** (opcional) y el modelo `llama3.2:3b`.

```bash
ollama pull llama3.2:3b
```

SQLite se usa en las pruebas automáticas y también se puede configurar como `DATABASE_URL` para una demo local.

## Base de datos

`database/cuentas_claras.sql` crea la base `cuentas_claras`, todas las tablas, la vista `v_ventas_diarias` y datos de demostración: tres tiendas con dos años de historia. `database/schema.sql` trae solo el esquema, sin datos.

**MySQL Workbench:** abre *File → Open SQL Script*, elige `database/cuentas_claras.sql` y ejecútalo.

**Terminal:**

```powershell
& "C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -u root -p < database\cuentas_claras.sql
```

Si cargaste el SQL, las tablas ya existen. Para una base vacía compatible con migraciones:

```powershell
cd backend
alembic upgrade head
```

## Puesta en marcha

### 1. Backend

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Crea `backend/.env` (no se versiona) con la conexión y los secretos:

```dotenv
DATABASE_URL=mysql+pymysql://root:CLAVE@localhost:3306/cuentas_claras?charset=utf8mb4
JWT_SECRET=un-secreto-largo-y-aleatorio
JWT_EXPIRA_HORAS=12
OLLAMA_URL=http://127.0.0.1:11434
OLLAMA_MODELO=llama3.2:3b
OLLAMA_TIMEOUT=120
CORS_ORIGENES=["http://localhost:5173","http://127.0.0.1:5173"]
MAX_ARCHIVO_MB=5
```

Genera `JWT_SECRET` con:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Arranca la API:

```powershell
uvicorn app.main:app --reload --port 8000
```

Documentación interactiva: <http://localhost:8000/docs>. Salud: <http://localhost:8000/api/salud>.

### 2. Frontend

En otra terminal, desde la raíz:

```powershell
cd frontend
npm install
npm run dev
```

Abre <http://localhost:5173>. Vite reenvía `/api` al backend en el puerto 8000, así que ambos procesos deben estar activos.

### 3. Ollama (opcional)

Instala Ollama, inicia el servicio y descarga el modelo. Si no está disponible, la app usa textos de plantilla. La URL, el modelo y el tiempo de espera se configuran en `backend/.env`.

## Accesos de demostración

La contraseña compartida es **`Demo2026!`**. La pantalla de acceso también ofrece botones rápidos.

| Cuenta | Negocio | Perfil |
| --- | --- | --- |
| `ana.ruiz@example.com` | Papelería El Lápiz Feliz | Caso base sano, temporada escolar y calculadora con margen bajo. |
| `lupita.martinez@example.com` | Abarrotes Doña Lupita | Margen neto bajo, producto de margen mínimo y costos al alza. |
| `sofia.herrera@example.com` | Boutique Brisa | Temporadas, pérdida en septiembre y flujo proyectado negativo. |
| `carlos.mendez@example.com` | Las tres | Acceso de solo lectura a varios negocios. |

## Estructura

```text
.
├── backend/
│   ├── app/
│   │   ├── api/              rutas FastAPI, autenticación JWT y permisos
│   │   ├── finance/          fórmulas, consultas SQL y KPIs
│   │   ├── forecasting/      pronósticos
│   │   ├── alerts/           reglas deterministas y redacción
│   │   ├── chat/             intención, hechos calculados y Clara
│   │   ├── ingestion/        lectura, mapeo y carga de Excel/CSV
│   │   ├── inicio/           datos del Inicio sencillo
│   │   ├── proyecciones/     escenarios, efectivo y presupuesto
│   │   ├── impuestos/        ISR, IVA y parámetros fiscales
│   │   ├── deudas/           amortización y estrategias de pago
│   │   ├── llm/              cliente Ollama y guardia de cifras
│   │   └── db/               esquema y conexión
│   ├── alembic/              migraciones
│   ├── scripts/              generación de datos de demostración
│   └── tests/                pruebas del backend
├── frontend/
│   └── src/
│       ├── pages/            Inicio, Resumen, Finanzas, Productos, Flujo, Alertas, etc.
│       ├── components/       layout, chat, gráficas y UI
│       ├── context/          sesión, periodo y chat
│       ├── hooks/            acceso a la API
│       ├── lib/              cliente API, formato, periodos y voz
│       └── styles/           estilos globales y de pantallas
├── database/                 schema.sql y cuentas_claras.sql
├── docs/                     decisiones, esquema y predictivo
├── datos_prueba/             Excel de ejemplo
└── GUIA_PROYECTO.md          recorrido rápido por el código
```

## API principal

| Método | Ruta | Uso |
| --- | --- | --- |
| POST | `/api/auth/registro`, `/api/auth/login` | Crear cuenta e iniciar sesión. |
| GET | `/api/salud` | Estado del servicio. |
| GET | `/api/empresas/{id}/inicio` | Cifras del Inicio sencillo. |
| GET | `/api/empresas/{id}/resumen` | KPIs, comparación y datos clave. |
| GET | `/api/empresas/{id}/finanzas` | Estado de resultados y punto de equilibrio. |
| GET | `/api/empresas/{id}/productos` | Margen por producto y semáforo de inventario. |
| GET | `/api/empresas/{id}/flujo` | Saldo y proyección de efectivo. |
| GET | `/api/empresas/{id}/alertas` | Alertas deterministas, opcionalmente redactadas por IA. |
| GET | `/api/empresas/{id}/proyecciones` | Pronóstico, escenarios y presupuesto. |
| GET | `/api/empresas/{id}/impuestos` | ISR, IVA y calendario fiscal. |
| GET | `/api/empresas/{id}/deudas` | Deudas, amortización y estrategias. |
| POST | `/api/empresas/{id}/chat` | Respuesta de Clara, completa o en streaming. |
| POST | `/api/empresas/{id}/importaciones/analizar` | Analizar un Excel/CSV antes de cargarlo. |
| GET, POST | `/api/empresas/{id}/accesos` | Quién puede ver el negocio y con qué permiso. |

## Cómo se calcula

- **KPIs y estado de resultados:** `backend/app/finance/`.
- **Punto de equilibrio:** gastos fijos divididos entre el margen de contribución.
- **Pronóstico:** promedio móvil como línea base; la interfaz está preparada para Prophet o ARIMA.
- **Alertas:** reglas deterministas con umbrales por empresa.
- **Impuestos y deudas:** cálculos locales en `backend/app/impuestos/` y `backend/app/deudas/`.
- **Guardia de cifras:** si el texto de la IA contiene un número que no está en los datos calculados, se descarta y se usa la plantilla.

## Pruebas

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest

cd ..\frontend
npm test
npm run build
npm run typecheck
```

Las pruebas del backend usan SQLite en memoria con el dataset completo y un LLM simulado: no requieren MySQL ni Ollama.

## Datos y privacidad

- Las sesiones usan JWT con duración configurable y permisos por empresa.
- Cada negocio queda aislado; el rol `consulta` solo puede leer.
- La IA corre en local con Ollama y solo recibe encabezados y cinco filas de muestra para mapear columnas.
- La guardia numérica evita que la IA invente cifras.
- No hay cuentas en la nube ni sincronización entre computadoras: la base de datos vive en el equipo donde se ejecuta.

## Limitaciones conocidas

- La experiencia completa requiere MySQL 8 y cargar el SQL de demostración.
- Los impuestos son una estimación orientativa, no asesoría fiscal ni contable.
- El pronóstico de fase 1 es un promedio móvil; no sustituye un modelo estacional avanzado.
- La voz funciona en Chrome y Edge.
- No existe un despliegue público estable; el proyecto está pensado para ejecutarse en local.

## Documentación

- [GUIA_PROYECTO.md](GUIA_PROYECTO.md): ejecución, mapa de carpetas y comandos.
- [docs/decisiones.md](docs/decisiones.md): decisiones técnicas y sus motivos.
- [docs/esquema.md](docs/esquema.md): tablas y relaciones.
- [docs/predictivo.md](docs/predictivo.md): proyecciones, impuestos y deudas.

> Los consejos de Cuentas Claras son orientativos y no constituyen asesoría financiera, contable ni fiscal.
