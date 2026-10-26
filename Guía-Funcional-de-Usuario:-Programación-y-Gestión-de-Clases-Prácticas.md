# Guía Funcional de Usuario: Programación y Gestión de Clases Prácticas

Bienvenido/a al manual de uso para la gestión de clases prácticas de la autoescuela. Este documento está pensado para ayudarte en tu trabajo diario desde recepción o secretaría, explicando paso a paso y de forma sencilla cómo organizar los horarios de los profesores, dar de alta nuevas prácticas y llevar el seguimiento de los alumnos.

---

## 1. Introducción rápida

### Cómo acceder a la pantalla de programación
Para empezar a gestionar los horarios de la autoescuela, sigue estos pasos:

1. Abre tu navegador de internet e introduce la siguiente dirección en la barra superior: `http://187.124.12.166:5173/`
2. Inicia sesión introduciendo tu **usuario** y **contraseña** habituales.
3. Una vez dentro de la aplicación, dirígete al menú principal y haz clic en la opción **"Prácticas"**. Desde ahí tendrás acceso directo a las dos vistas de trabajo disponibles (**Vista de Cuadrícula / Horario** y **Vista de Listado**).

---

### Diferencia entre las dos vistas disponibles
El sistema cuenta con dos vistas complementarias para organizar las clases prácticas. Puedes alternar entre ellas en cualquier momento según lo que necesites hacer:

### 🗓️ Vista de Cuadrícula / Horario
Es un calendario visual e interactivo organizado por horas y días de la semana.
* **¿Cuándo conviene usarla?** Es la vista ideal para el **día a día en recepción**: buscar huecos libres de un vistazo, cuadrar horarios con el alumno frente al mostrador o por teléfono, programar clases especiales (dobles de carretera o exámenes), bloquear horas de comida o descanso del profesor, mover clases de un día a otro y confirmar las clases pendientes de la semana.

### 📋 Vista de Listado
Es una tabla tradicional con filtros de búsqueda y tarjetas de estadísticas rápidas (**"Total clases"**, **"Completadas"**, **"Tasa cancelación"** y **"No presentados"**).
* **¿Cuándo conviene usarla?** Es perfecta para **consultas administrativas y cierres diarios o mensuales**: revisar todo el historial de prácticas de un alumno concreto, filtrar qué clases quedaron sin asistir (**"No presentado"**) o canceladas entre dos fechas, actualizar rápidamente el estado de varias clases seguidas en listado o crear una clase sencilla indicando directamente la fecha y la hora.

---

## 2. Requisitos previos antes de programar una clase

Para evitar errores al cuadrar las agendas, el sistema comprueba automáticamente que tanto los alumnos como los vehículos cumplan una serie de condiciones antes de mostrarlos como disponibles:

1. **Condiciones del alumno:**
   * El alumno debe estar dado de alta con estado **Activo**.
   * En la **Vista de Listado**, además de estar activo, el alumno debe tener marcada la **autorización para realizar prácticas** (por ejemplo, haber superado el teórico o tener el expediente habilitado). Si no está autorizado, no aparecerá en el selector de creación.
2. **Condiciones del vehículo y profesor:**
   * El vehículo debe estar en estado **Activo**.
   * Debe tener un **profesor asignado** (si un coche no tiene profesor, verás el texto **"Sin profesor"** junto a la matrícula y no podrás registrarle bloques de agenda como comidas o descansos).
   * El profesor debe tener su **horario laboral configurado** en ese día. Si un día no tiene turno asignado, el calendario mostrará el aviso **"No trabaja este día"** o la franja aparecerá cerrada como **"Fuera de horario"**.

> ⚠️ **Importante:** Si acabas de dar de alta a un alumno o un vehículo y no lo encuentras al ir a crear una clase, revisa primero en su ficha que su estado sea **Activo** y que el alumno tenga activado el permiso para hacer prácticas.

---

## 3. Método 1: Programar clases desde el Horario / Cuadrícula

Esta pantalla te muestra toda la planificación gráfica y las herramientas rápidas de organización.

### 3.1. Cómo elegir vehículo/profesor, cambiar de vista y moverte por las semanas

En la barra de controles superior encontrarás dos bloques principales:

1. **Selector de modo ("VISTA"):**
   * **"Semana de un profesor"**: Muestra las columnas de **Lunes** a **Sábado** para el profesor y vehículo que tengas seleccionado. Además, en la parte superior verás tres indicadores de resumen: **"Ocupación de la semana"**, **"Huecos libres el sábado"** y **"Pendientes de confirmar"**.
   * **"Día · todos"**: Muestra en una sola tabla a **todos los profesores y vehículos a la vez** durante un día concreto. Debajo de la barra principal aparecerán los botones de **Lunes** a **Sábado** para que elijas qué día de la semana quieres consultar.
2. **Selector de vehículo ("PROFESOR · COCHE") y navegación semanal:**
   * En el desplegable **"PROFESOR · COCHE"**, selecciona el nombre del profesor y la matrícula de su vehículo.
   * Usa los botones de flecha **"←"** (semana anterior) y **"→"** (semana siguiente) situados a los lados de las fechas para avanzar o retroceder en el calendario.

> 💡 **Consejo:** Si estás en la vista **"Día · todos"** buscando qué profesor tiene libre una hora concreta, puedes hacer clic directamente sobre el **nombre del profesor** en la cabecera de su columna para saltar al instante a su vista **"Semana de un profesor"**.

---

### 3.2. Paso a paso para crear una clase desde el calendario

Puedes programar una práctica de dos formas: haciendo clic directamente sobre cualquier hueco con la etiqueta **"Libre"** en la cuadrícula (lo cual rellenará automáticamente el día y la hora elegidos) o pulsando el botón azul **"+ Nueva clase"** en la barra superior.

Sigue estos pasos dentro de la ventana **"+ Nueva clase"**:

1. **Selecciona el "Tipo de clase":** Use el desplegable para elegir la modalidad (según el día de la semana, verás distintas opciones).
2. **Revisa la "Duración (min)":** El sistema pone la duración automática según el tipo de clase, pero puedes ajustarla si lo necesitas.
3. **Elige al "Alumno 1 \*":** Despliega la lista (**"— Seleccionar alumno —"**) y escoge al alumno titular.
4. **Elige al segundo alumno (solo si aplica):** Si has elegido **"Doble carretera"** o **"Examen"**, aparecerá un campo adicional para seleccionar al compañero.
5. **Comprueba el "Vehículo" y el "Día":** Si abriste la ventana pulsando en un hueco **"Libre"**, ya vendrán seleccionados; si entraste desde el botón **"+ Nueva clase"**, elígelos en sus desplegables.
6. **Indica la "Hora inicio":**
   * Elige un tramo disponible dentro de **"— Seleccionar hora del grid —"**.
   * Si necesitas poner una hora exacta que no coincide con los bloques estándar, selecciona la opción **"— Otra hora... —"** y escribe la hora manualmente en el reloj que aparecerá debajo.
7. **Define el "Estado" inicial:** Elige entre **"Programada"** (si ya está cerrada con el alumno) o **"Pendiente"** (si falta que el alumno o el profesor la confirmen).
8. **Completa "Observaciones (opcional)" y "Sede (opcional)":** Añade cualquier nota aclaratoria o selecciona el punto de encuentro.
9. **Guarda la práctica:** Pulsa el botón **"Crear clase"**. Si te equivocas al crearla, verás durante 10 segundos un aviso en la esquina inferior izquierda con el botón **"Deshacer"** para anularla al instante.

---

### 3.3. Explicación de los campos del formulario de nueva clase

* **"Tipo de clase"**:
  * **De lunes a viernes:** Permite elegir **"Clase"** (práctica normal individual), **"Doble carretera"** (práctica doble donde dos alumnos van juntos) o **"Examen"** (reserva para prueba oficial).
  * **Los sábados:** El desplegable se adapta automáticamente y ofrece únicamente **"Clase"** (40 min) o **"Clase 80 min"** (práctica doble individual de sábado).
* **"Duración (min)"**: Se rellena sola al elegir el tipo de clase (**40** minutos para **"Clase"**, **80** minutos para **"Doble carretera"** y **"Clase 80 min"**). En el caso de **"Examen"**, toma la duración oficial de examen y, si añades un segundo alumno, **duplica los minutos automáticamente**.
* **"Alumno 1 \*"**: Campo obligatorio con el listado alfabético de alumnos activos.
* **"Alumno 2 \*" / "2º Alumno (opcional)"**:
  * En **"Doble carretera"**, el campo se llama **"Alumno 2 \*"** y es **obligatorio** elegir al segundo ocupante.
  * En **"Examen"**, el campo se llama **"2º Alumno (opcional)"** por si se presentan dos alumnos en el mismo turno de examen.
* **"Hora inicio"**: Muestra únicamente los huecos libres reales del día elegido. Si seleccionas **"Examen"**, verás debajo el recordatorio: *"Recuerda usar la hora exacta asignada por Tráfico."*
* **"Sede (opcional)"**: Permite indicar el lugar de salida o recogida (o dejar **"— Sin sede —"**).
* **"Observaciones (opcional)"**: Caja de texto (hasta 500 caracteres) para anotar avisos para el profesor (por ejemplo, *"Recoger en la parada de metro"* o *"Practicar estacionamiento"*).

---

### 3.4. Qué significan los colores, etiquetas y bloques del calendario

En la parte superior de la cuadrícula tienes siempre visible la **LEYENDA** de colores y estados:

* **Libre** (bloque transparente con borde suave): Hueco disponible dentro del horario del profesor. Al hacer clic sobre él se abre directamente la ventana para crear una clase a esa hora.
* **Programada** (fondo oscuro con borde izquierdo **verde**): Clase ya confirmada y fijada en firme.
* **Pendiente** (fondo cálido con borde izquierdo **amarillo/ámbar**): Clase reservada que está **"Pendiente de confirmación"** por parte del alumno o de administración.
* **Doble carretera** (bloque **verde oscuro**): Ocupa dos tramos consecutivos (80 minutos) y muestra los nombres de los dos alumnos junto con la etiqueta **"RUTA CARRETERA · VAN JUNTOS"**.
* **Examen** (bloque **rojo/granate**): Muestra de forma destacada el aviso **"EXAMEN · HORA DE TRÁFICO"** junto con el alumno (o los dos alumnos) convocados.
* **Gestión** (bloque con borde izquierdo **gris**): Indica una pausa o bloqueo de la agenda del profesor (**"Gestión · Comida"**, **"Gestión · Descanso"**, **"Gestión · Cita"** o **"Gestión · Otra"**). Si haces clic sobre un bloque de gestión, podrás ver sus notas o eliminarlo pulsando **"Eliminar gestión"**.
* **Zonas rayadas / "Fuera de horario" / "No trabaja este día"**: Tramos horarios en los que el profesor aún no ha empezado su turno, ya ha finalizado su jornada laboral o no tiene horario asignado ese día.
* **Iconos adicionales dentro de una clase:**
  * **"📝 Nota"**: Indica que la clase tiene observaciones escritas. Si pasas el ratón por encima o haces clic en la clase, podrás leerlas.
  * **Etiqueta morada ("2 alumnos · X min")**: Aparece cuando coinciden más de un alumno activo en la misma franja.

#### Cómo gestionar o mover una clase ya creada en el calendario
Al hacer clic sobre cualquier alumno dentro del calendario, el panel derecho (**"Detalle"**) mostrará toda la información de su práctica:
1. **Editar observaciones:** Escribe o modifica el texto en **"Observaciones"** y pulsa **"Guardar observaciones"**.
2. **Confirmar:** Si la clase está pendiente, pulsa el botón azul **"✓ Confirmar clase"**. También puedes confirmar rápidamente desde la lista inferior **"Pendientes de la semana"** usando el botón **"Confirmar"** de cada tarjeta o **"Confirmar todas"** para aprobar todo un día de golpe.
3. **Cambiar a otro día u hora ("Mover clase"):**
   * Pulsa el botón **"Mover clase"** en el panel derecho, elige el **"Vehículo"** y el **"Día"**, y el sistema te mostrará la lista de huecos libres con el botón **"Mover aquí"** al lado de cada hora.
   * También puedes **arrastrar y soltar** la tarjeta del alumno con el ratón directamente hacia otro hueco libre de la cuadrícula.
4. **Cambiar el estado:** En la parte inferior del panel derecho tienes botones directos para marcar la clase como **"Pendiente"**, **"Confirmada"**, **"Completada"**, **"No presentado"** o **"Cancelada"**.
5. **Consultar el "Historial":** Al final del panel verás quién creó, movió, confirmó o canceló la clase y hace cuánto tiempo se hizo.

---

### 3.5. Funciones rápidas de productividad

En la segunda fila de botones de la parte superior dispones de tres herramientas pensadas para ahorrarte tiempo al planificar la semana:

#### 1. "Copiar semana anterior"
Ideal para alumnos que repiten siempre los mismos días y horas de una semana a otra:
1. Sitúate en la semana que quieres rellenar (usando las flechas **"←"** y **"→"**) y asegúrate de tener seleccionado al profesor en **"PROFESOR · COCHE"**.
2. Pulsa el botón **"Copiar semana anterior"**.
3. Se abrirá la ventana **"Previsualizar: Copiar semana anterior"** indicando cuántas clases se copiarán y cuántas se omitirán (bajo el apartado **"Omisiones"**, con el motivo exacto si algún hueco ya está ocupado o el alumno no puede).
4. Revisa el listado y pulsa **"Confirmar"** para aplicar la copia.

#### 2. "Auto-asignar pendientes"
Reparte automáticamente las solicitudes de clases pendientes de los alumnos en los huecos libres de la semana:
1. Selecciona el profesor y la semana deseada.
2. Pulsa el botón **"Auto-asignar pendientes"**.
3. En la ventana **"Previsualizar: Auto-asignar"**, el sistema te mostrará cuántas clases se asignarán, cuántas quedarán pendientes y el detalle de fecha y hora propuestas para cada alumno.
4. Pulsa **"Confirmar"** para guardar todas las asignaciones de una sola vez.

#### 3. "+ Gestión" (Bloquear comidas, descansos o citas del profesor)
Si un profesor necesita bloquear un tramo de su horario para que no se le asignen prácticas:
1. Pulsa el botón **"+ Gestión"**.
2. Elige el **"Tipo"** de bloqueo: **"Comida"**, **"Descanso"**, **"Cita"** u **"Otra"**.
3. Indica la **"Fecha"**, la **"Hora desde"** y la **"Hora hasta"**.
4. Rellena la **"Descripción"** (es opcional salvo cuando eliges el tipo **"Otra"**, donde aparece marcada como **"Descripción \*"** obligatoria) y las **"Notas (opcional)"**.
5. Pulsa **"Guardar"**.

---

## 4. Método 2: Programar clases desde la Vista de Listado

La **Vista de Listado** te permite trabajar en formato de tabla administrativa, consultar estadísticas y dar de alta clases puntuales rápidamente.

### 4.1. Uso de los filtros superiores para consultar clases

Encima de la tabla encontrarás la barra de filtros. En cuanto cambies cualquiera de ellos, el listado se actualizará automáticamente volviendo a la primera página:

* **"Vehículo"**: Filtra las clases de un coche concreto (por matrícula, marca y modelo) o deja **"Todos"**.
* **"Alumno"**: Muestra únicamente las prácticas de un alumno específico o deja **"Todos"**.
* **"Estado"**: Permite ver solo las clases en un estado concreto:
  * **"Todos"**
  * **"Programada"**
  * **"Pendiente de confirmación"**
  * **"Completada"**
  * **"Cancelada (alumno)"**
  * **"Cancelada (profesor)"**
  * **"No presentado"**
  * **"Rechazada"**
* **"Desde"** y **"Hasta"**: Selecciona un rango de fechas en el calendario para acotar la búsqueda (por ejemplo, todas las clases de una semana o de un mes).

> 💡 **Consejo:** Justo encima de los filtros tienes cuatro tarjetas resumen (**"Total clases"**, **"Completadas"**, **"Tasa cancelación"** y **"No presentados"**) que calculan los datos sobre los resultados que estás viendo en pantalla. Si hay más de 25 clases, puedes usar los botones **"← Anterior"** y **"Siguiente →"** al final de la tabla para recorrer las páginas.

---

### 4.2. Paso a paso para programar una clase desde el listado

Si quieres registrar una clase de forma directa sin pasar por la cuadrícula:

1. En la parte derecha de la barra de filtros, pulsa el botón azul **"+ Crear clase"** (en la vista de cuadrícula este botón equivale a **"+ Nueva clase"**).
2. Se desplegará en pantalla el bloque **"Crear clase manualmente"**.
3. En **"Vehículo \*"**, selecciona la matrícula y modelo del coche (verás entre paréntesis el nombre del profesor asignado).
4. Para elegir al alumno rápidamente:
   * Puedes escribir parte de su nombre o apellidos en el cuadro **"Buscar alumno"** (*"Nombre del alumno…"*). El buscador filtra al instante sin importar si escribes con mayúsculas, minúsculas o sin tildes, e indica debajo cuántos coinciden (*"Mostrando X de Y alumnos"*).
   * A continuación, despliega el campo **"Alumno \*"** y selecciona al alumno.
5. En **"Fecha \*"**, elige el día de la práctica en el calendario.
6. En **"Hora \*"**, indica la hora de inicio (por defecto sugiere las **09:00**).
7. Pulsa el botón **"Crear"** para guardar la práctica (o **"Cancelar"** si deseas cerrar el formulario sin guardar). Verás el mensaje verde de confirmación **"Clase creada"** en la parte superior.

---

### 4.3. Cómo cambiar el estado de una clase ya creada desde la tabla

Para registrar que una clase ya se ha impartido, que el alumno no ha acudido o que se ha tenido que anular:

1. Localiza la clase en la tabla ayudándote de los filtros superiores (**"Fecha"**, **"Alumno"**, **"Vehículo"**, etc.).
2. Dirígete a la última columna de la derecha llamada **"Acciones"**.
3. Haz clic sobre el desplegable **"Cambiar…"** de esa fila y selecciona el nuevo estado:
   * **"Programada"**: La clase queda confirmada en firme.
   * **"Pendiente"**: Pasa a estado **"Pendiente de confirmación"**.
   * **"Completada"**: La práctica se ha realizado con éxito.
   * **"Cancelada"**: La clase queda registrada como **"Cancelada (profesor)"**.
   * **"No presentado"**: El alumno no acudió a la cita.
   * **"Rechazada"**: La solicitud de clase ha sido descartada.
4. Nada más elegir la opción en el desplegable, el cambio se guarda automáticamente y aparece el aviso **"Estado actualizado"**.

---

## 5. Preguntas Frecuentes / Solución de problemas comunes

### ❓ ¿Por qué no aparece un alumno en el buscador o en el desplegable al crear una clase?
* **En la Vista de Horario / Cuadrícula:** Solo se muestran alumnos cuya ficha esté en estado **Activo**. Si el alumno está de baja o inactivo, no aparecerá en **"Alumno 1 \*"**.
* **En la Vista de Listado:** Además de estar **Activo**, el sistema exige que el alumno esté **autorizado para prácticas**. Si un alumno acaba de aprobar el teórico pero aún no se ha activado su autorización de prácticas en su ficha de alumno, no saldrá en el listado de **"Crear clase manualmente"**.
* **Si estás eligiendo al segundo alumno** en una clase **"Doble carretera"** o **"Examen"**: El alumno que ya hayas elegido como **"Alumno 1 \*"** se oculta automáticamente en el desplegable de **"Alumno 2 \*"** para evitar que asignes a la misma persona dos veces en el mismo coche.

### ❓ ¿Por qué no me deja elegir cierta duración, tipo de clase o cierto horario?
* **En sábado no aparece "Doble carretera" ni "Examen":** Es el comportamiento normal del sistema. De lunes a viernes están habilitadas las opciones **"Clase"**, **"Doble carretera"** y **"Examen"**, mientras que los **sábados** solo se permiten **"Clase"** (40 min) y **"Clase 80 min"**.
* **No aparece una hora concreta al elegir una clase de 80 minutos ("Doble carretera" o "Clase 80 min"):** Para las clases dobles de 80 minutos, el sistema comprueba que existan **dos huecos libres seguidos de 40 minutos** y que ninguno de los dos invada la franja de mediodía/descanso (entre las **15:00** y las **16:20**). Si solo hay un hueco suelto de 40 minutos antes de otra clase o antes de las 15:00, esa hora no se ofrecerá para una clase doble.
* **Necesito poner una hora que no sale en "— Seleccionar hora del grid —":** Por ejemplo, para un examen de Tráfico que empieza a una hora intermedia. En el desplegable **"Hora inicio"**, elige la primera opción **"— Otra hora... —"** y podrás escribir manualmente la hora exacta en el reloj que aparece debajo.

### ❓ ¿Qué pasa si intento asignar una clase donde ya hay otra o un bloqueo de agenda?
* **Si dos personas intentan reservar el mismo hueco a la vez:** Al pulsar **"Crear clase"**, el sistema bloqueará el guardado y mostrará en rojo el mensaje: *"Otra persona ha ocupado esa franja. Elige otra hora."*
* **Si intentas arrastrar un alumno a un hueco que ya tiene el cupo lleno:** El calendario no permitirá soltarlo y mostrará el aviso: *"Slot completo: no se pueden añadir más alumnos"*.
* **Si arrastras una solicitud pendiente a un día u hora distintos de los que pidió el alumno:** El sistema abrirá una ventana de aviso (**"⚠️ Slot diferente al solicitado"**) recordándote qué horario había pedido el alumno y en cuál lo estás colocando, para que puedas **"Cancelar"** o **"Confirmar"** el cambio con seguridad.
* **Si un bloque está marcado como "Gestión" (Comida, Descanso, Cita u Otra):** Esas horas no se consideran libres ni aparecen en el selector de **"Hora inicio"** ni son ocupadas por el botón **"Auto-asignar pendientes"**. Si necesitas dar una clase en esa franja, primero haz clic sobre el bloque de gestión en el calendario y pulsa **"Eliminar gestión"**.

### ❓ ¿Por qué no aparece el botón "Mover clase" ni me deja arrastrar una reserva de tipo "Examen"?
* Por seguridad, las reservas marcadas como **"Examen"** tienen fijada la hora oficial de Tráfico y **no se pueden arrastrar en la cuadrícula ni incluyen el botón "Mover clase"** en su panel de detalle. Si la hora del examen cambia, debes cancelar esa reserva y crear una nueva con la hora actualizada.

### ❓ Al crear un bloqueo en "+ Gestión", ¿por qué me da error al guardar?
* Comprueba dos cosas:
  1. Si en el campo **"Tipo"** has elegido la opción **"Otra"**, el campo **"Descripción \*"** pasa a ser **obligatorio** (verás el mensaje *"La descripción es obligatoria para el tipo Otra"* si lo dejas en blanco).
  2. Asegúrate de que el coche seleccionado tenga un profesor asignado; si el vehículo figura como **"Sin profesor"**, el sistema mostrará el aviso *"El vehículo no tiene profesor asignado"* y no permitirá guardar el bloqueo.

