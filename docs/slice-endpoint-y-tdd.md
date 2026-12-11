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

