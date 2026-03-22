# SKULL-INDEX-HTML

Pagina de index anti-hacker para servidor Raspberry Pi con estetica cybersecurity/hacker.

## Caracteristicas

### Visual
- Calavera SVG animada con ojos rojos parpadeantes y anillo orbital giratorio
- Efecto Matrix (lluvia de caracteres en canvas)
- Efecto glitch en titulo "ACCESS DENIED"
- Scanlines estilo CRT
- Colores neon verde/rojo/cyan sobre fondo oscuro
- Diseno responsive (mobile + desktop)

### Paneles informativos
- **Server Status** — Host, Firewall, IDS/IPS, SSH, Uptime simulado
- **Threat Monitor** — Contadores animados de ataques bloqueados, port scans, fuerza bruta

### Terminal simulada
- Logs de seguridad que aparecen con animacion de escritura
- Mensajes automaticos cada 5 segundos (scans, bloqueos, alertas)

### Deteccion de IP real
- Usa `api.ipify.org` para obtener la IP publica real del visitante
- Se muestra en el panel y se registra en el terminal

### Honeypot (formulario falso)
- Formulario de login decorativo que no envia datos
- Muestra mensajes intimidantes al intentar autenticarse
- Registra cada intento en el terminal simulado
- Sanitiza input para prevenir XSS

### Proteccion anti-DevTools (5 capas)
1. **Click derecho bloqueado** — Desactiva menu contextual
2. **Atajos de teclado** — Bloquea F12, Ctrl+Shift+I/J/C, Ctrl+U, Ctrl+S
3. **Detector de ventana** — Detecta DevTools abierto por cambio de tamano, destruye la pagina mostrando "INTRUSION DETECTED"
4. **Trampa de consola** — Objeto con getter que lanza error al ser inspeccionado en la consola
5. **CSS anti-seleccion** — No se puede seleccionar texto ni arrastrar imagenes/SVG

## Archivos

| Archivo | Descripcion |
|---|---|
| `index.html` | Codigo fuente legible para editar |
| `index.min.html` | Version minificada + JS ofuscado para produccion (~37% menos tamano) |

## Uso en Raspberry Pi

1. Copiar `index.min.html` al directorio web del servidor
2. Renombrar a `index.html`

```bash
cp index.min.html /var/www/html/index.html
```

## Stack

- HTML5 + CSS3 + JavaScript vanilla
- Sin dependencias externas (solo Google Fonts: Orbitron + Share Tech Mono)
- Todo en un solo archivo HTML
