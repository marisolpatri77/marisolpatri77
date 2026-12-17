# Hola, soy Marisol Castillo 👋

Me estoy formando como desarrolladora junior, con interés en **QA, testing y automatización**.

## Proyecto destacado: Feria Andina

Aplicación web para que las cooperativas de productores y artesanos de la Quebrada y la Puna publiquen su catálogo, reciban pedidos, controlen su stock y vean sus ventas. La construimos en equipo (3 personas), con IA en todas las etapas, durante el curso AI Developer Accelerator & Professional Skills.

👉 **Repositorio:** [FeriaAndina-Integrador](https://github.com/CatyLap/FeriaAndina-Integrador)

### El problema
Las cooperativas venden en ferias y por WhatsApp: los pedidos se pierden, no llevan control de stock y no saben qué se vende más.

### Mi rol
Calidad: revisé y probé los **tests**, la **integración continua** (GitHub Actions) y la **documentación**. La IA generó esa base y yo la verifiqué.

### Una decisión técnica
Si una cooperativa intenta modificar un pedido de otra, la API responde **404 y no 403**, para no revelar que ese pedido existe. Lo comprueban los tests de integración.

### Cómo usamos la IA
Para el contrato de la API, el código, los tests y la documentación. Cada propuesta quedó registrada con su veredicto en la [bitácora](https://github.com/CatyLap/FeriaAndina-Integrador/blob/main/docs/bitacora.md). Por ejemplo, descartamos columnas en inglés porque contradecían las reglas del proyecto.

### Impacto
- 44 tests automáticos: 30 de reglas de negocio, 4 del carrito y 10 de integración de la API.
- Contrato y MVP en unas 2 horas con IA; sin IA habría llevado mucho más tiempo ([medición](https://github.com/CatyLap/FeriaAndina-Integrador/blob/main/docs/impacto.md)).

### Qué mejoraría
- Login real con contraseña y token (hoy es un selector de usuarios).
- Proteger la rama principal para que el CI bloquee los cambios que fallan.
- Trabajar con ramas y pull requests desde el principio.

### Links
- 🎤 [Mi pitch de 60 segundos](https://drive.google.com/file/d/1KVcNy4hEoxIAcBsjclVVLR9gtCM-fUxg/view?usp=sharing)
- 💻 [Repositorio](https://github.com/CatyLap/FeriaAndina-Integrador)
