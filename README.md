# Kata 4 (Iteración 3) - Servicio Web de Catálogo de Libros con Javalin

> **Nota:** Esta rama corresponde a la **tercera repetición deliberada** de la Kata 4. La vista general de la entrega, todas las iteraciones y los enlaces a los vídeos explicativos se encuentran en la rama principal (`master`).

## Objetivo de esta Iteración
Replicar desde cero la **Arquitectura Hexagonal (Puertos y Adaptadores)** sobre un tercer dominio (**Catálogo de Libros**), consolidando el patrón con búsqueda multi-criterio en `GET /books`:
- Consulta completa del catálogo cuando no se indican filtros.
- Filtrado por autor (`?author={author}`) y por categoría (`?category={category}`).
- Validación de parámetros en los casos de uso mediante `IllegalArgumentException` y traducción en `Main` a respuestas JSON (`Content-Type: application/json`) con estado `200 OK` o `400 Bad Request`.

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
  - [`Book`](src/main/java/software/ulpgc/katas/application/model/Book.java): `record` inmutable (`isbn`, `title`, `author`, `category`, `pages`, `rating`).
  - [`Category`](src/main/java/software/ulpgc/katas/application/model/Category.java): enumerado con las categorías válidas (`FICTION`, `SCI_FI`, `FANTASY`, `HISTORY`, `BIOGRAPHY`).
- **`application.ports`:**
  - [`Input`](src/main/java/software/ulpgc/katas/application/ports/Input.java), [`Output`](src/main/java/software/ulpgc/katas/application/ports/Output.java) y [`BookSerializer`](src/main/java/software/ulpgc/katas/application/ports/BookSerializer.java).
- **`application.domain`:**
  - [`UseCase`](src/main/java/software/ulpgc/katas/application/domain/UseCase.java)
  - [`FindBookByAuthorUseCase`](src/main/java/software/ulpgc/katas/application/domain/FindBookByAuthorUseCase.java): filtra libros por autor y lanza `IllegalArgumentException` si el parámetro está vacío.
  - [`FindBookByCategoryUseCase`](src/main/java/software/ulpgc/katas/application/domain/FindBookByCategoryUseCase.java): filtra por categoría (`Category.valueOf(...)`) y lanza `IllegalArgumentException` si falta o no existe.
- **`infrastructure.adapters`:**
  - [`JavalinContextInput`](src/main/java/software/ulpgc/katas/infrastructure/adapters/JavalinContextInput.java): extrae `queryParam` de Javalin.
  - [`JsonBookSerializer`](src/main/java/software/ulpgc/katas/infrastructure/adapters/JsonBookSerializer.java): serializa `List<Book>` con `Gson`.
  - [`Main`](src/main/java/software/ulpgc/katas/infrastructure/adapters/Main.java): arranca Javalin en el puerto `8080`, registra `GET /books`, indica `Content-Type: application/json` y traduce `IllegalArgumentException` a HTTP `400`.
- **`src/test/java`:**
  - [`FindBookUseCasesTest`](src/test/java/software/ulpgc/katas/application/domain/FindBookUseCasesTest.java): pruebas unitarias independientes del servidor para ambos casos de uso.

## Cómo Compilar, Probar y Ejecutar
1. Compilar y ejecutar los tests unitarios (sin arrancar Javalin):
   ```bash
   mvn clean test
   ```
2. Arrancar el servidor HTTP en el puerto `8080` desde IntelliJ (`Shift + F10` en `Main`) o por terminal:
   ```bash
   mvn exec:java -Dexec.mainClass="software.ulpgc.katas.infrastructure.adapters.Main"
   ```

## Contrato HTTP y Verificación (`curl`)
*(Comandos disponibles también en [`requests.txt`](requests.txt).)*

- **Puerto:** `8080` | **Método:** `GET` | **Ruta:** `/books` | **Content-Type:** `application/json`

### Peticiones válidas (`200 OK`)
```bash
# Catálogo completo (8 libros)
curl.exe -i "http://localhost:8080/books"

# Filtro por categoría (insensible a mayúsculas)
curl.exe -i "http://localhost:8080/books?category=fantasy"

# Filtro por autor
curl.exe -i "http://localhost:8080/books?author=George%20Orwell"
```

### Peticiones inválidas (`400 Bad Request`)
```bash
# Categoría inexistente
curl.exe -i "http://localhost:8080/books?category=terror"

# Parámetro category o author vacío
curl.exe -i "http://localhost:8080/books?category="
curl.exe -i "http://localhost:8080/books?author="
```
