# Evidencias de ejecución

> Nota: la primera ejecución (CI #1) fue manual (`workflow_dispatch`) porque los workflows de un fork vienen deshabilitados por defecto y estaban desactivados cuando hice el primer push. Desde la ejecución siguiente el pipeline corre automáticamente en cada push.

## Paso 2: primer pipeline en verde

**Ejecución en verde.** El job `Build, pruebas y cobertura` terminó con todos sus pasos exitosos.

<img width="1162" height="272" alt="f2-verde png" src="https://github.com/user-attachments/assets/adc04819-e1e5-4723-b890-44d0187293e4" />

**Resumen de cobertura.** El pipeline escribe el porcentaje de cobertura de líneas en el resumen de la ejecución.

<img width="1881" height="596" alt="f2-resumen png" src="https://github.com/user-attachments/assets/761ce874-97aa-4d15-a5ed-6e8b38b4b3e4" />

## Paso 3: TDD (Red → Green)

**Red.** Se hizo commit solo de la prueba `NotaNecesariaTest.java`. El pipeline queda en rojo porque la prueba no compila: el método `notaNecesariaTercerCorte` todavía no existe.

<img width="628" height="373" alt="f3-rojo png" src="https://github.com/user-attachments/assets/43fc3d53-a513-4beb-b1ad-8f98ad624ff3" />

**Log del error (Red).** El log muestra `cannot find symbol` sobre `notaNecesariaTercerCorte`. Es un fallo de **compilación**.

<img width="590" height="869" alt="f3-log-rojo png" src="https://github.com/user-attachments/assets/fcd89650-6145-4c05-9f0f-8a80f93436a3" />

**Green.** En un commit separado se implementó `notaNecesariaTercerCorte` en `CalculadoraNotas`. Las pruebas pasan, la cobertura cumple y el pipeline vuelve a verde.

<img width="633" height="518" alt="f3-verde png" src="https://github.com/user-attachments/assets/c4ea7c8f-49f6-44bb-b429-8a370a8daa02" />

## Paso 4: rojo por cobertura

**Rojo por cobertura.** Se agregó el método `concepto` sin pruebas. Todas las pruebas existentes pasan, pero el pipeline queda en rojo porque la cobertura de líneas bajó del 80 %.

<img width="627" height="573" alt="f4-rojo png" src="https://github.com/user-attachments/assets/f4e6a839-071b-4322-bfed-057091909508" />

**Log del error.** JaCoCo reporta que la cobertura de líneas quedó por debajo del mínimo exigido, con un mensaje del tipo `Rule violated for bundle calculadora-notas: lines covered ratio is ..., but expected minimum is 0.80`. El valor exacto de la cobertura obtenida se ve en la captura. Es un fallo por **cobertura**, no por compilación ni por pruebas fallidas.

<img width="937" height="948" alt="f4-log-rojo png" src="https://github.com/user-attachments/assets/c1e1ef69-3a8e-4b0c-a268-28f03e1a8c20" />

**Recuperación a verde.** Se creó `ConceptoTest.java` con aserciones reales (`assertEquals` y `assertThrows`) que cubren todas las ramas de `concepto`. No se modificó el umbral del `pom.xml`.

<img width="635" height="681" alt="f4-verde png" src="https://github.com/user-attachments/assets/13d21e09-e32e-4f68-b380-dd1716cac1fb" />

## Historial de commits (ciclo completo)

1. `Primer pipeline`
2. `test: nota necesaria en tercer corte (Red)` → ejecución en rojo
3. `feat: nota necesaria en tercer corte (Green)` → ejecución en verde
4. `feat: concepto sin pruebas (rojo por cobertura)` → ejecución en rojo
5. `test: pruebas de concepto (cobertura recuperada)` → ejecución en verde