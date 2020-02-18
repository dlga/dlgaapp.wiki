# 1. Introducción

## 1.1. Alcance del proyecto
La Aplicación permite a los miembros de la Delegación de Alumnos una mayor accesibilidad a la información y una reducción del tiempo invertido en la realización de sus funciones. La aplicación contiene, en primer lugar, un sistema de inicio de sesión que permita al usuario mantener su trabajo controlado. Existen tres aspectos fundamentales: 
- Primero, el apartado de gestión de la información, donde se pueda encontrar de forma fácil y sencilla la información relevante al profesorado, las asignaturas, los departamentos, los grupos de clase y demás aspectos relevantes. 
- Después, existirá el apartado de documentos donde, mediante la inserción de datos clave y con texto plano, se generará la burocracia concreta cumpliendo el Manual de Identidad Corporativa correspondiente. 
- Por último, el apartado de incidencias, donde se podrían observar las incidencias activas que lleva el usuario, la totalidad de las incidencias tramitadas, la totalidad de las incidencias actualmente en trámite, así como, registrar una nueva incidencia o editar una ya existente.

## 1.2. Participantes del proyecto

### 1.2.1. Organizaciones participantes

### 1.2.2. Personas participantes

## 1.3. Objetivos del proyecto

# 2. Información sobre el dominio del problema

## 2.1. Introducción al dominio del problema
La Delegación de Alumnos, a la que va destinada el proyecto, se dedica principalmente a la representación de los estudiantes de la Escuela Técnica Superior de Ingeniería Informática. Esta actividad consiste en:
- La coordinación con los representantes de los grupos.
- La representación ante los órganos de la Escuela.
- La coordinación con las Asociaciones del Centro.
- La gestión de las incidencias creadas de los estudiantes.
Además, La Delegación invierte un elevado porcentaje de su tiempo en la gestión y organización interna de la Delegación

## 2.2. Glosario de términos del dominio del problema
- **Delegación:** Entidad propietaria de la aplicación.
- **Miembro de Delegación:** Alumno miembro de la Delegación de Centro.
- **Delegado de Centro:** Miembro de la Delegación de Alumno que ostenta el cargo de Delegado.
- **Profesor:** Miembro del Personal Docente e Investigador del Centro.
- **Asignatura:** Materia que forma parte de un plan de estudios del Centro.
- **Departamento:** Agrupación de profesores, algunos de los cuales tienen docencia en el Centro.
- **Grupo:** Conjunto de estudiantes que correspondientes a la misma titulación, curso, asignaturas y en el mismo tramo horario.
- **Delegado de Grupo:** Representante de los estudiantes un grupo de docencia.

# 3. Descripción de la situación actual

## 3.1. Pros y contras de la situación actual

### 3.1.1. Fortalezas de la situación actual

### 3.1.2. Debilidades de la situación actual

## 3.2. Modelos de procesos de negocio actuales

### 3.2.1. Descripción de actores de negocio actuales

### 3.2.2. Descripción de procesos de negocio actuales

## 3.3. Entorno tecnológico actual

### 3.3.1. Descripción del entorno de hardware actual

### 3.3.2. Descripción del entorno de software actual

# 4. Necesidades de negocio

## 4.1. Objetivos de negocio
- Como Delegado de Centro quiero una lista de los miembros de Delegación para facilitar la organización.
- Como Delegado de Centro quiero una lista de los Delegados de Grupo para facilitar la organización.
- Como Delegado de Centro quiero una lista de las Asignaturas para facilitar la organización.
- Como Delegado de Centro quiero una lista de los Profesores para facilitar la organización.
- Como Delegado de Centro quiero poder encontrar a los profesores que dan una Asignatura concreta para facilitar la organización.
- Como Delegado de Centro quiero poder encontrar a las asignaturas que da un Profesor concreto para facilitar la organización.

## 4.2. Modelos de procesos de negocio a implantar

### 4.2.1. Descripción de actores de negocio a implantar

### 4.2.2. Descripción de procesos de negocio a implantar

# 5. Descripción de los subsistemas del sistema a desarrollar

# 6. Catálogo de requisitos del sistema a desarrollar

## 6.1. Requisitos generales del sistema

## 6.2. Casos de uso del sistema

### 6.2.1. Diagramas de casos de uso del sistema

### 6.2.2. Especificación de actores del sistema

### 6.2.3. Especificación de casos de uso del sistema

|    CU - 001   |  |
|      ---      |  ---  |
|  Precondición  |  |
|  Descripción  |  |
|  Postcondición  |  |

|    CU - 002   |  |
|      ---      |  ---  |
|  Precondición  |  |
|  Descripción  |  |
|  Postcondición  |  |

|    CU - 003   |  |
|      ---      |  ---  |
|  Precondición  |  |
|  Descripción  |  |
|  Postcondición  |  |

|    CU - 004   |  |
|      ---      |  ---  |
|  Precondición  |  |
|  Descripción  |  |
|  Postcondición  |  |

|    CU - 005   |  |
|      ---      |  ---  |
|  Precondición  |  |
|  Descripción  |  |
|  Postcondición  |  |

## 6.3. Requisitos funcionales del sistema

### 6.3.1. Requisitos de información del sistema
- **[RI - 001]** Como Delegado de Centro quiero disponer de la siguiente información sobre un Alumno:
    - Su DNI
    - Su Nombre
    - Su Teléfono
    - Su Correo Electrónico
    - Su Grupo de Docencia

- **[RI - 002]** Como Delegado de Centro quiero disponer de la siguiente información sobre una Asignatura:
    - Su Código Identificador
    - Su Nombre
    - El Curso al que corresponde
    - La Titulación en la que se encuentra
    - El Coordinador de la Asignatura
    - Los Profesores que la imparten
    - El Departamento al que corresponde

- **[RI - 003]** Como Delegado de Centro quiero disponer de la siguiente información sobre un Delegado de Grupo: 
    - Su DNI
    - Su Nombre
    - Su Correo Electrónico
    - Su Número de Teléfono
    - El Grupo de Docencia al que corresponde

- **[RI - 004]** Como Delegado de Centro quiero disponer de la siguiente información sobre un Departamento:
    - Su Nombre
    - Su dirección de Página Web
    - Donde tiene Sede
    - El Despacho de la Secretaría del Departamento
    - Su Teléfono
    - El Director del Departamento
    - El Secretario del Departamento

- **[RI - 005]** Como Delegado de Centro quiero disponer de la siguiente información sobre un Grupo:
    - La Titulación a la que corresponde
    - El Curso donde se encuentra
    - El Grupo al que hace referencia

- **[RI - 006]** Como Delegado de Centro quiero disponer de la siguiente información sobre un Miembro de la Delegación: 
    - Su DNI
    - Su Nombre
    - El Cargo que posee en la Delegación del Centro
    - Los departamentos a los que pertenece
    - Las comisiones del Centro a las que pertenece

- **[RI - 007]** Como Delegado de Centro quiero disponer de la siguiente información sobre un Profesor: 
    - Su Nombre
    - Su Correo Electrónico
    - Su Despacho
    - El Teléfono de su despacho
    - El Departamento al que pertenece
    - Las Asignaturas en las que imparte docencia

- **[RI - 008]** Como Delegado de Centro quiero disponer de la siguiente información sobre una Incidencia:
    - El Alumno que pone la Incidencia
    - Los Alumnos Sumados a la Incidencia
    - El Grupo de Docencia donde ocurre
    - La Asignatura donde ocurre
    - El Profesor al que afecta
    - La Descripción de los acontecimientos ocurridos
    - El Responsable encargado de tramitarla
    - Los Apoyos al Responsable

### 6.3.2. Requisitos de reglas de negocio del sistema
- **[RN - 001]** El sistema deberá respetar la siguiente regla de negocio: Una Asignatura solo puede tener un coordinador por Titulación.

- **[RN - 002]** El sistema deberá respetar la siguiente regla de negocio: Una Incidencia solo puede tener un Responsable.

- **[RN - 003]** El sistema deberá respetar la siguiente regla de negocio: Una Incidencia no puede tener más de dos Apoyos.

- **[RN - 004]** El sistema deberá respetar la siguiente regla de negocio: 

### 6.3.3. Requisitos de conducta del sistema
- **[RC - 001]** El sistema deberá generar, a petición del usuario, un escrito oficial con el contenido suministrado que cumpla el Manual de Identidad Corporativo.

- **[RC - 002]** El sistema deberá generar, a petición del usuario, un informe oficial con el contenido suministrado sobre una actividad determinada que cumpla el Manual de Identidad Corporativo.

- **[RC - 003]** El sistema deberá generar, a petición del usuario, un Orden del Día con el contenido suministrado que cumpla el Manual de Identidad Corporativo.

- **[RC - 004]** El sistema deberá generar, a petición del usuario, un Acta de reunión con el contenido suministrado que cumpla el Manual de Identidad Corporativo.

- **[RC - 005]** El sistema deberá generar, a petición del usuario, un Acta de Acuerdos con el contenido suministrado que cumpla el Manual de Identidad Corporativo.

- **[RC - 006]** El sistema deberá generar, a petición del usuario, una lista con todos los Delegados de Grupo de la Escuela Técnica Superior de Ingeniería Informática.

- **[RC - 007]** El sistema deberá generar, a petición del usuario, una lista con todos los Miembros de la Delegación de Alumnos de la Escuela Técnica Superior de Ingeniería Informática.

- **[RC - 008]** El sistema deberá generar, a petición del usuario, la incidencia puesta por un estudiante.

- **[RC - 009]** El sistema deberá generar, a petición del usuario, los certificados de Delegados de Grupo oportunos.

## 6.4. Requisitos no funcionales del sistema

### 6.4.1. Requisitos de fiabilidad del sistema

### 6.4.2. Requisitos de usabilidad del sistema

### 6.4.3. Requisitos de mantenibilidad del sistema

### 6.4.4. Requisitos de eficiencia del sistema

### 6.4.5. Requisitos de portabilidad del sistema

### 6.4.1. Requisitos de seguridad del sistema

### 6.4.1. Otros requisitos no funcionales del sistema

## 6.5. Restricciones técnicas del sistema

## 6.6. Requisitos de integración del sistema

## 6.7. Información sobre trazabilidad