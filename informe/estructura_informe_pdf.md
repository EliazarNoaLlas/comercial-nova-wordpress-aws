# Guía para Exportar el Informe a PDF

## Objetivo

Explicar cómo transformar el informe base en Markdown ([`informe_final_base.md`](informe_final_base.md)) en un documento PDF final, ordenando correctamente las capturas de evidencia.

## Pasos recomendados

1. **Completar todos los placeholders** del archivo `informe_final_base.md` con la información real del despliegue (nombres, fechas, IDs de recursos, resultados obtenidos).

2. **Insertar las capturas de pantalla** en los lugares marcados con `[CAPTURA_AQUI]`, respetando el orden numerado definido en [`../evidencias/capturas_servicios/README.md`](../evidencias/capturas_servicios/README.md).

3. **Convertir el Markdown a PDF** utilizando alguna de las siguientes opciones:
   - Visual Studio Code con la extensión "Markdown PDF".
   - Pandoc: `pandoc informe_final_base.md -o informe_final.pdf`
   - Exportación directa desde un editor de Markdown compatible (Typora, Obsidian, etc.).

4. **Revisar la numeración de figuras y tablas** antes de la exportación final, asegurando consistencia con las referencias del texto (por ejemplo, "Figura 1", "Tabla 2").

5. **Verificar que las capturas sean legibles** en el PDF final, ajustando la resolución o el tamaño de imagen si es necesario.

## Orden sugerido de secciones en el PDF final

1. Carátula
2. Resumen ejecutivo
3. Introducción
4. Contexto del caso
5. Objetivos
6. Requerimientos técnicos
7. Arquitectura propuesta (con diagrama)
8. Servicios AWS utilizados
9. Implementación paso a paso
10. Seguridad
11. Alta disponibilidad y escalabilidad
12. Monitoreo
13. Costos
14. Pruebas
15. Resultados
16. Limitaciones de AWS Academy
17. Lecciones aprendidas
18. Conclusiones
19. Recomendaciones
20. Referencias
21. Anexos (capturas, scripts, CSV de costos)

## Recomendación final

Guardar el PDF final dentro del repositorio (por ejemplo, en la raíz o en una carpeta `informe/pdf/`) o adjuntarlo como entregable independiente, según lo indicado por el docente del curso.

## Referencias relacionadas

- [`informe_final_base.md`](informe_final_base.md)
- [`../evidencias/capturas_servicios/README.md`](../evidencias/capturas_servicios/README.md)
