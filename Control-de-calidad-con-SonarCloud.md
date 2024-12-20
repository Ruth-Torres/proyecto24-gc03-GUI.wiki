# Control de Calidad usando SonarCloud

## Pasos Detallados

### 1. Fork del Repositorio
Primero, debes hacer un fork del repositorio original que se encuentra en la organización UEx de GitHub a tu cuenta personal. Esto te permitirá trabajar en una copia del proyecto sin afectar el repositorio original.

### 2. Inicio de Sesión en SonarCloud
Accede a SonarCloud y utiliza tu cuenta de GitHub para iniciar sesión. Esto facilita la integración entre GitHub y SonarCloud, permitiendo que SonarCloud acceda a tus repositorios.

### 3. Creación de la Organización y Análisis del Proyecto
Dentro de SonarCloud, crea una nueva organización vinculada a tu cuenta. Luego, selecciona el proyecto que has forked desde GitHub y elige la opción de "Previous version" para iniciar el análisis del código. Esto configurará el proyecto en SonarCloud para que pueda ser analizado.

### 4. Configuración del Método de Análisis
En el proyecto de SonarCloud, navega a `Administration > Analysis Method`. Aquí, desactiva el análisis automático. Esto es crucial para poder integrar SonarCloud con tu sistema de Integración Continua (CI). Luego, selecciona GitHub Actions como el método de análisis y sigue los pasos proporcionados para configurar la integración.

### 5. Solución de Incidencias
Identifica y soluciona cuatro incidencias en el código, ordenándolas de mayor a menor severidad. Realiza estos cambios en una rama distinta de `main`, siguiendo el proceso de desarrollo definido en tu asignatura. Esto asegura que los cambios sean revisados y probados antes de ser integrados en la rama principal.

### 6. Integración de Cambios
Una vez que las incidencias hayan sido solucionadas y revisadas, realiza un merge de la rama de trabajo a `develop`. Posteriormente, realiza otro merge de `develop` a `main`. Este flujo de trabajo ayuda a mantener la estabilidad del código en la rama principal.

### 7. Ejecución de Nuevo Análisis
Con todos los cambios integrados en `main`, ejecuta un nuevo análisis del proyecto en SonarCloud. Si todo está correctamente configurado, SonarCloud debería detectar las mejoras y mostrar una reducción en las incidencias en la sección de `Activity` del proyecto.
