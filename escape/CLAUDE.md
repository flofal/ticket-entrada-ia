# CLAUDE.md — Recursos de clase "tech para profes"

Contexto para construir materiales y herramientas para mis clases. Leelo siempre antes de generar cualquier cosa.

## Quién soy / para quién es
- Florencia (Flo), docente de Ciencias de la Computación en Colegio y Liceo Los Pilares (Uruguay), marco ANEP/EBI.
- Grupos de ~17 alumnas (mujeres). Grados: 7mo, 8vo, 9no.
- Lo que genero acá es para mis clases: materiales para las alumnas o herramientas para usar en clase.

## Idioma y tono
- TODO en español rioplatense, voseo (vos, tenés, mirá, hacé, fijate). Nunca "tú/tu".
- Cercano y claro, apropiado para adolescentes de ~12 a 14 años.

## Marca "tech para profes" (aplicar siempre)
- Paleta: Azul night `#1A385E` · Verde tecno `#017361` · Lavanda `#D7CAFF` · Menta `#E1FDCB` · Blanco humo `#F5F5F5`.
- Tipografía: **Raleway** (con fallback `sans-serif` por si no carga).
- Materiales para alumnas: **SIN wordmark ni logo**. Solo paleta + tipografía.

## Dispositivos y entorno (importante)
- En la escuela hay **25 laptops Lenovo; 5 no andan (~20 funcionan)** para ~17 alumnas. **NO hay Ceibalitas.** Nunca asumir Ceibal.
- Se abren en **Chrome**. Celulares prohibidos en clase.
- El **wifi puede fallar**: las herramientas tienen que poder andar **offline**, sin depender de internet ni de cuentas.

## Herramientas HTML (lo que suelo construir)
- Un solo archivo `.html` **autocontenido** (CSS y JS inline). Sin dependencias externas obligatorias.
- Tiene que andar **offline**: si uso Google Fonts, que haya fallback; nada que se rompa sin internet.
- **No usar `localStorage`/`sessionStorage`** (a veces falla). Estado en variables de JS.
- Responsive, botones grandes, foco visible (accesible).
- Sin marca/wordmark si es para las alumnas.
- Distribución: las subo a Google Classroom como "material" y las alumnas las abren en el navegador.

## Cómo enseño (no negociable)
- **Experiencia primero, nombre después**: las alumnas viven el concepto antes de que se lo nombre.
- **Parte práctica sustancial en cada clase**: usan la compu creando/haciendo algo. Que escuchen o solo llenen la bitácora = la clase fracasa.
- **Evaluación "blindada"**: las tareas se anclan al contexto y a las decisiones de cada alumna, no a un producto copiable.
- **Rutina de cierre**: "Antes pensaba / Ahora pienso".
- **Nada de relleno.** Si sobra tiempo, que avance algo real, no más de lo mismo.
- **Sin gamificación con XP ni Casas/Casas de puntos**, salvo que lo pida explícitamente. (Un juego puntual como un escape room está bien cuando lo pido; sistemas de puntos permanentes no.)

## Qué estoy trabajando ahora (8vo · Bloque 1 — IA y sesgo)
- Datos y etiquetas → entrenar el modelo → probar.
- **Sesgo** = aprende torcido por los datos (falla siempre en los mismos casos).
- **Alucinación** = inventa con seguridad; nunca dice "no sé".
- Herramienta base con las alumnas: Teachable Machine.

## Si construyo un juego de repaso / escape room
- **Autocorregible**: la alumna sabe sola si va bien (no necesito estar yo al lado).
- **Las respuestas equivocadas enseñan**: dan una pista, no solo "mal".
- Anclado a **ejemplos concretos**, no a definiciones sueltas.
- Corto (~10-15 min) si es de apertura.
- Tiene que poder usarse **con una suplente**: instrucciones mínimas, se maneja solo.

## Preview rápido
- Abrir el `.html` directo en Chrome (doble clic), o `python3 -m http.server` y abrir en el navegador.
