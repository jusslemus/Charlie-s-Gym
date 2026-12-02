# Charlie's Gym — Prototipo de administración interna

Prototipo web (un solo archivo, funciona sin internet) para la gestión interna de un gimnasio.

## Cómo usarlo
1. Abre `index.html` con doble clic (Chrome, Edge, Firefox).
2. En la pantalla de acceso escribe tu nombre, elige el perfil (Administrador, Recepción,
   Entrenador, Mantenimiento) y pulsa **Entrar al panel**. El login es de demostración:
   **no pide contraseña ni credenciales**.
3. Los datos se guardan en el navegador (localStorage), así que el panel recuerda lo que
   registres. En Configuración → Restablecer datos de demostración vuelves al estado inicial.

## Módulos
- **Resumen**: KPIs de socios, pagos del mes, por cobrar y parque de máquinas; gráfica de
  ingresos a 6 meses, dona de estado de pagos, ranking de visitas y distribución por zona.
- **Usuarios**: 10 socios ficticios con plan, mensualidad, fecha de alta, último pago,
  visitas y estado de cuenta (activo / vencido / pausado). Alta y edición de socios,
  registro de pago, búsqueda, filtros segmentados y popover de filtros, exportación CSV.
- **Máquinas**: 20 equipos ficticios con modelo, zona, serie, estado
  (operativa / mantenimiento / fuera de servicio), último mantenimiento y usos acumulados.
  Alta, edición, ficha y alternancia de mantenimiento, filtro por estado y zona, exportación CSV.
- **Facturas**: desde la ficha de un socio se emite la factura de su mensualidad
  (subtotal, IVA 16 %, total, folio, periodo, método de pago, sello PAGADA/PENDIENTE).
  Se abre en una vista imprimible lista para **Guardar como PDF** y queda registrada en el
  historial, donde también se puede volver a ver o descargar.

## Detalles técnicos
- Un solo archivo index.html (~320 KB) con todo embebido: tipografía **Outfit** en base64,
  logo de marca en base64 e identidad visual *dark glass* con acento amarillo Charlie's Gym.
- Sin dependencias, sin CDN, sin conexión a internet requerida.
- Persistencia local con localStorage bajo la clave charlies_gym_db_v1.
- Montos en dólares (USD) con IVA 16 %.

## Datos ficticios
10 socios: Ana Fernández, Carlos Ramírez, Lucía Mendoza, Miguel Torres, Sofía Castro,
Jorge Villalobos, Paula Navarro, Ricardo Duarte, Elena Rojas, Iván Salazar.
20 máquinas: press de banca, press militar, sentadilla rack, press inclinable, remo con cable,
polea alta/media, extensora de pierna, curl bíceps, remo sentado, elíptica, bicicleta estática,
caminadora, escaladora, stepper, tríceps polea, estante de mancuernas, bancos abdominales,
cajas plyo y cuerdas de batalla.
