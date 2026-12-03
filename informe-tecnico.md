# Informe Técnico Final - Caso SUP-05
**Estudiante:** Pablo Olivera Santiesteban
**Organización:** Dirección de Seguridad Personal

## Resumen
Este informe documenta el diagnóstico de una discrepancia de datos entre la base de datos y la interfaz de usuario debido a una sincronización incompleta. Se aplicaron tres ejes: Kanban, Git (con repositorio en GitHub) e IA generativa.

## 1. Diagnóstico y Desarrollo
El fallo ocurría únicamente bajo condiciones de alta concurrencia. Se utilizó IA para refinar las hipótesis, pero se refutó su sugerencia de generalizar el error a todo el sistema, acotando el problema quirúrgicamente al módulo de sincronización asíncrona.

## 2. Control de Versiones (Git)
Se utilizó Git y GitHub. El historial de commits documenta el proceso en tres hitos: R-01 (Evidencia inicial), R-02 (Ficha de IA) y R-03 (Integración final). 
Enlace del repositorio: https://github.com/pablooliverasantiesteban99109-hub/PID-Trabajo-Final

## 3. Conclusiones
La integración de Kanban permitió controlar un tiempo de ciclo de 3 días. El uso de Git garantizó la trazabilidad. Para el próximo período se proyecta implementar pruebas de carga automatizadas y flujos colaborativos en GitHub.