# Optimización de rutas para repartidores

Aplicación web que asigna pedidos de comida al repartidor más cercano, ordena sus paradas y dibuja la ruta sobre las calles en un mapa. Proyecto escolar en equipo (FIME-UANL).

## Mi participación

Programé las funciones de asignación de pedidos y de cálculo de ruta.

## Funciones

- **Administrador:** da de alta y de baja tiendas y repartidores.
- **Tienda:** registra pedidos y consulta su estado.
- **Repartidor:** ve sus paradas en orden, la ruta en el mapa y marca sus llegadas.
- Actualización de datos en tiempo real con Firestore.

## Cómo funciona

1. La distancia entre puntos se calcula con la fórmula de Haversine.
2. Cada pedido se asigna al repartidor disponible más cercano.
3. Una heurística ordena las paradas de recolección y entrega.
4. OSRM traza el recorrido sobre las calles y Leaflet lo muestra en el mapa.

## El reto: probarlo como en la vida real

Al crear la heurística, nos pidieron demostrarlo funcionando con 4 computadoras: 2 taquerías y 2 repartidores, lanzando, recibiendo y entregando pedidos al mismo tiempo. Fue difícil sincronizarnos, pero lo logramos con colas para los pedidos en espera y con heurísticas para las rutas.

## Tecnologías

HTML, CSS, JavaScript, Firebase Authentication, Cloud Firestore, Leaflet, OpenStreetMap y OSRM.

## Cómo ejecutarlo

Necesitas [Node.js](https://nodejs.org) y conexión a internet.

1. Clona el repositorio y abre una terminal en su carpeta.
2. Inicia un servidor local:

   ```bash
   npx http-server -p 8000 -a localhost -c-1
   ```

   En PowerShell, si `npx` está bloqueado, usa `npx.cmd`.
3. Abre `http://localhost:8000` en el navegador.
4. Inicia sesión con una cuenta registrada en el proyecto de Firebase.

No abras `index.html` con doble clic, porque OpenStreetMap puede bloquear el mapa.

Para usar tu propio Firebase:

1. Crea un proyecto y activa el acceso con correo y contraseña.
2. Reemplaza `firebaseConfig` en `index.html`.
3. Publica las reglas de `firestore.rules`.
4. Crea tu usuario y un documento `usuarios/{UID}` con `rol: "admin"`.

## Limitaciones

Es una demostración escolar. Las cuentas registradas tienen permisos amplios sobre pedidos y repartidores.
