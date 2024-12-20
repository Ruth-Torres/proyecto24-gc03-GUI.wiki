# Informe de trabajo realizado para configurar SonarCloud y resolver incidencias

***

## 1. Fork del Repositorio de la Interfaz (GUI)
Primero, se debe hacer un fork del repositorio original, que se encuentra en la organización UExGPSASEE de GitHub, a la cuenta personal. Esto permitirá trabajar en una copia del proyecto sin afectar el repositorio original.

## 2. Inicio de Sesión en SonarCloud
Se accede a SonarCloud y se utiliza la cuenta personal de GitHub para iniciar sesión. Esto facilita la integración entre GitHub y SonarCloud, permitiendo que SonarCloud acceda al repositorio.

## 3. Creación de la Organización y Análisis del Proyecto
Dentro de SonarCloud, se crea una nueva organización vinculada a la cuenta de GitHub. Luego, se selecciona el proyecto del fork de GitHub y se elige la opción de "**Previous version**" para iniciar el análisis del código. Esto configurará el proyecto en SonarCloud para que pueda ser analizado.

## 4. Configuración del Método de Análisis
En el proyecto de SonarCloud, se navega a `Administration > Analysis Method`. Aquí, se desactiva el análisis automático. Esto es crucial para poder integrar SonarCloud con el sistema de Integración Continua (CI). 

Luego, se selecciona **GitHub Actions** como el método de análisis y se siguen los pasos proporcionados para configurar la integración según el tipo de proyecto. En este caso, ya que el proyecto está hecho con Next.js usando TypeScript, se selecciona "Other".

## 5. Resolución de Incidencias
Se identificaron las incidencias en el código y se ordenaron por severidad, seleccionando las cuatro con mayor severidad para ser solucionadas.

Estos cambios se realizan en una rama distinta de `main`, siguiendo el proceso de desarrollo definido en la asignatura. Esto asegura que los cambios sean revisados y probados antes de ser integrados en la rama principal.

### 5.1 Cambio de la expresión de una condición
- **Problema**: Una expresión de una condición está mal escrita. La expresión original es `if (error.response && error.response.data)`.
- **Solución**: Se cambió la expresión a la recomendada por SonarCloud. La expresión corregida es `if (error.response?.data)`.
- **Enlace a la incidencia**: https://sonarcloud.io/project/issues?issueStatuses=FIXED&id=Ruth-Torres_proyecto24-gc03-GUI&open=AZORA-IWS3pV3ACKB-aT
### 5.2 Corregida llamada a UseEffect condicional
- **Problema**: La llamada al UseEffect tiene una condición antes.
- **Solución**: Se cambió el orden del UseEffect y la condición, poniendo UseEffect antes de la condición.
- **Enlace a la incidencia**: https://sonarcloud.io/project/issues?issueStatuses=FIXED&id=Ruth-Torres_proyecto24-gc03-GUI&open=AZORA-HES3pV3ACKB-Z9
### 5.3 Cambio de la expresión de una condición
- **Problema**: Una expresión de una condición está mal escrita. La expresión original es `if (!listResponse || !listResponse.contenidos)`.
- **Solución**: Se cambió la expresión a la recomendada por SonarCloud. La expresión corregida es `if (!listResponse?.contenidos)`.
- **Enlace a la incidencia**: https://sonarcloud.io/project/issues?issueStatuses=FIXED&id=Ruth-Torres_proyecto24-gc03-GUI&open=AZORA-IRS3pV3ACKB-aR
### 5.4 Variable sin usar eliminada
- **Problema**: Se declara una variable llamada `response` que luego no se usa en el código.
- **Solución**: Se eliminó la variable `response`.
- **Enlace a la incidencia**: https://sonarcloud.io/project/issues?issueStatuses=FIXED&id=Ruth-Torres_proyecto24-gc03-GUI&open=AZORA-IUS3pV3ACKB-aS

## 6. Integración de Cambios
Una vez que las incidencias hayan sido solucionadas y revisadas, se realiza un merge de la rama de trabajo a `develop`. Posteriormente, se realiza otro merge de `develop` a `main`. Este flujo de trabajo ayuda a mantener la estabilidad del código en la rama principal.

## 7. Ejecución de Nuevo Análisis
Con todos los cambios integrados en `main`, se activa automáticamente el análisis de SonarCloud a través de la GitHub Action configurada. SonarCloud detecta las mejoras y muestra una reducción en las incidencias en la sección de `Activity` del proyecto.

***

# Resultados
Después de realizar los cambios y ejecutar un nuevo análisis en SonarCloud, se observó una reducción en el número de incidencias, pasando de 23 a 19. Todas las incidencias resueltas ahora tienen el estado **FIXED**. 

## Beneficios en la Integración Continua
- **Mejora de la Calidad del Código**: La reducción de incidencias y la corrección de errores críticos mejoran la calidad general del código.
- **Automatización del Proceso de Análisis**: La integración con GitHub Actions permite que cada cambio en el código sea automáticamente analizado, asegurando que las nuevas incidencias sean detectadas y resueltas rápidamente.
- **Eficiencia en el Desarrollo**: La detección temprana de problemas y la automatización del análisis reducen el tiempo y esfuerzo necesarios para mantener la calidad del código, permitiendo a los desarrolladores centrarse en nuevas funcionalidades y mejoras.