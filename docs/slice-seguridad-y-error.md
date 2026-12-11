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