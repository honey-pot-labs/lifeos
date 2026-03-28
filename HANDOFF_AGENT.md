# Handoff para agente — Life OS App
**Fecha:** 27 marzo 2026
**Estado:** Proyecto iniciado, Flutter pendiente de crear
**Repo:** https://github.com/honey-pot-labs/lifeos

---

## Contexto del usuario

- **Nombre:** Juan Cristóbal Lisboa Naeter
- **Idioma:** Español neutro, SIN VOSEO. Nunca "vos/tenés/hacés". Siempre "tú/tienes/haces".
- **Dinámica de trabajo:** spec-driven, paso a paso. NO desarrollar todo de una. Mostrar cada paso, esperar aprobación, luego continuar.
- Lee `REQUIREMENTS.md` y `preguntas.md` en este mismo directorio para el contexto completo.

---

## MCPs requeridos

Antes de empezar, verificar que estos MCPs estén configurados en Claude Code (Mac):

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["github-mcp"]
    },
    "context7": {
      "command": "npx",
      "args": ["@upstash/context7-mcp"]
    },
    "flutter": {
      "command": "dart",
      "args": ["mcp-server"]
    },
    "supabase": {
      "type": "url",
      "url": "https://mcp.supabase.com/mcp"
    }
  }
}
```

Para configurarlos: `/mcp` en Claude Code, o editar `~/.claude/settings.json`.

---

## Decisiones ya tomadas (NO rediscutir)

| Decisión | Valor |
|---|---|
| App name | Life OS |
| Package ID | `com.honeypotlabs.lifeos` |
| Repo | `honey-pot-labs/lifeos` |
| Stack | Flutter + Dart |
| DB local | **Drift** (no Isar — Isar está abandonado) |
| DB cloud | Supabase (proyecto `aeypyjfqcebjfxuazmnq`, org `honey-pot-labs`) |
| State mgmt | Riverpod |
| Auth | Sin auth por ahora — solo DB local, user_id hardcodeado o null |
| Plataformas MVP | Android + iOS + Web (scaffolding) |
| Overlay Android | `flutter_overlay_window` |
| Overlay iOS | Full-screen modal con `PopScope` (no true overlay, Apple no lo permite) |
| Alarmas Android | `android_alarm_manager_plus` |
| Alarmas iOS | `flutter_local_notifications` |
| Voz | `speech_to_text` |
| Overlay trigger | Opción C: aparece cuando el usuario desbloquea el teléfono después de la hora configurada |
| Distribución | APK sideload primero, Play Store compatible desde inicio |

---

## Comportamiento de features (ya validado con usuario)

### Morning Overlay (7:15am por defecto)
- Overlay cubre toda la pantalla, no se puede cerrar con back/home
- Campo de texto libre + botón micrófono (speech_to_text)
- **Mínimo 10 caracteres** para poder cerrar con "Done"
- Solo se guarda texto transcripto, nunca el audio

### Evening Overlay (9:00pm por defecto)
- Lista de hábitos con checkbox
- Hábitos obligatorios (mandatory) vs opcionales (optional)
- Sistema de snooze (3 intentos máximo):
  - Snooze 1: usuario elige hasta 30 min (botones: 5, 10, 15, 20, 30 min)
  - Snooze 2: 15 min fijo
  - Snooze 3: bloqueado, debe completar
- Botón "Estoy manejando":
  - Reprograma +2 horas
  - Si dice "sigo manejando" → se va (por hoy)
  - **Hard cutoff: medianoche (00:00) → fuerza el overlay sin importar qué**

### Punishment (hábitos obligatorios no completados)
- Streak 1 día → escribir frase 5 veces
- Streak 2 días → 10 veces
- Streak 3+ días → cantidad anterior × 2 (20, 40, 80...)
- Reset solo cuando TODOS los obligatorios se completan en un día
- Anti-paste: detectar cambios >5 chars en <100ms → limpiar campo + warning
- Frase: 5 opciones predefinidas en onboarding, editable después
- Mínimo 10 caracteres

### Hábitos
- Totalmente configurables desde el primer uso (no hay defaults hardcodeados)
- Usuario elige nombre, tipo (mandatory/optional) desde onboarding

---

## Schema de datos

### Drift (local SQLite) — con flags de sync

```dart
// daily_entries
id (int, autoincrement)
text (String)
date (DateTime)
createdAt (DateTime)
isDirty (bool, default true)
syncedAt (DateTime nullable)

// habits
id (int, autoincrement)
name (String)
type (String: 'mandatory' | 'optional')
isActive (bool, default true)
createdAt (DateTime)
isDirty (bool, default true)
syncedAt (DateTime nullable)

// habit_logs
id (int, autoincrement)
habitId (int, FK habits)
date (DateTime)
completed (bool)
createdAt (DateTime)
isDirty (bool, default true)
syncedAt (DateTime nullable)

// punishment_state
missedStreak (int, default 0)
lastCompletedDate (DateTime nullable)

// settings (key-value)
key (String, PK)
value (String)
```

### Supabase (mirror del Drift, mismo schema + user_id)
- Proyecto: `aeypyjfqcebjfxuazmnq`
- Todas las tablas tienen `user_id UUID` para multi-user futuro
- Sync: background job pushea registros con `is_dirty = true`
- Conflictos: last-write-wins (un solo usuario por ahora)

---

## Estructura de carpetas del proyecto Flutter

```
life_os/
├── lib/
│   ├── main.dart
│   ├── app.dart
│   ├── core/
│   │   ├── database/
│   │   │   ├── app_database.dart       (Drift DB setup)
│   │   │   ├── tables/                 (definición de tablas)
│   │   │   └── daos/                   (Data Access Objects)
│   │   ├── repositories/
│   │   │   ├── daily_entry_repository.dart
│   │   │   ├── habit_repository.dart
│   │   │   └── sync_repository.dart
│   │   └── services/
│   │       ├── alarm_service.dart
│   │       ├── overlay_service.dart
│   │       └── speech_service.dart
│   ├── features/
│   │   ├── onboarding/
│   │   ├── home/
│   │   ├── morning_overlay/
│   │   ├── evening_overlay/
│   │   └── settings/
│   └── shared/
│       ├── widgets/
│       └── theme/
├── android/
├── ios/
├── web/
├── pubspec.yaml
└── README.md
```

---

## Orden de implementación acordado

1. ✅ Repo GitHub creado (`honey-pot-labs/lifeos`)
2. ⏳ **PRÓXIMO:** `flutter create` el proyecto con el package correcto
3. Configurar `pubspec.yaml` con todas las dependencias
4. Crear estructura de carpetas
5. Supabase: crear tablas + RLS policies
6. Drift: esquemas + DAOs + repositories
7. Alarm service
8. Feature: Onboarding
9. Feature: Morning Overlay
10. Feature: Evening Overlay + Punishments + Snooze
11. Feature: Home Screen
12. Supabase sync en background
13. Settings screen

---

## Problema encontrado en Windows (ya resuelto en Mac)

Flutter estaba instalado en OneDrive (`C:\Users\juanc\OneDrive\Documents\flutter`) y OneDrive bloqueaba el cache al descargar paquetes. En Mac esto no aplica.

**En Mac:** verificar con `flutter doctor` antes de empezar. Flutter debe estar instalado fuera de iCloud Drive.

---

## Comando para crear el proyecto Flutter

```bash
cd /ruta/donde/clonaste/lifeos
flutter create --org com.honeypotlabs --project-name life_os --platforms android,ios,web --empty .
```

Nota: el `--empty` genera mínimo boilerplate. El `.` crea en el directorio actual (el repo ya clonado).

---

## Supabase info

- Proyecto: `honey-pot-labs's Project`
- Project ID: `aeypyjfqcebjfxuazmnq`
- Region: us-east-1
- Status: ACTIVE_HEALTHY
- Autenticar MCP Supabase con OAuth en `/mcp` antes de crear tablas

---

## Nota importante

El usuario quiere ir **paso a paso**. Propón un paso, ejecuta, muestra resultado, espera OK. No hay que desarrollar todo de una sola vez.
