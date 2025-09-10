# 🛡️ Implementación de Horusec en Proyectos CI/CD

Este proyecto documenta la integración de **Horusec** como herramienta de análisis estático de código fuente y detección de vulnerabilidades en un entorno automatizado con **GitHub Actions** y **Docker**.

---

## 📌 Características Principales

- ✅ **Soporte multilenguaje** sin configuración adicional
- 🔁 **Integración automatizada con GitHub Actions**
- 📦 **Infraestructura basada en Docker**
- 🧪 **Detección temprana de vulnerabilidades**
- 🛠️ **Plantilla lista para CI/CD**
- 📈 Mejora progresiva de calidad sin fricción inicial

---

## 🚀 Versión Usada

Se utiliza la versión `horuszup/horusec-cli:v2.9.0-beta.3`, recomendada por la comunidad debido a:

- Corrección de problemas de compatibilidad con Docker moderno
- Considerada estable a pesar del sufijo “beta”
- Última versión funcional disponible

---

## 🐳 Infraestructura Docker

### Imagen Base

```
horuszup/horusec-cli:v2.9.0-beta.3
```

### Montaje de Volúmenes

```yaml
volumes:
  - ./src:/src
  - ./.horusec:/src/.horusec
```

### Variables de Entorno en `.env`

```env
HORUSEC_CLI_DISABLE_CLEAN=true
HOST_PROJECT_PATH=/src
HORUSEC_MAX_CRITICAL_VULNERABILITY=10
HORUSEC_MAX_HIGH_VULNERABILITY=20
HORUSEC_MAX_MEDIUM_VULNERABILITY=30
HORUSEC_MAX_LOW_VULNERABILITY=50
```

### Comandos de Ejecución

```bash
docker compose -p horusec_qa -f docker-compose.horusec.yml down
docker compose -p horusec_qa -f docker-compose.horusec.yml build
docker compose -p horusec_qa -f docker-compose.horusec.yml up -d
```

---

## 🧩 Plantilla para Análisis en GitHub Actions

Estructura:
```
.github/workflows/horusec.yml
```

### Copiar plantilla al proyecto

```bash
cp remote.dist/.github/workflows/horusec.yml <project_path>/.github/workflows/horusec.yml
```

### Configurar variables en GitHub

- `HORUSEC_REPOSITORY_URL`
- `HORUSEC_SSH_PRIVATE_KEY`

### Configuración por defecto del Workflow

```yaml
on:
  pull_request:
    branches: [main]
```

---

## 🔁 Flujo del Workflow en GitHub Actions

1. 🔐 Setup SSH Deploy Key
2. 📥 Clona el repositorio Horusec
3. 📁 Crea estructura `/horusec/src`
4. 📦 Copia el código fuente
5. 🚚 Mueve el código a `/horusec/src`
6. 🧪 Ejecuta análisis con Docker Compose

---

## ✅ Resultados y Ventajas

- Eliminación de configuraciones manuales
- Portabilidad y reutilización en múltiples proyectos
- Análisis reproducible y escalable
- Adopción progresiva gracias a umbrales iniciales relajados
- Estandarización y documentación clara

---

## 🔮 Próximos Pasos

- 📉 Reducir vulnerabilidades existentes
- ⬆️ Elevar gradualmente los umbrales de calidad
- 📚 Documentar políticas internas de revisión
- 🔁 Fomentar una cultura de calidad continua

---

## 👥 Contribuciones

¡Las mejoras, sugerencias y PRs son bienvenidas para seguir optimizando esta implementación!

---
