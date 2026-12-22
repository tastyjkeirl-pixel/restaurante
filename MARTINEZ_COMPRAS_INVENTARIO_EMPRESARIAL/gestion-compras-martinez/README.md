# Martínez | Compras e Inventario

Sistema web empresarial para registrar compras, controlar existencias por sede, salidas/consumo, transferencias, proveedores y movimientos. Catálogo inicial importado desde `INSUMOS LISTA.xlsx` (hojas PACIFICO y CHUQUITANTA).

## Estructura
- `frontend/`: aplicación web estática para Vercel.
- `backend/`: API Node.js/Express para Render.
- PostgreSQL: persistencia de compras, productos, inventario, proveedores, usuarios y movimientos.

## 1. Crear base de datos y API en Render
1. Sube esta carpeta a un repositorio GitHub.
2. En Render selecciona **New > Blueprint** y conecta el repositorio. El archivo `backend/render.yaml` define el servicio y PostgreSQL.
3. Render solicitará `ADMIN_PASSWORD` y `CORS_ORIGIN`. Coloca una contraseña inicial segura y temporalmente `*` si aún no conoces el dominio Vercel. Luego restringe CORS al dominio real.
4. Cuando el servicio esté activo, comprueba `https://TU-SERVICIO.onrender.com/api/health`.
5. Guarda la URL pública del servicio.

> Si prefieres crear recursos manualmente: crea una PostgreSQL en Render, luego un Web Service con Root Directory `backend`, Build Command `npm install`, Start Command `npm start`. Configura `DATABASE_URL` (Internal Database URL si están en el mismo workspace), `JWT_SECRET` (clave aleatoria larga), `ADMIN_PASSWORD` (clave segura) y `CORS_ORIGIN` (dominio Vercel).

## 2. Publicar frontend en Vercel
1. En Vercel importa el mismo repositorio.
2. Configura **Root Directory** como `frontend`.
3. Framework: Other; Build Command vacío; Output Directory `.`.
4. Antes del despliegue, edita `frontend/config.js` y reemplaza `https://TU-SERVICIO.onrender.com` por la URL real de Render.
5. Publica. Luego vuelve a Render y configura `CORS_ORIGIN` con el dominio `https://...vercel.app` y redepliega.

## 3. Primer acceso
- Usuario inicial: `admin`
- Contraseña inicial: el valor que configuraste en Render como `ADMIN_PASSWORD`.
- Si no configuras esa variable, el valor de respaldo es `Martinez2026!`; cámbialo antes de uso real.

## Funciones incluidas
- Catálogo precargado desde el Excel original, con los productos de ambas hojas.
- Inventario independiente para Pacífico y Chuquitanta.
- Compras con múltiples productos, proveedor, comprobante, fecha, forma de pago, subtotal, IGV/otros cargos y total.
- Entradas automáticas al inventario al guardar una compra.
- Salidas de consumo con validación de stock suficiente.
- Transferencias entre sedes con doble movimiento de auditoría.
- Proveedores, historial de movimientos, alertas por stock mínimo y exportación CSV.
- Login con token, contraseña cifrada y permisos básicos para usuarios administradores.

## Notas importantes antes de producción
- La cuenta inicial `admin` se crea automáticamente al inicializar la base de datos. Establece una contraseña fuerte y no compartas credenciales.
- La API cifra contraseñas con bcrypt y utiliza JWT. Configura un `JWT_SECRET` propio y largo.
- Render puede tener planes con suspensión o límites. Elige un plan de base de datos persistente y revisa su política de backups/retención; no uses almacenamiento local del servidor para datos operativos.
- En esta entrega los documentos/fotos de comprobantes y PDF no están habilitados; se registra tipo y número de comprobante. Se pueden incorporar con almacenamiento de objetos en una siguiente versión.
- La importación del Excel crea los productos con stock inicial cero. No se inventa ninguna existencia: registra el inventario físico inicial mediante compras iniciales o un proceso de apertura validado antes de operar.
- El sistema registra compras y movimientos nuevos; no permite borrar movimientos históricos desde la interfaz.
- Revisa que los nombres y unidades del catálogo correspondan a la operación real antes de iniciar registros productivos.
