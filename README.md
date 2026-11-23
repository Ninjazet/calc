# Elite Sports & Scents — Catálogo, Calculadora y Paquete Web Oficial

- **Sitio Web / Calculadora (Netlify)**: `/` abre `calculadora_precios_elite.html` junto con `imagenes webp/`.
- **Datos por mes (`datos/<mes>/`)**: cada mes (ej. `datos/octubre/`, `datos/noviembre/`) guarda sus PDFs, precios y reportes; los PDFs nuevos se validan contra el mes anterior para reutilizar imágenes, fichas y confirmaciones sin descargar dos veces.
- **Publicar paquete web oficial**: ejecuta `GENERAR_PAQUETE_OFICIAL.bat` (o `python scripts/publicar_todo.py --mes octubre`) para validar confirmaciones, fichas, géneros y SEO, y exportar todo listo a `paquete_web_oficial/`.
- **Documentación de scripts**: consulta [`scripts/LEAME_SCRIPTS.md`](scripts/LEAME_SCRIPTS.md).
