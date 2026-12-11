# Plantilla de equipo — práctica cooperativa UD1

Este repositorio es el punto de partida técnico para la práctica. La
[descripción completa, criterios y rúbrica](https://github.com/IES-Rafael-Alberti/dwes/blob/main/ud01-introduccion-entorno-servidor/03-ejercicios/03-practica-cooperativa-2026/README.md)
prevalece si alguna instrucción de este fichero queda desactualizada.

Este repositorio es una plantilla pública. El profesorado crea desde ella un
repositorio privado por equipo y añade a sus integrantes; el equipo trabaja y
entrega en ese repositorio privado, no en la plantilla pública. En GitHub, el
equipo no debe pulsar «Use this template» para trabajar directamente sobre la
plantilla común.

## 1. Completar al crear el repositorio

- **Equipo:** nombre o identificador acordado.
- **Integrantes y usuario GitHub:** completar la tabla.
- **Responsabilidades/slices:** identificar quién se responsabiliza de cada
  evidencia; el trabajo puede revisarse en equipo.

| Integrante | Usuario GitHub | Slice o responsabilidad |
|---|---|---|
| Integrante 1 | `@darjdaw` | HTTP / traza |
| Integrante 2 | `@gonprz` | Endpoint y prueba TDD |
| Integrante 3 | `@darjdaw` | Seguridad o error controlado |
| Integrante 4 (si procede) | `@usuario` | Integración, documentación y apoyo |

No añadas contraseñas, tokens, cookies reales, datos personales ni rutas
locales del equipo.

## 2. Preparar y comprobar la línea base

Requisitos: JDK 25, Git y acceso inicial a Maven Central. Abre una terminal en
la raíz del repositorio:

```bash
java -version
./mvnw --version
./mvnw test
```

En Windows, ejecuta `mvnw.cmd --version` y `mvnw.cmd test`. La plantilla debe
pasar primero las tres pruebas existentes. En esta fase no se modifica aún la
aplicación: confirma que el entorno y las pruebas de partida funcionan.

## 3. Repartir y construir evidencias

### Slice HTTP

- Capturar una petición y su respuesta con HTTPie o Insomnia/Postman.
- Explicar método, ruta, estado, cabeceras y cuerpo.
- Redactar cualquier cookie, token o valor `Authorization` como
  `<REDACTED>`.# Slice HTTP / traza

- **Responsable:** @darjdaw

- **Revisado por:** @gonprz

| Elemento          | Versión                                        |
| ----------------- | ---------------------------------------------- |
| JDK               | 25.0.5.1                                       |
| Spring Boot       | 4.0.5                                          |
| Cliente HTTP      | HTTPie 3.2.4 (y curl 8.22.0 como comprobación) |
| Sistema operativo | Windows (PowerShell)                           |

Resultado de la línea base (`mvnw.cmd test`):

```
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

## 2. Cómo se ha capturado

Terminal 1, la aplicación arrancada y en ejecución:

powershell

```powershell
.\mvnw.cmd spring-boot:run
```

Terminal 2, la petición:

powershell

```powershell
python -m httpie -v GET http://localhost:8080/api/hello
```

Se ha elegido `GET /api/hello` porque devuelve JSON, no necesita
autenticación y es la ruta más sencilla de explicar.

## 3. Traza HTTP

### 3.1 Captura con HTTPie (evidencia principal)

http

```http
PS ~\GitHub\Practica_cooperativa-Gonzalo_Perez-Daniel_Arjona> python -m httpie -v GET http://localhost:8080/api/hello
GET /api/hello HTTP/1.1
Accept: */*
Accept-Encoding: gzip, deflate, zstd
Connection: keep-alive
Host: localhost:8080
User-Agent: HTTPie/3.2.4



HTTP/1.1 200 
Connection: keep-alive
Content-Length: 36
Content-Type: application/json
Date: Thu, 10 Dec 2026 20:40:51 GMT
Keep-Alive: timeout=60

{
    "message": "Hola desde el servidor"
}

```

### 3.2 Captura con curl (comprobación complementaria)

Comando: `curl.exe -v http://localhost:8080/api/hello`

http

```http
* Host localhost:8080 was resolved.* IPv6: ::1* IPv4: 127.0.0.1*   Trying [::1]:8080...* Established connection to localhost (::1 port 61713)* using HTTP/1.x> GET /api/hello HTTP/1.1> Host: localhost:8080> User-Agent: curl/8.22.0> Accept: */*>* Request completely sent off< HTTP/1.1 200< Content-Type: application/json< Content-Length: 36< Date: Thu, 10 Dec 2026 20:40:21 GMT<{"message":"Hola desde el servidor"}
```

Las líneas con `>` son la petición, las que empiezan por `<` son la
respuesta y las que empiezan por `*` son información de la conexión de curl.

## 4. Explicación

### Petición

| Elemento     | Valor            | Qué significa                                                                                                          |
| ------------ | ---------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Método       | `GET`            | Pide leer un recurso; no debe modificar nada en el servidor.                                                           |
| Ruta         | `/api/hello`     | Identifica el recurso. Spring la asocia al método `hello()` de `HelloController` mediante `@GetMapping("/api/hello")`. |
| Versión      | `HTTP/1.1`       | Versión del protocolo usada.                                                                                           |
| `Host`       | `localhost:8080` | Servidor y puerto de destino; permite que un mismo servidor aloje varios sitios.                                       |
| `User-Agent` | `curl/8.22.0`    | Identifica al cliente que hace la petición.                                                                            |
| `Accept`     | `*/*`            | El cliente acepta cualquier tipo de contenido.                                                                         |
| Cuerpo       | ninguno          | Un `GET` normalmente no lleva cuerpo.                                                                                  |

### Respuesta

| Elemento         | Valor                                  | Qué significa                                                                                                                  |
| ---------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Estado           | `200`                                  | La petición se resolvió correctamente. Tomcat no envía el texto «OK» tras el código.                                           |
| `Content-Type`   | `application/json`                     | El cuerpo es JSON. Spring lo decide al convertir el `Map` que devuelve el controlador.                                         |
| `Content-Length` | `36`                                   | Bytes del cuerpo. Coincide con los 36 caracteres de `{"message":"Hola desde el servidor"}`, así el cliente sabe dónde termina. |
| `Date`           | `Thu, 10 Dec 2026 20:40:21 GMT`        | Momento en que el servidor generó la respuesta. Va en GMT: en España (CET) son las 21:40.                                      |
| Cuerpo           | `{"message":"Hola desde el servidor"}` | Dato que devuelve la aplicación.                                                                                               |

### Observaciones

- `localhost` se resolvió a `::1` (IPv6) y a `127.0.0.1` (IPv4). curl probó
  primero IPv6 y la conexión se estableció por ahí, es decir, el servidor
  también escucha en IPv6.
- Del código sale la ruta, el método y el contenido del cuerpo. El estado, la
  cabecera `Date` y el formato de la respuesta los añaden Spring y Tomcat.

## 5. Cómo reproducirlo

2. `.\mvnw.cmd spring-boot:run`
4. `python -m httpie -v GET http://localhost:8080/api/hello`
6. Comprobar estado `200` y cuerpo `{"message": "Hola desde el servidor"}`.

### Slice endpoint y TDD

- Añadir un test para `GET /api/info` **antes** de implementar la ruta.
- El contrato mínimo del endpoint es JSON con `application` igual a
  `hello-server` y `purpose` igual a `observe-server-execution`.
- Ejecutar el test nuevo: debe fallar porque la ruta aún no está implementada,
  no por un error de compilación.
- Añadir el cambio mínimo y volver a ejecutar `./mvnw test`.
- Conservar evidencia textual breve del paso rojo y del paso verde.

#### Evidencia TDD

**Paso rojo** — el test nuevo falla porque la ruta `/api/info` no existe (404),
pero compila:

```
[INFO] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0
[ERROR]   HelloControllerTest.reportsInfo:45 Status expected:<200> but was:<404>
[INFO] BUILD FAILURE
```

**Paso verde** — tras añadir el endpoint mínimo en `HelloController`, todos
los tests pasan:

```
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Endpoint implementado:

```java
@GetMapping("/api/info")
Map<String, String> info() {
    return Map.of("application", "hello-server", "purpose", "observe-server-execution");
}
```

### Slice seguridad/error

- Probar una ruta inexistente o documentar un error/límite controlado.
- Justificar una medida HTTP relacionada con la respuesta o la traza.
- No afirmar que el starter implemente autenticación, roles o una API REST
  completa.

## Evidencia seguridad/error
- curl -v http://localhost:8081/api/info
```
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Established connection to localhost (::1 port 8081) from ::1 port 60522
* using HTTP/1.x
> GET /api/info HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.23.0
> Accept: */*
>
* Request completely sent off
  < HTTP/1.1 200
  < Content-Type: application/json
  < Content-Length: 67
  < Date: Fri, 11 Dec 2026 12:39:07 GMT
  <
* Connection #0 to host localhost:8080 left intact
  {"purpose":"observe-server-execution","application":"hello-server"}⏎                                                                                                                                                                
  ~/GitHub/Practica_cooperativa-Gonzalo_Perez-Daniel_Arjona develop ≡
```
- curl -v curl -v http://localhost:8081/api/noexiste
```

* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Established connection to localhost (::1 port 8081) from ::1 port 38182 
* using HTTP/1.x
> GET /api/noexiste HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.23.0
> Accept: */*
> 
* Request completely sent off
< HTTP/1.1 404 
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Fri, 11 Dec 2026 12:43:38 GMT
< 
* Connection #0 to host localhost:8080 left intact
{"timestamp":"2026-12-11T12:43:38.011Z","status":404,"error":"Not Found","path":"/api/noexiste"}⏎                                                                                                                                   
~/Documentos/GitHub/Practica_cooperativa-Gonzalo_Perez-Daniel_Arjona develop* ≡
```


## 4. Trabajo en Git y revisión

1. Crear issues pequeños para los slices y asignar responsables.
2. Trabajar en ramas o commits que permitan identificar las contribuciones.
3. Revisar cambios de otros integrantes antes de integrar.
4. Usar el issue de entrega como checklist y cerrar solo lo que esté demostrado.

Se incluyen formularios iniciales de issue en `.github/ISSUE_TEMPLATE/`.
Etiquetas sugeridas para organizar el trabajo: `hito`, `pruebas`, `seguridad`
y `documentacion`.

## 5. Entrega y defensa

- README del equipo actualizado con integrantes, slices, comandos y resultado
  de las pruebas.
- Issue de entrega con enlaces y checklist completado.
- Traza HTTP y cualquier colección/instrucción de cliente necesaria.
- Cada integrante entrega **individualmente en Moodle el enlace al mismo
  repositorio** y puede explicar su slice en la defensa de grupo.
- Aplicar la política de IA indicada en la tarea y las normas de UD1; no usar
  IA generativa para resolver o redactar esta actividad.

## Alcance del starter

Incluye Spring Boot 4.0.5, JDK 25, Maven Wrapper, un controlador mínimo con
HTML, JSON y `/health`, y tres pruebas verdes. No incluye la solución de
`/api/info`, la práctica resuelta, respuestas de cuestionarios ni datos de
alumnado. CRUD, persistencia, OpenAPI y autenticación completa quedan fuera de
este ejercicio de UD1.
