---
layout: default
title: Verifica lo que dice la IA antes de publicarlo, con Lenz
description: Conecta Lenz a Claude y revisa datos, cifras y fuentes de tus textos contra fuentes públicas.
palabra: VERIFICA
permalink: /verifica/
logo: /assets/logos/verifica.png
---

## Links oficiales

- **Conector de Lenz para Claude:** [claude.ai/directory/connectors/lenz](https://claude.ai/directory/connectors/lenz)
- **Documentación en GitHub:** [github.com/lenzhq/lenz-mcp](https://github.com/lenzhq/lenz-mcp)

## Qué es

Lenz revisa las afirmaciones de un texto contra fuentes públicas de internet y te dice si se sostienen, con las fuentes que usó.

- **Revisión rápida:** unos 15 segundos, hasta 20 afirmaciones de un texto.
- **Revisión profunda:** unos 90 segundos por afirmación, con puntaje del 1 al 10 y fuentes con citas.
- **Revisión de fuentes:** comprueba si los enlaces que citas dicen lo que tu texto dice.

## Conéctalo a Claude

1. En Claude ve a **Configuración → Conectores**, busca **Lenz** y toca **+**. O entra directo a [claude.ai/directory/connectors/lenz](https://claude.ai/directory/connectors/lenz).
2. Inicia sesión una sola vez. No necesitas clave de API.
3. Pruébalo en un chat: "verifica con Lenz este dato: [afirmación]".
4. Pregunta "¿cuántos créditos de Lenz me quedan?" para ver tu saldo.

> Hay una cuota gratis que se renueva cada mes. La revisión profunda gasta unas 10 veces más que la rápida.

## Revisa tu post antes de publicarlo

Pega tu texto y este prompt en Claude con Lenz conectado:

> "Revisa con Lenz este texto antes de que lo publique:
> [pega aquí tu post, blog o guion]
>
> 1. Haz una revisión rápida de todas las afirmaciones.
> 2. Haz revisión profunda solo de las cifras y los datos que salgan dudosos.
> 3. Dame una tabla: afirmación, veredicto, fuente.
> 4. Reescribe las frases que no estén respaldadas."

## ¿La fuente dice lo que tú dices?

1. Pega el texto con los links que estás citando.
2. Pide: "Revisa con Lenz si cada fuente respalda la frase que la cita".
3. Por cada cita te dice si la respalda y te muestra el fragmento que leyó.
4. Cambia la frase o busca una mejor fuente donde no coincida.

## Más usos

- **Tu página web:** "Verifica con Lenz los datos de esta página de ventas: [texto]"
- **Propuesta a cliente:** "Revisa las cifras del mercado de esta propuesta antes de enviarla"
- **Mensaje que te llegó:** "¿Es cierto esto que me llegó por WhatsApp? [mensaje]"

## Antes de confiar

- Los veredictos orientan, no son absolutos. Si la rápida y la profunda no coinciden, confía en la profunda.
- "Sin registro público" no significa que sea falso: solo que no lo encontró publicado.
- Solo revisa fuentes públicas, no tus documentos internos. No envíes datos privados de clientes.
