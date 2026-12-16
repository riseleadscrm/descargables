# Recursos gratis de RISE IA

Guías que se envían a quien comenta la palabra clave en los videos de RISE IA. Cada guía es una página en GitHub Pages:

`https://riseleadscrm.github.io/descargables/<palabra>/`

Ejemplo: `https://riseleadscrm.github.io/descargables/wan/`

## Cómo agregar una guía nueva

1. Crea un archivo `<palabra>.md` (en minúsculas, sin tildes) con este encabezado:

   ```yaml
   ---
   layout: default
   title: Título de la guía
   description: Una frase sobre lo que aprende la persona.
   palabra: PALABRA
   permalink: /palabra/
   ---
   ```

2. Escribe el contenido: links oficiales, qué es, paso a paso, prompts listos y cuidados.
3. Agrega la guía a la tabla de `index.md` (la más nueva arriba).
4. Sube los cambios. GitHub Pages publica la página en uno o dos minutos.

Este repositorio es público: no subas información de clientes.
