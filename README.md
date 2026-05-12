# QA API Challenge – Karate DSL

Pruebas de API REST sobre **FakeStore API** usando **Karate DSL** con JUnit 5 y reportes Cucumber.

## Estructura del proyecto

```
ejercicio-api-karate/
├── src/
│   └── test/
│       ├── java/
│       │   └── com/challenge/api/
│       │       └── runner/            # TestRunner de JUnit 5
│       └── resources/
│           ├── features/
│           │   ├── auth/
│           │   │   └── login.feature  # Escenarios de autenticación
│           │   └── products/
│           │       └── products.feature # Escenarios de productos
│           ├── data/
│           │   └── users.csv          # Datos parametrizados para login
│           └── karate-config.js       # Configuración base (URL, env)
├── build.gradle
└── README.md
```

## Escenarios cubiertos

### Autenticación (`/auth/login`)
- Login exitoso con credenciales válidas
- Login parametrizado con múltiples usuarios desde CSV
- Login con credenciales inválidas (verifica que no retorna 201)
- Validación completa de la estructura del token

### Productos (`/products`)
- Obtener todos los productos y validar estructura completa
- Obtener un producto por ID
- Obtener productos por categoría (parametrizado con 4 categorías)
- Obtener productos con límite de resultados
- Obtener productos ordenados descendente

---

## Requisitos

| Herramienta | Versión mínima |
|-------------|---------------|
| Java JDK | 17 |
| Gradle | Incluido (Wrapper) |
| Conexión a internet | Requerida |

> No se necesita instalar Gradle manualmente; el proyecto incluye **Gradle Wrapper** (`gradlew`).

## Instalación de Java 17

**Windows (Winget):**
```powershell
winget install EclipseAdoptium.Temurin.17.JDK
```

**macOS (Homebrew):**
```bash
brew install --cask temurin@17
```

**Linux:**
```bash
sudo apt-get install temurin-17-jdk
```

Verificar instalación:
```bash
java -version
```

---

## Ejecución

Desde la raíz del proyecto:

```bash
# Windows
gradlew.bat test

# macOS / Linux
./gradlew test
```

### Ejecutar solo un feature específico

```bash
# Windows
gradlew.bat test -Dkarate.options="--tags @login"

# macOS / Linux
./gradlew test -Dkarate.options="--tags @login"
```

---

## Reportes generados

Tras la ejecución, los reportes se encuentran en:

| Reporte | Ruta |
|---------|------|
| Cucumber HTML | `build/reports/tests/test/index.html` |
| Karate HTML | `build/karate-reports/karate-summary.html` |

Abrir el reporte Karate:
```powershell
# Windows
start build\karate-reports\karate-summary.html

# macOS
open build/karate-reports/karate-summary.html

# Linux
xdg-open build/karate-reports/karate-summary.html
```

---

## API bajo prueba

| Propiedad | Valor |
|-----------|-------|
| Base URL | `https://fakestoreapi.com` |
| Autenticación | Token JWT (obtenido en `/auth/login`) |
| Documentación | https://fakestoreapi.com/docs |
