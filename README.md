# TORO — Performance Tracker v1.0

PWA personal, sin dependencias, sin backend ni cuentas. Interfaz responsive en español. Todos los registros se guardan en localStorage del origen de la app. El primer inicio no contiene datos corporales inventados.

## Probar en Windows

Abrí `index.html` en Chrome/Edge para una prueba local. Para verificar PWA/offline, ejecutá en esta carpeta `python -m http.server 8000` y abrí http://localhost:8000/ . El almacenamiento del archivo local y el de la URL publicada son independientes.

## Publicar e instalar en iPhone

1. Subí el contenido de esta carpeta (no la carpeta contenedora) a un hosting estático con HTTPS, como GitHub Pages, Vercel o Netlify. No requiere build ni npm. Si usás GitHub Pages, publicá la rama main desde la raíz. El repositorio debe contener únicamente código, nunca tus backups privados.
2. Abrí la URL HTTPS resultante en Safari del iPhone. Esperá la primera carga con conexión.
3. Tocá Compartir → Agregar a pantalla de inicio → activá Abrir como app web si aparece → Agregar.
4. Abrí TORO desde el icono. Probá un registro, cerrá y volvé a abrir. Comprobá modo avión después de la primera carga.
5. Exportá un JSON desde Perfil como respaldo semanal. Importar reemplaza los datos existentes. El CSV resume registros diarios; el JSON incluye las series y cardio completos.

## Alcance v1
- Inicio con cuenta regresiva configurable, fase, métricas reales y progreso.
- Musculación: rutinas A–E y abdomen; series editables, kg, repeticiones, RIR, últimas cargas, finalización y temporizador (visual; no notifica de manera confiable si iOS suspende la app).
- Cardio con minutos, distancia, FC, inclinación y velocidad.
- Nutrición: menú fijo inicial, checklist, macros reales manuales, agua, pasos, sueño, creatina y notas. No calcula macros automáticamente a partir de las comidas.
- Medidas y curvas reales, resumen de últimos 7 días, copiar/descargar informe.
- Backup JSON, restauración, CSV, modo offline por service worker.

## Límites y próximos pasos
No hay sincronización entre equipos, Apple Health, fotos, coach IA automático, editor de rutinas ni base de datos de alimentos. Los datos locales pueden perderse si se limpia el navegador; guardá backups. No se han probado en iPhone físico. El menú y objetivos iniciales son orientativos; se ajustarán según las mediciones y el progreso. Para nuevas versiones, conservar la clave de almacenamiento o migrar datos y actualizar la versión de caché en sw.js.
