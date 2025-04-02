# 📚 Plataforma de Aprendizaje Colaborativo

## 📌 Descripción del Proyecto
Este proyecto busca facilitar la conexión entre estudiantes universitarios para formar grupos de estudio, compartir conocimientos y resolver dudas de manera efectiva. La plataforma utilizará herramientas digitales para superar las barreras de horario y nivel de conocimiento.

---

## 🏗 Arquitectura del Proyecto
### 🔹 Visión General
El sistema permitirá a los estudiantes:
- Buscar compañeros de estudio con intereses similares.
- Formar grupos basados en compatibilidad horaria y nivel de conocimiento.
- Participar en foros o chats para resolver dudas.

### 🔹 Tecnologías Utilizadas
- **Frontend**: Vue.js + TailwindCSS
- **Backend**: Laravel
- **Base de Datos**: MySQL
- **Autenticación**: Sanctum

---

## 🔍 Análisis del Problema
### ❌ Problemática General
Muchos estudiantes universitarios tienen dificultades para encontrar compañeros de estudio con quienes compartir conocimientos y resolver dudas, lo que limita su aprendizaje colaborativo.

### ⚠️ Causas
- Falta de plataformas que faciliten la conexión entre estudiantes con intereses académicos similares.
- Horarios incompatibles para formar grupos de estudio presenciales.
- Dificultad para identificar personas con el mismo nivel de conocimiento en un tema.

### 🎯 Efectos
- Dificultades para resolver dudas de manera eficiente.
- Aislamiento académico y falta de interacción.
- Dependencia exclusiva de profesores para resolver inquietudes.

### 👥 ¿A Quién Afecta?
A estudiantes universitarios que buscan mejorar su aprendizaje mediante el trabajo en equipo y el intercambio de conocimientos.

### 📍 Dónde Ocurre
En universidades y plataformas de educación en línea donde los estudiantes buscan apoyo en sus estudios.

### 🏆 Importancia de la Solución
- Facilita la comprensión de conceptos.
- Mejora el desempeño académico.
- Fortalece habilidades sociales.

---

## 🚀 Funcionalidades Principales
- Búsqueda de compañeros de estudio según intereses.
- Formación automática de grupos según horarios compatibles.
- Chat o foros para resolver dudas.
- Evaluación del nivel de conocimiento.

---

## ⚙️ Guía de Instalación y Uso
### 🔹 Requisitos Previos
- Node.js y npm instalados.
- MySQL configurado.
- Cuenta en Sanctum para autenticación.

### 🔹 Instalación
```sh
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/TU_REPO.git
cd TU_REPO

# Instalar dependencias
npm install

# Ejecutar el proyecto
development: npm run dev
production: npm start
```

---

## 📖 Documentación Técnica
### 🔹 Estructura del Código
```
📁 src/
 ┣ 📂 components/   # Componentes reutilizables
 ┣ 📂 pages/        # Páginas principales
 ┣ 📂 services/     # Lógica de conexión con API
 ┗ 📂 assets/       # Archivos estáticos
```

### 🔹 API Endpoints
```
GET /api/users       -> Obtener lista de usuarios
POST /api/groups     -> Crear un grupo de estudio
```

---

## 📌 Contribuir al Proyecto
1. **Hacer fork** del repositorio.
2. Crear una nueva rama: `git checkout -b feature-nueva`.
3. Hacer commit de los cambios: `git commit -m "Descripción de cambios"`.
4. Enviar un pull request.

---

## 📄 Licencia
Este proyecto se distribuye bajo la licencia MIT.
