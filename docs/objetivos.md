# A1 · Problema, hipótesis y objetivos medibles (Factify)

**Proyecto:** Factify — Plataforma de verificación de noticias falsas mediante IA y contraste de fuentes  
**MPV desplegado:** https://factifyyy.vercel.app  
**Fuente de código:** repositorio `MrPipe7/Factifyyy`  
**Última actualización:** 2026-11-27

---

## Problema

La desinformación circula más rápido que la verificación. Las personas comparten contenido sin contrastar fuentes accesibles. Afecta a lectores en redes sociales, medios y entornos educativos. La causa raíz identificada en el diagnóstico (Ishikawa, cinco porqués, focus group exploratorio, n=4) es la **falta de herramientas simples** para evaluar una afirmación concreta antes de compartirla.

Factify **no** pretende resolver la desinformación como fenómeno social; aborda el caso de uso: *contrastar una afirmación y entender por qué se clasifica como confiable, dudosa o falsa*.

## Hipótesis

Si los usuarios disponen de una aplicación web que contrasta una afirmación con verificadores publicados, búsqueda web y un juez por API (Gemini), y muestra explicación y fuentes antes de compartir, entonces:

1. Mejorará su capacidad de clasificar noticias de ejemplo (medido antes/después con el mismo formulario).
2. El motor técnico alcanzará exactitud ≥ 85 % en conjuntos de evaluación controlados y no vistos en el ajuste.

## Objetivo general

Entregar un MPV accesible que permita verificar texto (y parcialmente URL/video) y clasificarlo en **Confiable**, **Dudosa** o **Falsa**, con explicación, fuentes y alerta preventiva.

## Objetivos específicos medibles

| ID | Objetivo específico | Métrica | Línea base | Meta | Método de medición | Resultado medido (MPV) | Estado vs meta |
|---|---|---|---|---|---|---|---|
| OE-1 | Precisión del motor de clasificación en noticias controladas | Exactitud (%) sobre conjuntos etiquetados | ~40–50 % solo reglas locales (Sprint 1–2, doc. interno) | ≥ 85 % | `npm run test:evaluation` modo `llm`, splits `holdout` y `final` | **Holdout 90 % (36/40)**; **Final 90 % (27/30)**; macro-F1 ~90 % | **Cumple** |
| OE-2 | Mejorar el acierto del usuario al clasificar noticias de prueba | % de aciertos (usuario) en 2 casos por participante | 63,6 % (14/22 clasificaciones) antes de usar Factify | Mejora respecto de la línea base | Formulario HU17 (Google Forms), n=11, 22 casos | **90,9 % (20/22)** después; 7 corregidas, 1 empeoró; coincidencia con Factify **19/22** | **Cumple** (mejora clara) |
| OE-3 | Utilidad y confianza percibida | Promedio escala Likert 1–5 (utilidad, comprensión, confianza) | Sin medición previa | ≥ 4,0 en utilidad y comprensión | Ítems del mismo formulario HU17 | Utilidad **4,27**; comprensión **4,64**; confianza **4,00**; facilidad **4,91** | **Cumple** en utilidad/comprensión |
| OE-4 | Reducir falsos positivos graves (falsa → confiable) | Conteo FP grave en evaluación técnica | Presente en iteraciones tempranas | 0 casos Falsa etiquetados como Confiable en holdout/final | Matrices en `docs/pruebas/evidencia/eval-*.txt` | **0/22** falsas como Confiable en reportes finales | **Cumple** |
| OE-5 | Disponibilidad del servicio en producción | `GET /api/health` responde 200 | — | 100 % en muestreo manual | 10 solicitudes HTTPS a producción, 2026-11-27 | 10/10 OK; latencia media ~180 ms (health) | **Cumple** (muestra reducida) |

## Validación por stakeholders

| Indicador | Stakeholder | Rol | Fecha | Registro |
|---|---|---|---|---|
| OE-2, OE-3 (prueba con usuarios y validación funcional/editorial) | **Germán Burgos Bravo** | Periodista, Licenciado en Comunicación Social. Coordinador de Comunicaciones en Agencia Bolder (`wearebolder.cl`) | 2026-11-28 | Aprobado con observaciones editoriales/UX. Registrado en Jira FTY-55 (HU17), FTY-13 a FTY-23 y `docs/pruebas/evidencia/stakeholder-test-*.jpeg` |
| OE-2, OE-3, OE-4 (análisis de casos de borde y explicabilidad) | **Sebastián Esteban Chacana Figueroa** | Periodista y Licenciado en Comunicación Social | 2026-11-29 | Aprobado con observaciones críticas sobre frases sencillas y criterios de cruce. Registrado en Jira FTY-55, FTY-22 (HU10) y `docs/pruebas/evidencia/stakeholder2-test-historial.jpg` |
| Objetivos técnicos OE-1, OE-4 | Felipe Figueroa | Desarrollador | 2026-11-26 | Evidencia en `docs/pruebas/evidencia/` commit asociado al informe |

### Dictámenes y retroalimentación de los Stakeholders

#### 1. Germán Burgos Bravo (28 de noviembre de 2026)
> *"Dentro de lo revisado pude notar que la plataforma Factifyyy funciona bien, es responsiva y rápida. Solo tuve una disyuntiva con una información que algunos medios tradicionales indicaron como ambigua y que la plataforma calificó como cierta. No sé si es problema de sesgo del medio o el criterio de los comandos para fijar las categorías, pero creo que es solo cosa de pulir y seguir dándole uso a la app.*  
> *Más allá de eso, no tuve problemas con su uso ni su navegación, tampoco con el análisis de otras noticias revisadas, cuya evaluación de Factifyyy coincide con el criterio de otros medios que abarcan la misma información.*  
> *En una primera impresión y acercamiento, Factifyyy podría convertirse en una excelente herramienta para la consulta rápida de informaciones cuestionables que necesitan verificación. Sugeriría, eso sí, una aplicación estética que comunique objetividad, seriedad, rapidez y compromiso con lo que promete. Quizás buenos referentes puedan ser otras plataformas como Fast Check, Mala Espina Check o Newtral. Siempre se agradece y valora el desarrollo de herramientas comprometidas con la información objetiva y veraz."*

#### 2. Sebastián Esteban Chacana Figueroa (29 de noviembre de 2026)
> *"Hechas todas las pruebas. Aparece efectivamente mi historial y me ofrece pegar texto cuando la página tiene error. Sin embargo, al ingresar frases los resultados son medio confusos. Dejé mi feedback en cada afirmación.*  
> *Útil y efectivamente, aparece al tratar de compartir, una advertencia respecto al contenido.*  
> *Me pareció útil. Sin embargo, la respuesta de la app es errónea, puesto que el ex Presidente sí anunció que será padre por segunda vez. Entre las fuentes citadas, eso sí, aparece un link que nos lleva a la noticia de que efectivamente será padre nuevamente.*  
> *Ahora voy con mi explicación: Creo que es una herramienta sumamente útil en tiempos como los que vivimos hoy. Sin embargo, al poner frases sencillas, la página se equivocó al entregarme al feedback en torno a su veracidad. Mi pregunta es ¿Cuáles son los criterios de la app para realizar este feedback? ¿Lo hace una IA que sólo analiza la forma de escritura y la entrega de datos? ¿Cómo se cruza la información? El límite que veo es que se equivoque la página, nada más."*

**Análisis conjunto de las validaciones:**  
Ambos periodistas coinciden en la **alta utilidad de Factify** como herramienta accesible para combatir la desinformación en tiempos actuales, y confirman el correcto funcionamiento de los flujos del MPV (ingreso, historial, modal de alerta preventiva antes de compartir, y trazabilidad con fuentes externas navegables). 

Asimismo, ambos aportan un valor analítico fundamental para la defensa:
1. **Comprensión del algoritmo y discrepancias en frases sintéticas:** La duda planteada por Sebastián (*"¿Cuáles son los criterios? ¿Cómo se cruza la información?"*) evidencia con precisión la arquitectura de 4 etapas de Factify (reglas lingüísticas locales deterministas + Fact Check Tools + Tavily + Gemini). En afirmaciones muy breves o descontextualizadas (como *"Gabriel Boric será padre nuevamente"*, clasificada como falsa o dudosa cuando en realidad era reciente y con fuentes presentes), el sistema penaliza la falta de contexto textual o activa umbrales conservadores si no hay desmentido formal ClaimReview, demostrando la necesidad de trabajo futuro en la ponderación de entidades temporales.
2. **Propuestas de mejora post-MPV:** Germán recomienda un rediseño sobrio inspirado en Newtral/Fast Check, mientras Sebastián enfatiza en transparentar en la interfaz el mecanismo de cruce (explicabilidad algorítmica).

> **Nota:** La guía Hito 3 exige aprobación de stakeholders **distintos del estudiante** para indicadores medidos con usuarios. La plataforma cuenta con doble validación profesional externa por periodistas colegiados.

## Referencias

- Evidencia evaluación: `docs/pruebas/evidencia/eval-holdout-llm-v3b.txt`, `eval-final-llm-v3b.txt`
- CSV HU17: archivo local del autor (`Prueba de Factify_ ¿te ayuda a reconocer noticias falsas_.csv`)