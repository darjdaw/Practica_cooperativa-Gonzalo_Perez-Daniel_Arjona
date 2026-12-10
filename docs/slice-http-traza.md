# Slice HTTP / traza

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
