### 1. Guardia de Seguridad
- **id**: Long
- **nombre**: String
- **apellido**: String
- **dni**: String
- **telefono**: String
- **correo**: String
- **turno**: String (por ejemplo, "diurno", "nocturno")

### 2. Administrador del Barrio
- **id**: Long
- **nombre**: String
- **apellido**: String
- **dni**: String
- **telefono**: String
- **correo**: String
- **direccion**: String

### 3. Invitado
- **id**: Long
- **nombre**: String
- **apellido**: String
- **dni**: String
- **telefono**: String
- **correo**: String
- **tipoInvitado**: String (por ejemplo, "amigo", "plomero")

### 4. Propietario
- **id**: Long
- **nombre**: String
- **apellido**: String
- **dni**: String
- **telefono**: String
- **correo**: String
- **direccion**: String

### 5. Propiedad
- **id**: Long
- **direccion**: String
- **tipo**: String (por ejemplo, "casa", "departamento")
- **propietario**: Propietario
- **mascotas**: List\<Mascota\>
- **grupoFamiliar**: List\<Familiar\>

### 6. Mascota
- **id**: Long
- **nombre**: String
- **especie**: String (por ejemplo, "perro", "gato")
- **raza**: String
- **edad**: int
- **propiedad**: Propiedad

### 7. Familiar
- **id**: Long
- **nombre**: String
- **apellido**: String
- **dni**: String
- **relacion**: String (por ejemplo, "esposo", "hijo")
- **propiedad**: Propiedad

### 8. Visita
- **id**: Long
- **invitado**: Invitado
- **fechaVisita**: LocalDate
- **horaIngreso**: LocalTime
- **horaEgreso**: LocalTime
- **propiedadVisitada**: Propiedad

### 9. Registro de Ingreso y Egreso
- **id**: Long
- **fechaIngreso**: LocalDate
- **horaIngreso**: LocalTime
- **fechaEgreso**: LocalDate
- **horaEgreso**: LocalTime
- **guardiaDeSeguridad**: Guardia de Seguridad
- **visita**: Visita
- **observaciones**: String

