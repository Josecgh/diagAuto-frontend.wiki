# Flujo de Trabajo en Git (Git Workflow)

Para el desarrollo de **DiagAuto**, sigo un flujo de trabajo estructurado basado en ramas de funcionalidades (Feature Branches) integradas de forma secuencial hacia la rama principal. Esto me permite aislar los experimentos, mantener un historial limpio y automatizar las pruebas de integración continua de manera ordenada.
```mermaid
%%{init: { 'gitGraph': { 'mainBranchName': 'main' } } }%%
gitGraph
    commit id: "Initial project setup"
    branch feat/vehicle-limit
    commit id: "feat: update signal for freemium count"
    commit id: "feat: build paywall guard"
    commit id: "test: check 4 cars block logic"
    checkout main
    merge feat/vehicle-limit id: "merge into main via PR"
    commit id: "chore: update environment urls"
```