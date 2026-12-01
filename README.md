# Normalización de Bases de Datos 3

## Descripción

Este documento detalla el proceso de normalización de bases de datos para un sistema de gestión clínica y turnos médicos, recorriendo desde la forma no normalizada o forma 0 (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN), abarcando pacientes, médicos, especialidades, turnos, medicamentos y detalle de recetas.

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con atributos multivaluados o agrupados:

* `N°Clinica`, `DNI`, `Paciente`, `Fecha_Nacimiento`, `Domicilio`, `Obra social`, `id_Turnos`, `Fecha y hora`, `estado`, `Diagnostico`, `matricula`, `Medico`, `Teléfono`, `Especialidad`, `id_especialidad`, `Especialidad_nombre`, `Codigo_medicamento`, `Código_alfanumérico`, `Nombre_comercial`, `Monodroga/Lab`



### Primera Forma Normal (1FN)

Se atomizan los valores y se desdoblan los registros para eliminar grupos repetitivos y valores compuestos:

* `N°Clinica`, `DNI`, `Paciente`, `Fecha_Nacimiento`, `Domicilio`, `Obra social`, `id_Turnos`, `Fecha y hora`, `estado`, `Diagnostico`, `matricula`, `Medico`, `Teléfono`, `Especialidad`, `id_especialidad`, `Especialidad_nombre`, `Codigo_medicamento`, `Código_alfanumérico`, `Nombre_comercial`, `Monodroga/Lab`



---

## Estructura de Tablas y Atributos (2FN)

### 1. Paciente 2FN

* **PK (Clave Primaria):** `N°Clinica`
* **Atributos:**
* `DNI`
* `Nombre`
* `Apellido`
* `Fecha_Nacimiento`
* `Domicilio`
* `Obra social`





### 2. Medico 2FN

* **PK (Clave Primaria):** `matricula`
* **Atributos:**
* `Nombre`
* `Teléfono`
* `Especialidad_Principal`
* `Especialidad_Secundaria`





### 3. Especialidades 2FN

* **PK (Clave Primaria):** `id_especialidad`
* **Atributos:**
* `nombre`
* `nivel`
* `area_medica`
* `descripción`





### 4. Medico_Especialidad 2FN

* **FK (Claves Foráneas):**
* `matricula` (asociado a Medico)
* `id_especialidad` (asociado a Especialidades)





### 5. Turnos 2FN

* **PK (Clave Primaria):** `id_Turno`
* **FK (Claves Foráneas):**
* `N°Clinica` (asociado a Paciente)
* `matricula` (asociado a Medico)


* **Atributos:**
* `Fecha y hora`
* `estado`
* `Diagnostico`





### 6. Medicamentos 2FN

* **PK (Clave Primaria):** `Codigo_Medicamento`
* **Atributos:**
* `Código_alfanumérico`
* `Nombre_comercial`
* `Monodroga`
* `Laboratorio`





### 7. Detalle_Recetas 2FN

* **FK (Claves Foráneas):**
* `id_Turno` (asociado a Turnos)
* `Codigo_Medicamento` (asociado a Medicamentos)





---

## Estructura de Tablas y Atributos (3FN)

### 1. Paciente 3FN

* **PK (Clave Primaria):** `N°Clinica`
* **Atributos:**
* `DNI`
* `Nombre`
* `Apellido`
* `Fecha_de_Nacimiento`
* `Domicilio`
* `Obra social`





### 2. Medico 3FN

* **PK (Clave Primaria):** `matricula`
* **Atributos:**
* `Nombre`
* `Teléfono`
* `Especialidad_Principal`
* `Especialidad_Secundaria`





### 3. Especialidades 3FN

* **PK (Clave Primaria):** `id_especialidad`
* **Atributos:**
* `nombre`
* `nivel`
* `area_medica`
* `descripción`





### 4. Medico_Especialidad 3FN

* **FK (Claves Foráneas):**
* `matricula` (asociado a Medico)
* `id_especialidad` (asociado a Especialidades)





### 5. Turnos 3FN

* **PK (Clave Primaria):** `id_Turno`
* **FK (Claves Foráneas):**
* `N°Clinica` (asociado a Paciente)
* `matricula` (asociado a Medico)


* **Atributos:**
* `Fecha y hora`
* `estado`
* `Diagnostico`





### 6. Medicamentos 3FN

* **PK (Clave Primaria):** `Codigo_Medicamento`
* **Atributos:**
* `Código_alfanumérico`
* `Nombre_comercial`
* `Monodroga`
* `Laboratorio`





### 7. Detalle_Recetas 3FN

* **FK (Claves Foráneas):**
* `id_Turno` (asociado a Turnos)
* `Codigo_Medicamento` (asociado a Medicamentos)





---

## Relaciones Principales

* **Paciente y Turnos:** Cada turno médico se asocia a un paciente identificado mediante `N°Clinica`.
* **Medico y Turnos:** Los turnos son atendidos por profesionales médicos identificados mediante `matricula`.
* **Medico y Especialidades (`Medico_Especialidad`):** La relación entre médicos y especialidades se vincula mediante `matricula` e `id_especialidad`.
* **Turnos y Medicamentos (`Detalle_Recetas`):** Los medicamentos recetados en cada turno se registran en `Detalle_Recetas` relacionando `id_Turno` y `Codigo_Medicamento`.

<img width="2752" height="722" alt="Normalizacion 3 drawio" src="https://github.com/user-attachments/assets/40e77583-c4c6-4b55-a5f9-8b299306f664" />
