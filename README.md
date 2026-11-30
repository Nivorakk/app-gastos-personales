# Cuentas del mes

App de un solo archivo HTML para llevar los ingresos, el ahorro y los gastos compartidos de casa, mes a mes.

![Captura](captura.png)

## Funciones

- **Participantes con ingresos**: añade a las personas del hogar y lo que ingresa cada una ese mes.
- **Ahorro en € o en %**: fija una cantidad o un porcentaje de los ingresos y ve cuánto te queda para gastar.
- **Gastos con categoría y quién pagó**: cada gasto lleva su categoría y quién lo pagó (una persona o la cuenta común).
- **Gastos fijos**: los gastos marcados como fijos se copian solos al mes siguiente.
- **Reparto proporcional**: calcula quién debe a quién según lo que aporta cada uno de ingresos.
- **Historial de 6 meses**: ingresos, gastos y ahorro real de los últimos meses.
- **Compartir por WhatsApp**: el botón «Compartir» envía un resumen y un enlace. Quien lo abre ve tus cuentas en modo solo lectura, sin tocar sus propios datos. Los datos viajan dentro del enlace, no en ningún servidor.
- **Exportar e importar JSON**: guarda una copia de seguridad y recupérala en otro navegador.
- **Modo oscuro**: sigue el tema del sistema.

## Privacidad

Todo se guarda en el `localStorage` de tu navegador. No hay servidor, cuentas ni registro: los datos no salen de tu equipo. Si borras los datos del navegador, se pierden, así que exporta una copia de vez en cuando.

> **Aviso:** al navegar a un mes que todavía no existe, la app lo crea copiando los ingresos, el ahorro y los gastos fijos del último mes con datos.

## Cómo usarla

- **En local:** descarga el repositorio y abre `index.html` en el navegador. No hace falta instalar nada.
- **En línea:** prueba la demo en GitHub Pages: <https://nivorakk.github.io/app-gastos-personales/>.

La primera vez verás datos de ejemplo. Pulsa «Empezar de cero» para borrarlos y meter los vuestros.

## Licencia

[MIT](LICENSE) © 2026 Joan
