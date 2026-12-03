# Anexo: Ficha de Uso de Inteligencia Artificial

## Prompt utilizado
"Analiza esta discrepancia de datos entre la base de datos y la interfaz de usuario. ¿Cómo debo abordar el error de sincronización incompleta?"

## Respuesta de la IA
La IA sugirió generalizar el error a todo el sistema, proponiendo reestructurar toda la capa de acceso a datos y rediseñar todos los controladores de la interfaz.

## Decisión tomada
La sugerencia fue refutada. Se demostró empíricamente que el problema era exclusivo del módulo de sincronización asíncrona bajo alta concurrencia. Se evitó así una sobreingeniería innecesaria.

## Referencia
- **Commit asociado:** R-02 (Hash: 6af4717)