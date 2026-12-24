MENTAL FLOW - PAQUETE PARA GITHUB PAGES

Publicación:
1. Crea un repositorio público en GitHub llamado mental-flow.
2. Extrae este ZIP.
3. Sube TODOS los archivos de esta carpeta a la raíz del repositorio (index.html debe quedar en la raíz).
4. En GitHub abre Settings > Pages.
5. En Build and deployment, selecciona Deploy from a branch.
6. Selecciona la rama main y la carpeta /(root), guarda.
7. GitHub mostrará el enlace del sitio en esa misma sección.

La aplicación guarda estadísticas en el almacenamiento local del navegador.
Las actualizaciones del sitio no borran ese almacenamiento. Como los datos son locales,
no se sincronizan automáticamente entre dispositivos. Se recomienda exportar una copia
de seguridad desde la aplicación antes de cambios importantes.

El service worker usa estrategia de red para las páginas, con respaldo en caché sin conexión.
