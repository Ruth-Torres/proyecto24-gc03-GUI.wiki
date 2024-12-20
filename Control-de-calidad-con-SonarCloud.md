# Control de Calidad usando SonarCloud

## Pasos Detallados

### 1. Fork del Repositorio
Primero, se debe hacer un fork del repositorio original, que se encuentra en la organización UExGPSASEE de GitHub, a la cuenta personal. Esto permitirá trabajar en una copia del proyecto sin afectar el repositorio original.

### 2. Inicio de Sesión en SonarCloud
Se accede a SonarCloud y se utiliza la cuenta personal de GitHub para iniciar sesión. Esto facilita la integración entre GitHub y SonarCloud, permitiendo que SonarCloud acceda al repositorio.

### 3. Creación de la Organización y Análisis del Proyecto
Dentro de SonarCloud, se crea una nueva organización vinculada a la cuenta de GitHub. Luego, se selecciona el proyecto del fork de GitHub y se elige la opción de "**Previous version**" para iniciar el análisis del código. Esto configurará el proyecto en SonarCloud para que pueda ser analizado.

### 4. Configuración del Método de Análisis
En el proyecto de SonarCloud, se navega a `Administration > Analysis Method`. Aquí, se desactiva el análisis automático. Esto es crucial para poder integrar SonarCloud con el sistema de Integración Continua (CI). Luego, se selecciona **GitHub Actions** como el método de análisis y se siguen los pasos proporcionados para configurar la integración según el tipo de proyecto. En este caso, ya que el proyecto está hecho con Next.js usando TypeScript, se selecciona "Other".

### 5. Solución de Incidencias
Se identifican y solucionan cuatro incidencias en el código. Las incidencias que se seleccionan para ser solucionadas deben ir de mayor a menor severidad. Se realizan estos cambios en una rama distinta de `main`, siguiendo el proceso de desarrollo definido en la asignatura. Esto asegura que los cambios sean revisados y probados antes de ser integrados en la rama principal.

### 6. Integración de Cambios
Una vez que las incidencias hayan sido solucionadas y revisadas, se realiza un merge de la rama de trabajo a `develop`. Posteriormente, se realiza otro merge de `develop` a `main`. Este flujo de trabajo ayuda a mantener la estabilidad del código en la rama principal.

### 7. Ejecución de Nuevo Análisis
Con todos los cambios integrados en `main`, se ejecuta un nuevo análisis del proyecto en SonarCloud. Si todo está correctamente configurado, SonarCloud debería detectar las mejoras y mostrar una reducción en las incidencias en la sección de `Activity` del proyecto.
