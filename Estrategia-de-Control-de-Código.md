# **Descripción**

Esta página detalla la estrategia de control de código utilizada por el equipo de desarrollo del proyecto. Incluye información sobre cómo se manejan los branches, los procedimientos para realizar merges, y otros lineamientos importantes para el flujo de trabajo del equipo.

# **Branches Propuestos**
- **Branch Principal (Main):** Este branch contiene el código base del proyecto y se considera estable. Solo se deben realizar cambios directamente en este branch en circunstancias excepcionales y previa autorización.
- **Branch de Desarrollo (Develop):** Todos los desarrollos nuevos deben realizarse en este branch. Se utiliza para integrar y probar nuevas funcionalidades antes de ser fusionadas con el branch principal.
- **Branches de Funcionalidades (Feature Branches):** Cada nueva funcionalidad o tarea se desarrolla en un branch separado creado a partir del branch de desarrollo. Una vez completada y probada la funcionalidad, se fusiona con el branch de desarrollo.

# **Procedimiento de Merge**
1. **Crear un Branch:** Antes de iniciar cualquier desarrollo, se debe crear un branch nuevo a partir del branch de desarrollo.
2. **Desarrollar y Probar:** Realizar los cambios necesarios en el branch y asegurarse de que funcionen correctamente.
3. **Solicitar Revisión:** Solicitar la revisión de los cambios a otro miembro del equipo antes de proceder con el merge.
4. **Merge con el Branch de Desarrollo:** Una vez aprobados los cambios, se realiza el merge del branch con el branch de desarrollo.
5. **Pruebas de Integración:** Después del merge, realizar pruebas de integración en el branch de desarrollo para garantizar que no se hayan introducido errores.
6. **Merge con el Branch Principal:** Cuando la funcionalidad esté completa y probada en el branch de desarrollo, solicitar el merge con el branch principal.

# **Estrategia para Revisiones de Código y Aprobaciones de Merge**
- **Pull Requests (PR):** Todo cambio debe ser enviado a través de un Pull Request en la plataforma de control de versiones. El PR incluirá una descripción clara de los cambios realizados.
- **Revisión de Código:** Un mínimo de un revisor debe aprobar cada Pull Request antes de que se pueda fusionar con el branch de desarrollo.
- **Criterios de Aprobación:** El revisor evaluará la calidad del código, la cobertura de pruebas, la documentación actualizada y la adherencia a las pautas de codificación del proyecto.
- **Automatización de Pruebas:** Se utilizarán herramientas de integración continua para ejecutar pruebas automatizadas antes de aprobar un PR.
- **Aprobación de Merge:** Todos los miembro del equipo tienen el permiso para realizar el merge después de que se cumplan todos los criterios de aprobación.

## Link al repositorio:
https://github.com/FabiMC040105/ProyectoModelado.git