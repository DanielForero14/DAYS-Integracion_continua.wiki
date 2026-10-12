# Rama protegida

Se creó un ruleset llamado `proteger-main` sobre la rama principal (`main`).

## Configuración

- **Enforcement status:** Active.
- **Target branches:** la rama por defecto (`main`).
- **Require a pull request before merging:** no se puede integrar a `main` sin Pull Request.
- **Require status checks to pass:** el check `Build, pruebas y cobertura` es obligatorio.

<img width="679" height="665" alt="f5-ruleset png" src="https://github.com/user-attachments/assets/672e16a6-4948-4ff6-a568-ac4ae04add73" />

<img width="920" height="701" alt="f5-ruleset-reglas png" src="https://github.com/user-attachments/assets/8bf32b65-c737-4183-88f2-8a834faff10b" />
ng

## Pull Request bloqueado

Se creó la rama `rompe-prueba`, donde se modificó a propósito una prueba de `CalculadoraNotasTest.java` (el valor esperado `5.0` se cambió por `4.0`) y se abrió un Pull Request hacia `main` en mi fork.

El pipeline falló y GitHub deshabilitó el botón **Merge pull request**, porque el check obligatorio `Build, pruebas y cobertura` está en rojo. Así, ningún cambio que rompa el build puede llegar a `main`.

<img width="1044" height="838" alt="f5-pr-bloqueado png" src="https://github.com/user-attachments/assets/360da67f-d4cf-45a4-b8ae-8dc169bafef6" />


El PR se dejó abierto y sin merge como evidencia. La rama `main` sigue en verde.