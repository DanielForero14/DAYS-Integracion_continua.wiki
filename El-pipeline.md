# El pipeline (`.github/workflows/ci.yml`)

| Bloque | Qué hace |
|---|---|
| `on: push` / `pull_request` / `workflow_dispatch` | Define **cuándo** corre el pipeline: en cada push a cualquier rama, en cada Pull Request hacia `main` y manualmente desde la pestaña Actions. |
| `permissions: contents: read` | Principio de mínimo privilegio: el pipeline solo puede leer el código del repositorio, no modificarlo. |
| `runs-on: ubuntu-latest` | Define **dónde** corre: una máquina virtual nueva y limpia en cada ejecución, así que nada queda instalado de una corrida a otra. |
| `actions/checkout@v7` | Descarga en el runner el código del commit que disparó el pipeline. |
| `actions/setup-java@v6` con `cache: maven` | Instala Java 17 (Temurin) y guarda las dependencias de Maven entre ejecuciones para que el build sea más rápido. |
| `mvn -B verify` | Compila, ejecuta las pruebas unitarias, genera el reporte de JaCoCo y verifica el umbral de cobertura del 80 %. Si algo falla, el paso falla y el pipeline queda en rojo. |
| `Resumen de cobertura` | Calcula el porcentaje de cobertura de líneas a partir de `jacoco.csv` y lo escribe en el resumen de la ejecución (`GITHUB_STEP_SUMMARY`). |
| `actions/upload-artifact@v7` con `if: always()` | Publica los reportes de pruebas (`surefire-reports`) y de cobertura (`jacoco`) como artefacto llamado `reportes`. Con `if: always()` se suben incluso si el build falló, para poder revisar la causa. |

## Idea principal

El pipeline ejecuta en el servidor exactamente lo mismo que se ejecuta en local (`mvn verify`). El umbral de cobertura está definido en el `pom.xml`, no en el YAML, por lo que el resultado es el mismo en cualquier entorno.