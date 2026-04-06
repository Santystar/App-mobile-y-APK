- ✔️ Listar empleados desde una API REST
- ✔️ Crear nuevos empleados
- ✔️ Editar empleados existentes
- ✔️ Eliminar empleados con confirmación
- ✔️ Validar campos obligatorios
- ✔️ Validar salario numérico
- ✔️ Buscar empleados por nombre
- ✔️ Mostrar mensajes de éxito y error

---

## 🌐 API utilizada

La aplicación consume el siguiente backend:

```txt
https://nodejs-test-tfzg.onrender.com/api/empleados
Endpoints usados:
GET /api/empleados
POST /api/empleados
GET /api/empleados/:id
PUT /api/empleados/:id
DELETE /api/empleados/:id
Campos del empleado:
_id
name
position
office
salary
📂 Estructura del proyecto
app_adso_android/
│
├── App.js
├── package.json
├── README.md
├── .gitignore
│
└── src/
    ├── components/
    │   ├── EmployeeForm.js
    │   ├── EmployeeItem.js
    │   └── MessageBox.js
    │
    ├── screens/
    │   ├── EmployeeListScreen.js
    │   ├── CreateEmployeeScreen.js
    │   └── EditEmployeeScreen.js
    │
    └── services/
        └── api.js
🧠 Descripción técnica de la solución
App.js

Configura la navegación principal de la aplicación usando React Navigation.

src/services/api.js

Centraliza la comunicación con la API REST y contiene las funciones CRUD:

consultar empleados,
consultar uno por ID,
crear,
actualizar,
eliminar.
src/screens/EmployeeListScreen.js

Pantalla principal donde se:

consulta el backend,
lista la información,
filtra empleados por nombre,
permite editar o eliminar.
src/screens/CreateEmployeeScreen.js

Pantalla encargada de registrar nuevos empleados.

src/screens/EditEmployeeScreen.js

Pantalla encargada de editar un empleado existente.

src/components/EmployeeForm.js

Formulario reutilizable para crear y actualizar empleados.

src/components/EmployeeItem.js

Componente visual que representa cada empleado en la lista.

src/components/MessageBox.js

Componente encargado de mostrar mensajes de éxito o error.

▶️ Cómo ejecutar el proyecto
1. Clonar el repositorio
git clone https://github.com/Santystar/App-mobile-y-APK.git
2. Entrar al proyecto
cd app_adso_android
3. Instalar dependencias
npm install
4. Iniciar Expo
npm start
5. Probar en el celular
Instalar Expo Go
Escanear el código QR generado
Ejecutar la aplicación
🧪 Pruebas funcionales realizadas

Se realizaron pruebas manuales desde Expo Go para validar:

carga del listado de empleados,
registro de empleados,
edición de datos,
eliminación de registros,
validación de campos vacíos,
validación del salario,
filtrado por nombre.
🚀 Mejoras implementadas sobre la base inicial

Durante el desarrollo se realizaron mejoras sobre la estructura base del proyecto, incluyendo:

limpieza del repositorio con .gitignore,
mejora visual del manejo del salario,
mejora del manejo de respuestas en la API,
implementación de búsqueda por nombre,
organización y depuración del flujo de trabajo con Git.
👨‍💻 Autor

Santiago Cordoba Arroyave
Aprendiz SENA
Programa: Análisis y Desarrollo de Software

📄 Evidencia académica

Evidencia: GA8-220501096-AA2-EV02
Nombre: APK (desarrollar módulos móvil según requerimientos del proyecto)