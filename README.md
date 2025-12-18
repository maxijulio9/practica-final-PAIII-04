Examen Final: Programación Avanzada III – "TechStock Manager"
Valor total: 100 puntos
Modalidad: Individual
Entrega: Proyecto Ionic + archivo db.json + capturas de pantalla.
Enunciado
Debes desarrollar una aplicación móvil para una empresa de IT que permita gestionar el inventario de equipos tecnológicos (laptops, monitores, servidores). En esta versión, la carga y edición de datos no se hará en una página separada, sino mediante un Modal.

📋 Requisitos Funcionales (Obligatorios)
1. Pantallas y Componentes
Home: Listado de activos tecnológicos.
Filtros: Barra de búsqueda por nombre o categoría.
Modal de Formulario: Un único componente modal que sirva para Crear y Editar un equipo.
2. Modelo de datos (Equipment)
JSON
{
  "id": "1",
  "nombre": "MacBook Pro M2",
  "categoria": "laptop",      // laptop | monitor | periférico
  "fechaCompra": "2024-05-20",
  "estado": "nuevo",          // nuevo | usado | en reparación
  "precio": 2500,
  "asignadoA": "Juan Pérez",
  "descripcion": "Equipo para el área de diseño."
}

3. Backend (json-server)
Archivo db.json con al menos 5 equipos.
Ejecutar: npx json-server --watch db.json --port 3000
4. Funcionalidades requeridas
[20 pts] Listado con Cards: Mostrar los equipos en ion-card. El borde o un badge debe cambiar de color según el estado:
nuevo → verde (success)
usado → azul (primary)
en reparación → rojo (danger)
[30 pts] Modal Dinámico: Al presionar "Agregar" o "Editar", se debe abrir un ion-modal con el formulario reactivo.
Si es editar, el modal debe recibir los datos del equipo y hacer un patchValue.
[20 pts] Formulario Reactivo: Validaciones para nombre, categoria y precio (mínimo 1).
[15 pts] Lógica de Negocio: Calcular el valor total del inventario (suma de todos los precios) y mostrarlo en el Home.
[15 pts] Eliminación con Alerta: Botón para borrar equipo con confirmación de AlertController.

🛠️ Requisitos Técnicos
Ionic 7+ con Standalone Components.
Uso de ModalController para disparar el formulario.
HttpClient para el CRUD completo.
Uso de text-decoration: line-through si el equipo se marca como "Baja/Descartado" (opcional).

⭐ Puntos Extra (Máximo +15 pts)
[+5] Uso de un Checkbox gigante (personalizado con CSS) para marcar equipos como "Asegurados".
[+5] Implementación de ion-toast con color personalizado al cerrar el modal tras guardar.
[+5] Diseño del modal con un ion-datetime moderno para la fecha de compra.

🚀 Instrucciones de Inicio
Bash
ionic start TechStock blank --type=angular --capacitor
cd TechStock
# Generar el componente para el modal
ionic g component components/equipment-modal



