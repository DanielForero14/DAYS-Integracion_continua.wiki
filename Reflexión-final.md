# Reflexión final

## ¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?

- **Por compilación:** el código no compila (por ejemplo `cannot find symbol`). Ni siquiera llegan a ejecutarse las pruebas. Lo vimos en la fase Red de TDD.
- **Por pruebas fallidas:** el código compila, pero una o más pruebas no se cumplen. El comportamiento no es el esperado, como en el PR `rompe-prueba`.
- **Por cobertura:** el código compila y todas las pruebas pasan, pero se ejecuta muy poco código con pruebas (menos del 80 %). Lo vimos al agregar `concepto` sin pruebas.

## ¿Qué garantiza y qué no garantiza un 80 % de cobertura?

Garantiza que al menos el 80 % de las líneas se ejecutó durante las pruebas, lo que evita que código nuevo entre sin pruebas. **No garantiza** que ese código esté verificado: la cobertura mide qué se ejecutó, no qué se comprobó. Una prueba sin `assert` también suma cobertura, por eso en este taller las pruebas de `concepto` usan aserciones reales.

## ¿Por qué el umbral de cobertura se define en el `pom.xml` y no en el YAML?

Porque así el resultado es el mismo en mi máquina (`mvn verify`) y en el servidor de CI. Si el umbral estuviera solo en el YAML, el build local podría pasar y el pipeline fallar (o al revés). Además, el pipeline no depende de la plataforma: si se migra a GitLab CI, el umbral sigue siendo el mismo.

## ¿Qué habría que agregarle al pipeline para cumplir la entrega 3 del proyecto?

- Pruebas de integración del Corte 2 ejecutándose en el pipeline.
- Umbral de cobertura del dominio de al menos 70 %.
- Construcción de la imagen Docker.
- Escaneos de seguridad (DevSecOps): dependencias e imagen.
- Despliegue continuo (CD).
- Protección de `main` con revisión aprobada por otro integrante.
- Badge de estado del pipeline en el README.

## Aprendizajes

El taller muestra cómo TDD y CI se complementan: cada fase Red/Green queda visible en el historial y en Actions. El pipeline da retroalimentación en minutos, y la rama protegida garantiza que `main` siempre esté funcional.