# Kata 4 (Iteración 2) - Servicio Web de Catálogo de Videojuegos con Javalin

> **Nota:** Esta rama corresponde a la **segunda repetición deliberada** de la Kata 4. La vista general de la entrega, todas las iteraciones y los enlaces a los vídeos explicativos se encuentran en la rama principal (`master`).

## Objetivo de esta Iteración
Replicar desde cero la **Arquitectura Hexagonal (Puertos y Adaptadores)** sobre un nuevo dominio (**Catálogo de Videojuegos**), introduciendo como variación técnica respecto a la primera iteración:
- Un endpoint unificado `GET /games` con soporte para múltiples filtros opcionales (`?platform=` y `?score=`).
- Lectura y validación de parámetros numéricos (`asInteger()`) en el puerto `Input`, controlando formato no numérico (`NumberFormatException`) y rango válido (`0` a `100`).
- Respuestas JSON con cabecera `Content-Type: application/json` y código **HTTP `400 Bad Request`** ante entradas inválidas.

## Vídeos Explicativos
- **Vídeo principal (YouTube):** https://youtu.be/TsOT3WgQ2mY *(Duración: 5:12)*
- **Anexo de actualización (YouTube):** https://youtu.be/s1h_R9gU910 *(Ajustes realizados tras la actualización del enunciado: `application/json`, validación en casos de uso y control de errores HTTP `400`)*

## Entorno y Requisitos
- **JDK:** Oracle OpenJDK 27 | **Gestor:** Maven | **IDE:** IntelliJ IDEA
- **Dependencias Externas:**
  - `Javalin` (`io.javalin:javalin:7.2.4`) para levantar el servidor HTTP en el puerto `8080`.
  - `SLF4J Simple` (`org.slf4j:slf4j-simple:2.0.20`) para el registro en consola.
  - `Gson` (`com.google.code.gson:gson:2.15.0`) para serializar a JSON.
  - `JUnit Jupiter` (`org.junit.jupiter:junit-jupiter:5.11.4`, ámbito `test`) para las pruebas unitarias.

## Estructura de esta Rama (Arquitectura Hexagonal)
- **`application.model`:**
  - [`Game`](src/main/java/software/ulpgc/katas/application/model/Game.java): `record` inmutable (`id`, `title`, `platform`, `releaseYear`, `score`).
  - [`Platform`](src/main/java/software/ulpgc/katas/application/model/Platform.java): enumerado con las plataformas válidas (`PC`, `PLAYSTATION`, `XBOX`, `NINTENDO`).
- **`application.ports`:**
  - [`Input`](src/main/java/software/ulpgc/katas/application/ports/Input.java): añade `asInteger()` junto a `asString()` en `Input.Parameter`.
  - [`Output`](src/main/java/software/ulpgc/katas/application/ports/Output.java) y [`GameSerializer`](src/main/java/software/ulpgc/katas/application/ports/GameSerializer.java).
- **`application.domain`:**
  - [`UseCase`](src/main/java/software/ulpgc/katas/application/domain/UseCase.java)
  - [`FindGamesByPlatformUseCase`](src/main/java/software/ulpgc/katas/application/domain/FindGamesByPlatformUseCase.java): filtra por plataforma y lanza `IllegalArgumentException` si falta o no existe.
  - [`FindGamesByScoreUseCase`](src/main/java/software/ulpgc/katas/application/domain/FindGamesByScoreUseCase.java): filtra por puntuación mínima (`>= minScore`) y valida que esté entre `0` y `100`.
- **`infrastructure` / `infrastructure.adapters`:**
  - [`JavalinContextInput`](src/main/java/software/ulpgc/katas/infrastructure/adapters/JavalinContextInput.java): extrae `queryParam` como `String` o `Integer` (propagando `NumberFormatException`).
  - [`JsonGamesSerializer`](src/main/java/software/ulpgc/katas/infrastructure/adapters/JsonGamesSerializer.java): serializa `List<Game>` con `Gson`.
  - [`Main`](src/main/java/software/ulpgc/katas/infrastructure/Main.java): arranca Javalin en el puerto `8080`, registra `GET /games`, indica `Content-Type: application/json` y captura `IllegalArgumentException` devolviendo HTTP `400`.
- **`src/test/java`:**
  - [`FindGamesUseCasesTest`](src/test/java/software/ulpgc/katas/application/domain/FindGamesUseCasesTest.java): pruebas unitarias independientes del servidor para ambos casos de uso.

## Cómo Compilar, Probar y Ejecutar
1. Compilar y ejecutar los tests unitarios (sin arrancar Javalin):
   ```bash
   mvn clean test
   ```
2. Arrancar el servidor HTTP en el puerto `8080` desde IntelliJ (`Shift + F10` en `Main`) o por terminal:
   ```bash
   mvn exec:java -Dexec.mainClass="software.ulpgc.katas.infrastructure.Main"
   ```

## Contrato HTTP y Verificación (`curl`)
*(Comandos disponibles también en [`requests.txt`](requests.txt).)*

- **Puerto:** `8080` | **Método:** `GET` | **Ruta:** `/games` | **Content-Type:** `application/json`

### Peticiones válidas (`200 OK`)
```bash
# Catálogo completo (11 videojuegos)
curl.exe -i "http://localhost:8080/games"

# Filtro por puntuación mínima (score >= 95)
curl.exe -i "http://localhost:8080/games?score=95"

# Filtro por plataforma (insensible a mayúsculas)
curl.exe -i "http://localhost:8080/games?platform=nintendo"
```

### Peticiones inválidas (`400 Bad Request`)
```bash
# Puntuación no numérica
curl.exe -i "http://localhost:8080/games?score=noventa"

# Puntuación fuera de rango (0-100)
curl.exe -i "http://localhost:8080/games?score=200"

# Plataforma inexistente
curl.exe -i "http://localhost:8080/games?platform=sega"
```
