# Deployment

## Configuración correcta

```text
Build command: npm run prepare:deploy
Publish directory: .deploy
Functions directory: netlify/functions
```

## Antes de publicar

1. Ejecutar `npm run prepare:deploy`.
2. Revisar `.deploy`.
3. Confirmar que no contiene documentación, SQL, pruebas, claves ni Blueprint.
4. Ejecutar las pruebas.
5. Publicar primero desde una rama.
6. Fusionar a `main` después de aprobar QA.
