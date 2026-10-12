# Cobertura de código

Reporte HTML de JaCoCo (`target/site/jacoco/index.html`), descargado del artefacto `reportes` publicado por el pipeline en Actions.

<img width="1919" height="1062" alt="f2-jacoco png" src="https://github.com/user-attachments/assets/f19569b9-6f57-4e36-b587-63ea3be898b6" />

## Resultado

- Cobertura de instrucciones: 100 % (0 de 92 perdidas).
- Cobertura de ramas: 100 % (0 de 6 perdidas).
- 16 líneas, 5 métodos y 1 clase, todos cubiertos.

El umbral configurado en el `pom.xml` (`jacoco.cobertura.minima = 0.80`) exige al menos 80 % de cobertura de líneas. Si baja de ese valor, el goal `check` de JaCoCo hace fallar el build, como se evidenció en el paso 4.