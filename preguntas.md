 App

  1. ¿Cómo se llama la app? Necesito el nombre y el package ID. El package ID es permanente una vez que se crea el proyecto Flutter.
  Ejemplos: com.juanlisboa.lifeapp, com.honeypotlabs.lifeos, etc.

  me gusta lige os y com.honeypotlabs.lifeos 

  2. ¿El repo de GitHub va en honey-pot-labs o en tu cuenta personal? ¿Cómo se llama el repo?
   honey-pot-labs creemos lo como lifeos
  ---
  Android — lo más crítico técnicamente

  3. ¿Cuál es tu teléfono Android exacto? (marca y modelo, ej: Samsung Galaxy A54, Xiaomi Redmi Note 12, etc.)
    samsung s22 pero la idea es que sea para todos los dispositivos en el futuro.

  4. El overlay de las 7:15am — ¿qué debe pasar si el teléfono está bloqueado/con pantalla apagada?
  - Opción A: La alarma enciende la pantalla y muestra el overlay incluso en la pantalla de bloqueo (máximo impacto, más complejo)
  - Opción B: Manda una notificación que toca en la pantalla de bloqueo, y el overlay aparece cuando desbloqueas (más confiable)
  - Opción C: Solo aparece cuando abres el teléfono después de las 7:15am (más simple)

  opcion c 

  5. ¿La app solo necesita funcionar en Android por ahora? Tienes Android + Mac pero no iPhone. Construir el overlay para iOS es una
  arquitectura completamente diferente y duplica la complejidad del MVP. ¿Lo dejamos para después?

  no, pero por que tan dificil? tengo mac puedo usar el simulador o no? 

  6. ¿La app va a ser un APK que te instalas tú mismo, o quieres subirla a Play Store?
  Si es solo para uso personal, podemos usar permisos que Play Store complica (alarmas exactas, overlay sin restricciones).

  mira, primero solo yo, cuando yo valide que me sirve quizas la venda, lo que pasa es que es personal.

  ---
  Comportamiento de los overlays

  7. Overlay de mañana: ¿se puede cerrar con "Done" sin haber escrito nada?
  - Sí → es solo un recordatorio amigable
  - No → es coercitivo como el de la noche (mismo nivel de "no puedes escapar hasta interactuar")

  NO tiene que escribir si o si. 

  8. Overlay de noche: ¿hay algún escape de emergencia? Por ejemplo si estás manejando a las 9pm, ¿puedes posponer 15 minutos? O es 100% sin
  escape.

    si obvio que puedes, pero solo 3 veces, la primera te sale el timer y tu elijes hasya 30 min, luego otro que diga 15 min y el último no te deja. si dices estoy manejando boton extra, la idea es que te salete en 2 horas más si dice sigue manejando te deja, pero en la noche te obliga.

  ---
  Hábitos iniciales

  9. ¿Cuáles son tus hábitos de arranque? El HANDOFF menciona: Box ✓, Revisión semanal ✓, Sin gasto impulsivo ✓. ¿Cuáles son los que vas a
  trackear desde el día 1? ¿Cuáles son obligatorios y cuáles opcionales?

    es que no quiero que sea fijo, quiero que sea variable que yo elija. desde el dia 1 quiero elejir.

  10. ¿Cuál quieres que sea tu frase de castigo? (mínimo 10 caracteres, la que tendrás que escribir N veces si fallás un hábito obligatorio).
   Puedes elegirla ahora o durante el onboarding.

   exacto, que lo hagas desde el onbiarding, que vengas 5 predeterminadas y que se peuda cambiar luego

  ---
  Base de datos

  11. ¿Ya tienes un proyecto en Supabase o creo uno nuevo?

  ya tengo el proyecto osea esta el proyecto en realidad no cree una app gral, no se como hacerlo

  12. Sobre Isar DB: El autor original lo abandonó y ahora lo mantiene la comunidad (último commit junio 2025). No está muerto pero tampoco
  tiene garantías de futuro. La alternativa activa es Drift (SQLite, mantenido por el equipo de tools.dart de Google). Para este proyecto
  (personal, un solo usuario) ambos funcionan. ¿Prefieres quedarte con Isar según los requirements, o cambiamos a Drift?

    prefiero uno que sea infinito, la drift es buena y se va a mantener, demosle con esa
  ---
  Respóndeme todo esto y arrancamos.
