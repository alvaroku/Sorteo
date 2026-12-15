# 🎉 Sorteo de Nombres

**Una aplicación web simple y elegante para realizar sorteos de nombres de forma rápida y divertida.**

---

## 📋 ¿Qué es?

**Sorteo de Nombres** es una herramienta web interactiva que te permite realizar sorteos aleatorios de manera visual y entretenida. Perfecta para rifas, concursos, juegos, selección de ganadores en eventos o cualquier situación donde necesites elegir un nombre al azar de forma justa y transparente.

## ✨ Características

- 🎲 **Sorteo Aleatorio**: Selección completamente aleatoria y justa de ganadores
- 🎨 **Animación Visual**: Efecto visual atractivo que hace el sorteo más emocionante
- ➕ **Agregar Múltiples Nombres**: Añade nombres uno por uno o varios a la vez separados por comas
- ❌ **Eliminar Participantes**: Remueve nombres fácilmente de la lista antes del sorteo
- 📱 **Funciona en Cualquier Dispositivo**: Compatible con móviles, tablets y computadoras
- ⚡ **Sin Complicaciones**: No requiere instalación, registro ni descargas
- 🎉 **Resultado Visual**: El ganador se destaca con animación y efectos especiales

## 📖 ¿Cómo usarlo?

1. **Agrega participantes**: Escribe los nombres en el campo de texto y presiona "Agregar" o Enter
2. **Inicia el sorteo**: Haz clic en el botón "¡Sortear!"
3. **Observa la magia**: Disfruta de la animación mientras se selecciona el ganador
4. **¡Ganador!**: El nombre seleccionado se mostrará destacado con efectos especiales 🎉

## 🎯 ¿Para qué puedes usarlo?

- Rifas y sorteos en eventos
- Selección de ganadores en concursos de redes sociales
- Elegir turnos o equipos aleatoriamente
- Sorteos de premios en empresas
- Dinámicas de grupo y juegos
- ¡Y cualquier situación donde necesites elegir al azar!

## 🚀 Despliegue

Se publica en **https://sorteo.kudev.mx** desde el VPS, igual que `kudev`:

```
push a master
  -> rsync public/        -> /var/www/sorteo.kudev.mx   (host del VPS)
  -> scp deploy/*         -> /opt/sorteo/
  -> docker compose up -d (contenedor sorteo-web, nginx:alpine, sin puertos publicados)
  -> verifica que sorteo-web responda
```

El TLS lo termina el borde (`borde-caddy`, repo `borde`) desde `sitios/sorteo.caddy`.

Secrets del repo: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY` (obligatorios) y
`VPS_PORT`, `VPS_PATH`, `VPS_STACK_PATH` (opcionales).
