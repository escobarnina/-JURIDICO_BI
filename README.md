# JURIDICO_BI - Sistema de Business Intelligence Jurídico

Sistema de Business Intelligence desarrollado con Dash (Python) para visualización y análisis de datos jurídicos. El sistema obtiene datos desde un endpoint GraphQL, los almacena en SQL Server y genera dashboards interactivos.

## 🚀 Características

- **Dashboards Interactivos**: Visualización de datos con gráficos interactivos usando Plotly
- **Análisis de Ingresos**: Por fecha, por materia jurídica
- **Top Clientes**: Identificación de los principales clientes
- **Predicción de Contratos**: Modelo de regresión lineal para predecir contratos futuros
- **Segmentación de Clientes**: Clustering con K-Means para segmentar clientes
- **Sincronización Automática**: Actualización de datos desde GraphQL

## 📋 Requisitos

- Python 3.10+
- SQL Server (local o remoto)
- Acceso a endpoint GraphQL

## 🛠️ Instalación Local

### 1. Clonar el repositorio

```bash
git clone https://github.com/escobarnina/-JURIDICO_BI.git
cd JURIDICO_BI
```

### 2. Crear entorno virtual

```bash
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Configurar variables de entorno

Crear un archivo `.env` con las siguientes variables:

```env
DB_HOST=localhost
DB_PORT=1433
DB_NAME=bi_juridico
DB_USER=sa
DB_PASSWORD=YourStrong@Passw0rd
GRAPHQL_URL=http://localhost:8080/graphql
```

### 5. Configurar base de datos

Ejecutar el script de inicialización:

```bash
# Si usas SQL Server local, ejecuta init.sql en tu servidor
# O usa docker-compose para levantar SQL Server automáticamente
```

### 6. Ejecutar con Docker Compose (Recomendado)

```bash
docker-compose up -d
```

La aplicación estará disponible en `http://localhost:8050`

### 7. Ejecutar sin Docker

```bash
python dashboards.py
```

## 🐳 Docker

### Construir imagen

```bash
docker build -t juridico-bi .
```

### Ejecutar contenedor

```bash
docker run -p 8050:8050 \
  -e DB_HOST=tu_host \
  -e DB_PORT=1433 \
  -e DB_NAME=bi_juridico \
  -e DB_USER=tu_usuario \
  -e DB_PASSWORD=tu_password \
  juridico-bi
```

## ☁️ Deployment en Render

### Opción 1: Usando render.yaml (Recomendado)

1. Conecta tu repositorio de GitHub a Render
2. Render detectará automáticamente el archivo `render.yaml`
3. Configura las variables de entorno en el dashboard de Render:
   - `DB_HOST`: Host de tu base de datos SQL Server
   - `DB_PORT`: Puerto (generalmente 1433)
   - `DB_NAME`: Nombre de la base de datos
   - `DB_USER`: Usuario de la base de datos
   - `DB_PASSWORD`: Contraseña de la base de datos
   - `GRAPHQL_URL`: URL de tu endpoint GraphQL

### Opción 2: Configuración Manual

1. En Render, crea un nuevo **Web Service**
2. Conecta tu repositorio de GitHub
3. Configura:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn dashboards:app.server --bind 0.0.0.0:$PORT`
4. Agrega las variables de entorno necesarias
5. Render asignará automáticamente un puerto (variable `$PORT`)

### Base de Datos en Render

Render no ofrece SQL Server directamente. Opciones:

1. **Azure SQL Database**: Servicio gestionado de Microsoft
2. **SQL Server en otro proveedor**: AWS RDS, Google Cloud SQL, etc.
3. **Base de datos externa**: Conecta a tu SQL Server existente

## 📁 Estructura del Proyecto

```
JURIDICO_BI/
├── dashboards.py          # Aplicación principal Dash
├── actualizar_bd.py       # Script de sincronización GraphQL -> SQL Server
├── init.sql              # Script de inicialización de base de datos
├── requirements.txt      # Dependencias Python
├── Dockerfile           # Configuración Docker
├── docker-compose.yml   # Orquestación Docker
├── render.yaml          # Configuración para Render
└── README.md            # Este archivo
```

## 🔧 Variables de Entorno

| Variable | Descripción | Valor por Defecto |
|----------|-------------|-------------------|
| `DB_HOST` | Host de SQL Server | `db` |
| `DB_PORT` | Puerto de SQL Server | `1433` |
| `DB_NAME` | Nombre de la base de datos | `bi_juridico` |
| `DB_USER` | Usuario de la base de datos | `sa` |
| `DB_PASSWORD` | Contraseña de la base de datos | `YourStrong@Passw0rd` |
| `GRAPHQL_URL` | URL del endpoint GraphQL | `http://host.docker.internal:8080/graphql` |
| `PORT` | Puerto del servidor web (Render) | `8050` |

## 📊 Dashboards Disponibles

1. **Ingresos por Mes**: Visualización de ingresos agrupados por mes
2. **Ingresos por Materia**: Análisis de ingresos por tipo de materia jurídica
3. **Top 10 Clientes**: Clientes con mayor monto total
4. **Predicción de Contratos**: Predicción de contratos futuros usando regresión lineal
5. **Segmentación de Clientes**: Clustering de clientes usando K-Means

## 🔄 Sincronización de Datos

El sistema puede sincronizar datos desde GraphQL usando el botón "Actualizar BD" en la interfaz, o ejecutando manualmente:

```bash
python actualizar_bd.py
```

## 🐛 Solución de Problemas

### Error de conexión a la base de datos

- Verifica que SQL Server esté corriendo
- Confirma las credenciales en las variables de entorno
- Asegúrate de que el firewall permita conexiones al puerto 1433

### Error al instalar pyodbc

En sistemas Linux, instala las dependencias del sistema:

```bash
sudo apt-get update
sudo apt-get install -y unixodbc-dev
```

### Error en Render: Puerto no encontrado

Asegúrate de usar la variable `$PORT` en el comando de inicio:

```bash
gunicorn dashboards:app.server --bind 0.0.0.0:$PORT
```

## 📝 Licencia

Este proyecto es privado y de uso interno.

## 👥 Autor

Desarrollado para análisis de datos jurídicos.

