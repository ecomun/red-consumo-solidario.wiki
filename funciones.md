# Funciones deseadas

## Personas

- Admin
- Prosumidor (Miembro de Proyecto)
- Consumidor

## Entidades

- Producto
- Proyecto
- Usuario
  - Admin
  - Prosumidor
  - Consumidor
- Carrito
- Comanda

## Relaciones

- Proyecto tiene N Productos
- Proyecto tiene N Prosumidores
- Comanda tiene N Productos
- Comanda tiene 1 Consumidor
- Comanda tiene N Proyectos
- Carrito tiene N Productos
- Carrito tiene 1 Consumidor

## Toxonomías o Categorías

- Tipos de Producto
  - Higiene
  - Comestible
  - Libro


## Funciones por Persona

### Consumidor

- [] Ver lista de *Productos*
  - [] Buscar por palabra
  - [] Filtrar por Categorías
- [] Ver detalle de *Producto*
- [] Ver Perfil de *Proyecto*
- [] Agregar *Producto* a Carrito
- [] Ver mi Carrito
  - [] Quitar *Producto* de Carrito
  - [] Aumentar/Dismunir cantidad de *Producto* en Carrito
- [] Confirmar Comanda
  - [] Visualizar Resumen de Comanda
  - [] Manda Email con resumen y confirmación de Comanda
- Ver historial de Comandas

### Prosumidor

- [] Ver *Proyectos* de los que soy miembro
- [] Modicar *Perfil* de *Proyecto*
- [] Agregar Nuevo *Producto*
- [] Modificar *Producto*
- [] Ver Mis *Comandas*
  - [] Total
  - [] Por *Consumidor*
  - [] Lista de *Productos*
- TODO LO QUE EL CONSUMIDOR

### Admin

- [] Ingresar
  - [] con Email y Password
- [] Crear un nuevo *Proyecto*
- [] Invitar a nuevo **Prosumidor** a adminstrar *Proyecto*
  - [] Enviar mail desde servidor
  - [] Mail tiene link de activación
- [] Invitar a nuevo **Consumidor**
  - [] Enviar mail desde servidor
- [] Editar Categorías de *Productos*
- [] Modificar Inventario de *Proyecto*
- [] Modificar Comanda de Consumidor

