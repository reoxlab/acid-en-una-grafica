# SPEC interno — acid-en-una-grafica «Acid en una gráfica»

- Fecha: sáb 22 may 2027, 19:00 CST (Semana de sonidos 17–23 may 2027).
- Estado: agendado-con-SPEC, sin construir. Aprobado por Francisco 2026-12-15 («Serie de sonidos»). Es el 24.º vídeo de sonificación.
- Referencia interna (solo aquí, sin crédito público ni leyenda en vídeo/textos): reel https://www.instagram.com/reel/Demu4phxerW/ — acid techno en calculadora gráfica. No copiar su música, patrón ni parámetros: línea, patrón y síntesis propios.

## Idea
Una línea de bajo tipo acid nace de una gráfica: cada nota es un punto de la curva y el barrido del filtro resonante se dibuja como otra curva que sube y baja sobre el espectro. Lo que se ve es lo que suena: la frecuencia de corte del filtro sigue la curva en pantalla, y el «chillido» acid aparece cuando la resonancia cruza los armónicos de la nota.

## Esqueleto (guía de marca §2.3)
- Gancho 0–3 s: la curva del filtro barriendo con el bajo sonando + pregunta con promesa («¿Por qué chilla este bajo? Te enseño la curva que lo hace chillar, en hercios.»).
- Desarrollo: patrón propio de 16 pasos en pantalla como gráfica nota/tiempo; entra la curva de corte del filtro, primero quieta (bajo apagado) y luego barriendo (bajo acid), con la frecuencia de corte marcada en vivo en Hz.
- Bucle abierto breve al entrar al contraste: «y hay un punto donde el filtro canta solo» — el contraste lo cumple: resonancia alta con corte fijo sobre un armónico, autooscilación audible marcada en el espectro, frente a resonancia baja, que suena plana.
- Código breve a mitad (1–6 líneas clave fijas, letra grande): oscilador diente de sierra, filtro paso bajo resonante y curva de corte; archivo completo en el repo, enlazado en descripción.
- Logo v2 circuito dorado en cabecera; tarjeta de suscripción solo al final.
- Audio: la línea acid sintetizada ES el audio (síntesis propia por código, sin muestras ajenas); no lleva tema musical CC0 encima. Crédito en textos: «Síntesis propia».
- Todo en español y métrico; 1080×1920, 30 fps, 45–48 s.

## Cifras medidas (verificadas en el WAV final)
- BPM medido por onsets en el WAV final contra el BPM declarado en pantalla (desviación ≤ 1 BPM); patrón de 16 pasos contado nota a nota.
- Frecuencia de corte del filtro: curva declarada en Hz (mínimo y máximo del barrido) verificada en el espectro del WAV final: el pico resonante medido por FFT en ventanas cortas sigue la curva dentro de ±5 %.
- Notas de la línea leídas del WAV final (FFT por paso) contra la secuencia declarada, nota a nota.
- Patrón, línea y parámetros propios, compuestos para este vídeo; sin música ajena ni con derechos.

## Construcción (cuando toque, en Magi)
- Python propio: oscilador diente de sierra, filtro paso bajo resonante de 4 polos (estilo escalera) implementado por código, secuenciador de 16 pasos con acentos y deslizamientos, render de curvas nota/tiempo y corte/tiempo sincronizados por muestra.
- Tests: notas medidas = secuencia declarada; BPM medido = declarado ±1; pico resonante sigue la curva de corte ±5 %; sin clipping (pico ≤ −1 dBFS).
- Repos: Gitea privado fpena/acid-en-una-grafica y GitHub público reoxlab/acid-en-una-grafica (dev por defecto, nunca push a main).
- Publicación: 5 redes sincronizadas 19:00 CST (FB Página «Reox Lab», IG, Threads, YT @reoxlab, X ≤280 caracteres) + TikTok en tanda posterior. Programar FB/YT/X el sáb 24 abr 2027.
