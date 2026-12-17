<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/portada-dark.svg">
  <img src="docs/portada-light.svg" alt="Talento Digital: cursos y certificados verificables por hash" width="100%">
</picture>

# Plataforma Nacional de Talento Digital (PNTD)

Aplicación de consola en C++17 para inscribirse en cursos y emitir certificados que se pueden verificar por su hash. Trabajo final universitario desarrollado por un equipo de cuatro integrantes. No está afiliado a ninguna entidad del Estado.

## Objetivos

- Aplicar estructuras de datos y algoritmos a un caso concreto: la gestión de capacitaciones.
- Detectar certificados inexistentes o alterados.

## Funcionalidades

- Registro e inicio de sesión por DNI.
- Búsqueda de cursos por categoría y modalidad.
- Inscripción con control de cupos. Si el curso está lleno, la solicitud queda en espera.
- Emisión, consulta y verificación de certificados.
- Persistencia en archivos CSV.

## Estructuras de datos

| Necesidad | Solución | Código |
| --- | --- | --- |
| Encontrar un usuario por DNI | Tabla hash, O(1) promedio | [`RegistroUsuarios.cpp`](src/modulos/RegistroUsuarios.cpp) |
| Búsqueda alternativa de usuarios | Vector ordenado y búsqueda binaria, O(log n) | [`RegistroUsuarios.cpp`](src/modulos/RegistroUsuarios.cpp) |
| Atender la lista de espera | Cola de prioridad | [`GestionCursos.cpp`](src/modulos/GestionCursos.cpp) |
| Verificar un certificado | SHA-256 y tabla hash | [`GestorCertificados.cpp`](src/modulos/GestorCertificados.cpp) |
| Resumir la integridad del historial | Raíz de un árbol de Merkle | [`MerkleTree.hpp`](src/utilidades/MerkleTree.hpp) |

## Arquitectura

```text
src/
  main.cpp        Menús y flujo de la aplicación
  estructuras/    Usuario, Curso, Certificado
  modulos/        Registro, cursos y certificados
  utilidades/     Validación, CSV, SHA-256 y Merkle
data/             Datos de ejemplo ficticios
build.bat         Compilación en Windows
```

## Compilar y ejecutar

Requiere Windows y g++ (MinGW-w64) en el `PATH`.

```bat
build.bat
```

El programa queda en `build\PNTD.exe` y debe ejecutarse desde la raíz del proyecto para encontrar `data/`.

Para probar la verificación, elige la opción 4 y pega un hash de [`data/certificados.csv`](data/certificados.csv).

## Limitaciones

- La fecha de emisión de los certificados es fija en el código.
- Las contraseñas usan SHA-256 con una sal común. Un sistema real necesitaría bcrypt o Argon2 y una sal por usuario.
- La asignación automática de cupos a la lista de espera está implementada, pero todavía no se llama desde el menú.
- No hay pruebas automatizadas.

## Créditos

SHA-256 mediante la biblioteca [PicoSHA2](https://github.com/okdshin/PicoSHA2).
