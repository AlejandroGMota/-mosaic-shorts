# Short · ¿Por qué una IA de 7B apenas cabe en una Mac de 8 GB? · 19 dic 2026

Serie I · IA por dentro. ID propuesto: **I14** (el I1 con este mismo tema se descartó el 27 oct; esta versión es nueva y más completa; `seguimiento.md` no se tocó).
Formato: 9:16, menos de 3 min. **NARRACIÓN** = lo que lees, escrito como se dice en voz alta. `[ANIM]` = lo que se anima; ahí los números van en forma escrita. Cada `[ANIM]` empieza con el tipo de escena reutilizable (**diagrama**, **barras**, **contador**, **flujo**, **zoom**, **comparación**).
Continúa el Short «RAM, ROM y disco: ¿quién olvida todo al apagar?»: misma barra de RAM y mismos colores.
Duración estimada: 291 palabras ÷ 2.9 palabras por segundo ≈ 100 s (1 min 40 s). La pregunta del gancho se dice en unos 4 s; la imagen la plantea desde el primer cuadro.
Datos verificados al 19 dic 2026; fuentes y pendientes al final.

---

### I14 ¿Por qué una IA de 7B apenas cabe en una Mac de 8 GB?

#### Escena 1 · Gancho (0–8 s)

**NARRACIÓN:**
¿Cabe una IA de «siete be» en una Mac de ocho gigas? Cabe, pero apenas. Y la culpa es de la RAM.

`[ANIM]` **barras.** Desde el primer cuadro: la barra horizontal de RAM del Short de RAM/ROM, rotulada «8 GB», y encima un bloque «IA 7B» que baja y se atora en el borde. Texto grande: «¿cabe?».

#### Escena 2 · Qué es el 7B (8–22 s)

**NARRACIÓN:**
La be es de billion, miles de millones en inglés. El modelo guarda todo lo que aprendió en siete mil millones de números, que se llaman parámetros. Y para que te conteste rápido, todos tienen que estar en la RAM.

`[ANIM]` **zoom + flujo.** Zoom al bloque «IA 7B»: se abre en una cuadrícula de puntitos que no se acaba. Contador «7 000 000 000 parámetros». Los puntitos viajan del icono de disco a la barra de RAM (misma flecha disco → RAM del Short anterior).

#### Escena 3 · Parámetros por bytes (22–43 s)

**NARRACIÓN:**
¿Cuánto ocupa eso? Depende de cuántos bytes usa cada número.
Con dos bytes por número, siete mil millones por dos son catorce gigas. No cabe.
Con un byte, unos siete gigas. Todavía no.
Con medio byte, unos cuatro gigas. Ahora sí.
Guardar cada número con menos precisión se llama cuantizar. El modelo se achica mucho, a cambio de perder algo de calidad.

`[ANIM]` **contador + barras.** Fórmula grande: «7 000 000 000 × bytes por número». Tres pasos sobre la barra de 8 GB:
1. «× 2 bytes (16 bits) = 14 GB»: el bloque se sale de la barra (coral).
2. «× 1 byte (8 bits) ≈ 7 GB»: cabe raspando y no deja nada (ámbar).
3. «× ½ byte (4 bits) ≈ 4 GB»: cabe con espacio (menta).
Para «cuantizar»: un número «0.73519» que pierde decimales hasta «0.7».

#### Escena 4 · Por qué apenas (43–60 s)

**NARRACIÓN:**
Pero esos ocho gigas no son solo para la IA. El sistema y tus apps abiertas ya ocupan su parte. Y mientras platicas, la IA guarda la conversación en memoria. Por ejemplo, en un modelo de siete be, una conversación de unos cuatro mil tokens ocupa otro medio giga.

`[ANIM]` **barras.** La barra de 8 GB se llena por capas: «sistema y apps» (gris, sin número), «modelo ≈ 4 GB» (menta) y «conversación» que crece con cada burbuja de chat hasta «≈ 0.5 GB con 4 096 tokens». Al final queda una franja delgada libre que parpadea.

#### Escena 5 · Memoria unificada (60–80 s)

**NARRACIÓN:**
¿Y por qué en una Mac funciona? En muchas computadoras, la tarjeta de video tiene su propia memoria. En las Mac con chip de Apple, el procesador y la parte gráfica comparten una sola memoria. Así, la parte gráfica, que es la que hace las cuentas de la IA, lee el modelo sin copiarlo de un lado a otro.

`[ANIM]` **comparación + diagrama.** Izquierda: «computadora con tarjeta de video»: dos cajas de memoria separadas (RAM y memoria de video) y el modelo copiándose de una a otra con una flecha. Derecha: «chip de Apple»: un solo bloque de memoria con el procesador y la parte gráfica conectados a él, y el modelo una sola vez en medio. Rótulo: «memoria unificada».

#### Escena 6 · Qué hacer (80–93 s)

**NARRACIÓN:**
Entonces, con ocho gigas tienes dos caminos. Usar un modelo de siete be cuantizado y cerrar lo demás. O uno más chico, de tres be, que cuantizado pesa unos dos gigas y te deja espacio para trabajar.

`[ANIM]` **comparación.** Dos barras de 8 GB lado a lado. Izquierda: «7B a 4 bits ≈ 4 GB» + apps cerradas (iconos que se apagan). Derecha: «3B a 4 bits ≈ 2 GB» con apps abiertas y espacio libre.

#### Escena 7 · Cierre al video largo (93–101 s)

**NARRACIÓN:**
Yo tengo justo una Mac de ocho gigas. En el video completo pruebo cuáles caben y cómo se sienten. Está en el canal.

`[ANIM]` **flujo.** La barra de RAM se encoge a una miniatura del video largo con su título (pendiente) y una flecha hacia ella. Sin texto de «suscríbete».

---

## Fuentes

- **Escena 2 · «siete mil millones de parámetros»:** [Mistral AI: Mistral 7B (arXiv 2310.06825), resumen «7-billion-parameter language model»](https://arxiv.org/abs/2310.06825).
- **Escena 3 · 14 / 7 / 4 GB:** la cuenta es directa (7 × 10⁹ × 2 B = 14 GB; × 1 B = 7 GB; × 0.5 B = 3.5 GB más los datos extra de cada bloque). Contra archivos reales del mismo tamaño de modelo: [TheBloke/Llama-2-7B-GGUF](https://huggingface.co/TheBloke/Llama-2-7B-GGUF/tree/main): Q8_0 = 7.16 GB y Q4_K_M = 4.08 GB (consultado el 19 dic 2026).
- **Escena 4 · medio giga por 4 096 tokens:** cálculo con la arquitectura de la tabla 1 de [Mistral 7B (PDF)](https://arxiv.org/pdf/2310.06825): 32 capas, 8 cabezas de clave y valor, 128 dimensiones por cabeza. Por token: 2 (clave y valor) × 32 × 8 × 128 × 2 bytes = 131 072 bytes = 128 KiB. Por 4 096 tokens: 512 MiB ≈ 0.5 GB. Supone la memoria de la conversación en 16 bits.
- **Escena 5 · memoria unificada:** [Apple Newsroom, 10 nov 2020: «a unified memory architecture that brings together high-bandwidth, low-latency memory into a single pool» y «access the same data without copying it between multiple pools of memory»](https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/). Que la parte gráfica hace las cuentas: [llama.cpp: «Apple silicon is a first-class citizen - optimized via ARM NEON, Accelerate and Metal frameworks»](https://github.com/ggml-org/llama.cpp) (Metal es la forma de usar la parte gráfica en la Mac).
- **Escena 6 · modelo de 3B ≈ 2 GB:** [bartowski/Llama-3.2-3B-Instruct-GGUF](https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/tree/main): Q4_K_M = 2.02 GB (consultado el 19 dic 2026).

## Pendiente de verificar antes de publicar

- **Escena 4 · «el sistema y tus apps ocupan su parte»:** no encontré una cifra oficial de cuánto ocupa macOS, por eso no va número. Antes de animar, abrir el Monitor de Actividad en la Mac M1 de 8 GB (pestaña Memoria, sin apps abiertas) y usar esa cifra en la capa gris, con la fecha.
- **Escena 4 · tokens:** el medio giga es para un modelo como Mistral 7B. En un modelo de 7B con 32 cabezas de clave y valor en vez de 8 (confirmar en su ficha; Llama 2 7B sería el caso) la misma conversación ocuparía unas cuatro veces más; por eso el guion dice «por ejemplo».
- **Escena 5:** se dejó fuera el límite de cuánta memoria puede usar la parte gráfica en una Mac de 8 GB: solo aparece como suposición en un foro de Apple («75 %»), sin documento oficial.
- **Escena 3 · «perder algo de calidad»:** no va número de pérdida porque depende del modelo y del método.
