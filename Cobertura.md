# Cobertura de código

Reporte HTML de JaCoCo (`target/site/jacoco/index.html`), descargado del artefacto `reportes` publicado por el pipeline en Actions. Corresponde a la primera ejecución (CI #1), con el código base del taller.

<img width="1919" height="1062" alt="f2-jacoco png" src="https://github.com/user-attachments/assets/f19569b9-6f57-4e36-b587-63ea3be898b6" />

## Resultado del primer pipeline

- Cobertura de instrucciones: 100 % (0 de 92 perdidas).
- Cobertura de ramas: 100 % (0 de 6 perdidas).
- 16 líneas, 5 métodos y 1 clase, todos cubiertos.

## Umbral de calidad

El umbral está configurado en el `pom.xml` (`jacoco.cobertura.minima = 0.80`) y exige al menos 80 % de cobertura de líneas. Si baja de ese valor, el goal `check` de JaCoCo hace fallar el build.

Esto se comprobó en la página **Evidencias** (paso 4): al agregar el método `concepto` sin pruebas el pipeline quedó en rojo, y volvió a verde al escribir pruebas con aserciones reales, sin modificar el umbral.