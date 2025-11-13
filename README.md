# 🤖 Serena - Chatbot de Bienestar Laboral (con IA)

Una aplicación web impulsada por **Inteligencia Artificial (Claude)** que actúa como asistente virtual especializado en evaluación de bienestar laboral. Serena ayuda a los trabajadores a evaluar su estado emocional y nivel de estrés mediante una conversación natural y empática.

## 🌐 Estado en Producción

**URL de Producción**: https://chatbot-serena-833hmgs9h-david-monsalves-projects-b2790dc3.vercel.app

### Infraestructura Actual
- **Hosting**: Vercel (Serverless)
- **Base de Datos**: Supabase (PostgreSQL)
- **IA**: Anthropic Claude 3.5 Haiku
- **Estado**: ✅ Activo y funcional

### Última Actualización
**Fecha**: 8 de Noviembre, 2025
- ✅ Avatar personalizado de Serena integrado
- ✅ Configuración de API corregida
- ✅ Base de datos PostgreSQL configurada
- ✅ Deployment automatizado con Vercel CLI

## ✨ Características

- 🎯 **Sistema Conversacional con IA**: Lógica impulsada por la API de Anthropic (Claude) para una interacción natural.
- 💬 **Entrevista Empática**: La IA está instruida para actuar como una psicóloga laboral, haciendo preguntas relevantes y guiando la conversación.
- 🎨 **Interfaz Moderna**: Diseño limpio, responsive y atractivo.
- 💾 **Base de Datos Robusta**: Almacena todas las conversaciones en una base de datos SQLite para seguimiento y análisis posterior.
- 📱 **100% Responsive**: Optimizado para móviles, tablets y escritorio.
- ⚡ **Fácil de Configurar**: Pocos pasos para tener el entorno local funcionando.
- 🔒 **Privacidad de Datos**: Toda la información se guarda localmente en el archivo `serena.db`.

## 🎯 Objetivo

Evaluar y ayudar a comprender el estado psicológico y de satisfacción de un trabajador a través de una entrevista en lenguaje natural, cubriendo temas como:
- Nivel de estrés laboral.
- Carga de trabajo y ambiente laboral.
- Relaciones con compañeros y supervisores.
- Balance vida-trabajo y bienestar general.

## 🚀 Instalación Rápida

### Requisitos Previos

- Python 3.8 o superior
- Navegador web moderno

### Pasos de Instalación

1. **Clonar o descargar el proyecto**
```bash
cd Chatbot\ Serena
```

2. **Crear entorno virtual**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

3. **Instalar dependencias**
```bash
pip install -r requirements.txt
```

4. **Configurar la clave de API**
   - Crea una copia del archivo `.env.example` y renómbrala a `.env`.
   - Abre el archivo `.env` y reemplaza `TU_API_KEY_DE_ANTHROPIC` con tu clave de API real de Anthropic (Claude).

5. **Ejecutar la aplicación**
```bash
python app.py
```
La primera vez que se ejecute, se creará automáticamente la base de datos `serena.db`.

6. **Abrir en el navegador**
```
http://localhost:5000
```

## 📁 Estructura del Proyecto

```
Chatbot Serena/
├── app.py                  # Backend Flask con API REST
├── chatbot_logic.py        # Lógica del chatbot con IA (Claude)
├── requirements.txt        # Dependencias de Python
├── init_db.py              # Script para inicializar la base de datos
├── serena.db               # Base de datos SQLite (generado automáticamente)
├── .env                    # Archivo de configuración con la API Key (local)
├── .env.example            # Ejemplo de archivo de configuración
├── README.md               # Este archivo
├── templates/
│   └── index.html          # Interfaz HTML principal
└── static/
    ├── style.css           # Estilos CSS
    └── script.js           # Lógica JavaScript del frontend
```

## 🔄 Lógica Conversacional

A diferencia de la versión anterior basada en reglas, este chatbot utiliza un modelo de lenguaje avanzado (LLM) para guiar la conversación.

- **Prompt del Sistema**: Se le da a la IA una personalidad y un objetivo claro: actuar como una psicóloga laboral empática.
- **Memoria de Conversación**: La IA recuerda los mensajes anteriores en la misma sesión para hacer preguntas de seguimiento relevantes.
- **Flujo Dinámico**: La conversación no sigue un guion fijo. La IA adapta sus preguntas basándose en las respuestas del usuario.
- **Finalización y Resumen**: La IA está instruida para concluir la conversación después de 7-10 preguntas y proporcionar un resumen, que luego se guarda en la base de datos.

## 🔧 Personalización

### Modificar el Comportamiento de la IA

Edita el `system_prompt` en `chatbot_logic.py` para cambiar la personalidad, el objetivo o las instrucciones de la IA:
```python
self.system_prompt = """
Actúa como una psicóloga profesional...
...
"""
```

### Cambiar el Modelo de IA

Edita la variable `self.model` en `chatbot_logic.py` para usar un modelo diferente de Anthropic:
```python
self.model = "claude-3-sonnet-20240229"
```

## 🛠️ Tecnologías Utilizadas

### Backend
- **Framework**: Flask 3.0.3 (Python)
- **IA**: Anthropic Claude 3.5 Haiku
- **ORM**: SQLAlchemy 2.0.31

### Frontend
- **HTML5, CSS3, JavaScript (Vanilla)**
- **Diseño**: Responsive con Flexbox
- **Fuentes**: Google Fonts (Poppins)

### Base de Datos
- **Desarrollo**: SQLite (local)
- **Producción**: PostgreSQL via Supabase
- **Driver**: psycopg2-binary 2.9.9

### Infraestructura
- **Hosting**: Vercel (Serverless Functions)
- **Database**: Supabase (PostgreSQL managed)
- **Variables de Entorno**: `.env` local / Vercel Environment Variables
- **Deployment**: Vercel CLI con GitHub integration

## ☁️ Deployment en Vercel

### Configuración del Proyecto

El proyecto está configurado con `vercel.json`:
```json
{
  "name": "chatbot-serena",
  "version": 2,
  "builds": [
    {
      "src": "app.py",
      "use": "@vercel/python"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "app.py"
    }
  ]
}
```

### Variables de Entorno Requeridas

En Vercel, configura las siguientes variables de entorno:

1. **ANTHROPIC_API_KEY**: Tu clave de API de Claude
   - Importante: Sin saltos de línea al final
   - Formato: `sk-ant-api03-...`

2. **DATABASE_URL**: URL de conexión a PostgreSQL (Supabase)
   - Formato: `postgresql://user:password@host:port/database`

### Comandos de Deployment

```bash
# Deployment a producción
vercel --prod

# Ver logs en tiempo real
vercel logs [deployment-url]

# Listar deployments
vercel ls

# Gestionar variables de entorno
vercel env ls
vercel env add VARIABLE_NAME production
vercel env rm VARIABLE_NAME production
```

### Troubleshooting

**Problema**: Error de autenticación con API de Claude
- **Solución**: Verificar que `ANTHROPIC_API_KEY` no tenga saltos de línea
- **Comando**: Usar `tr -d '\n'` al agregar la variable

**Problema**: Vercel Authentication Protection bloqueando peticiones
- **Solución**: Desactivar en Settings → Deployment Protection

## 🗄️ Configuración de Supabase

### Base de Datos PostgreSQL

El proyecto usa Supabase como base de datos en producción. La aplicación cambia automáticamente entre SQLite (desarrollo) y PostgreSQL (producción) basándose en la variable `DATABASE_URL`.

### Esquema de la Base de Datos

```sql
CREATE TABLE conversations (
    id SERIAL PRIMARY KEY,
    session_id VARCHAR(255) NOT NULL,
    conversation_history TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Variables de Entorno de Supabase

Vercel proporciona automáticamente estas variables al vincular con Supabase:
- `POSTGRES_URL`: URL de conexión principal
- `POSTGRES_PRISMA_URL`: URL para Prisma ORM
- `POSTGRES_URL_NON_POOLING`: URL sin connection pooling
- `SUPABASE_URL`: URL de la API de Supabase
- `SUPABASE_ANON_KEY`: Clave anónima pública
- `SUPABASE_SERVICE_ROLE_KEY`: Clave de servicio (privada)

**Nota**: La aplicación usa `DATABASE_URL` que debe apuntar a `POSTGRES_URL`.

## 🎨 Avatar Personalizado

El proyecto incluye un avatar personalizado de Serena:
- **Ubicación**: `static/serena-avatar.png`
- **Tamaño**: 2.7 MB
- **Uso**: Header (80px) y mensajes del chat (36px)
- **Características**: Circular, con animación flotante

## 🚀 Mejoras Futuras Sugeridas

- [x] **Base de datos**: Migrar de JSON a una base de datos (¡Hecho! Se usa SQLite/PostgreSQL).
- [x] **Deployment en producción**: Configurado en Vercel con Supabase
- [x] **Avatar personalizado**: Imagen profesional de Serena integrada
- [ ] **Autenticación**: Sistema de login para usuarios.
- [ ] **Panel de administración**: Dashboard con estadísticas de las conversaciones guardadas.
- [ ] **Reportes visuales**: Gráficos de evolución de estrés basados en los datos de la BD.
- [ ] **Exportar a PDF**: Descargar resúmenes de conversaciones.
- [ ] **Docker**: Containerización para fácil despliegue.

## 📄 Licencia

Este proyecto es de **uso libre** para fines educativos y comerciales.
# serena-ai-cotizacion
