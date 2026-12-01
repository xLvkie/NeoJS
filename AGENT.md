# AGENT.md — Guía Ejecutiva y Operativa para Agentes de IA (NeoJS)

## 1. Qué es NeoJS y Stack Tecnológico
**NeoJS** es un compilador *source-to-source* y automatizador *End-to-End* para crear mods de **Minecraft NeoForge 1.21.1** a partir de un DSL declarativo en archivos `.txt`.

* **Stack actual:** `Python 3`, `ANTLR 4.13.2` (`antlr-4.13.2-complete.jar`), `Java 21`, plantilla **NeoForge MDK 1.21.1** y **Gradle** (`./gradlew build`).
* **Estado del proyecto:** El pipeline completo **`.txt` $\rightarrow$ `.jar`** (Hito 1, Hito 2 y núcleo del Hito 3) está **100% operativo y probado en juego** (ítems, armas, recetas, modificaciones a mobs vanilla y entidades personalizadas con atributos y renderizadores cliente).
* **Por qué no usa LLVM:** El runtime destino es la **JVM** bajo NeoForge 1.21.1, por lo que `CodeGenVisitor` transpila a Java 21 + JSON *Data-Driven* y `builder.py` delega la compilación a bytecode y empaquetado `.jar` en Gradle.

---

## 2. Mapa Rápido de Archivos y Responsabilidades.

| Ruta | Rol principal |
|---|---|
| `NeoJS.g4` | Gramática léxica y sintáctica ANTLR4 (5 bloques: `item`, `weapon`, `recipe`, `mob`, `modify`). |
| `gen/` | Lexer, parser y visitor Python autogenerados desde `NeoJS.g4`. |
| `semantic/semantic_visitor.py` | Analizador semántico (`SemanticVisitor`): 4 tablas de símbolos (`items_declarados`, `weapons_declaradas`, `recipes_declaradas`, `mobs_declarados`), `modificaciones` y **10 reglas** con segunda fase para recetas (`_validar_referencias_recetas`). |
| `codegen/code_gen_visitor.py` | Transpilador (`CodeGenVisitor(mod_id, base_package)`): genera `.java` (`items/`, `weapons/`, `mobs/`, `events/VanillaOverridesHandler.java`, `NeoJSMod.java` con `ModBusEvents` + `ClientModEvents`) y `.json` (`models/item/`, `lang/`, `data/<mod_id>/recipe/`). Aísla cada salida en `emitir()`. |
| `builder.py` | Puente desacoplado con el MDK: `leer_propiedades_mdk`, `limpiar_mdk`, `copiar_fuentes_a_mdk`, `ejecutar_gradle_y_extraer_jar`, `desplegar_a_mdk`, `compilar_jar_mdk` y fachada `construir_mod`. |
| `main.py` | Orquestador CLI (`argparse`: `compile`, `deploy`, `list`) y asistente interactivo de 2 pasos. |
| `tests/` | Suite de pruebas: `tests/correct/` (`correct1..10.txt`, `general_mod.txt`) y `tests/errors/` (`error1..10.txt`). |
| `salida_neoforge/` | Salidas intermedias aisladas por script (`salida_neoforge/<nombre_script>/`). |
| `dist/` | Artefactos `.jar` finales compilados por Gradle (ej. `dist/<mod_id>-<mod_version>.jar`). |

---

## 3. Reglas de Oro para el Agente

1. **Cero hardcodeo (`mod_id` y `base_package`):** Nunca escribas nombres de mod o paquetes fijos en `codegen/code_gen_visitor.py`, `builder.py` o `main.py`. Siempre deben leerse dinámicamente desde `<mdk_path>/gradle.properties` vía `builder.leer_propiedades_mdk()` e inyectarse en `CodeGenVisitor(mod_id, base_package)`.
2. **Regenerar `gen/` tras tocar `NeoJS.g4`:** Si modificas la gramática, regenera el parser inmediatamente con:
   ```bash
   java -jar antlr-4.13.2-complete.jar -Dlanguage=Python3 -visitor NeoJS.g4 -o gen
   ```
3. **Preservar `META-INF/neoforge.mods.toml`:** Al limpiar el MDK (`limpiar_mdk`), se elimina `src/main/java/` (para evitar clases `@Mod` duplicadas) y únicamente `assets/` y `data/` dentro de `src/main/resources/`, manteniendo intacto `META-INF/neoforge.mods.toml`.
4. **Respetar las capas del compilador:** No modifiques `NeoJS.g4`, `gen/*` ni las 10 reglas de `semantic/semantic_visitor.py` salvo cuando la tarea solicite explícitamente nuevas construcciones o atributos en el DSL.
5. **Regla permanente de sincronización documental:** En **toda iteración futura** debes mantener `AGENT.md` y `ARCHITECTURE.md` completamente actualizados y coherentes con el código real antes de dar por terminada la tarea.

---

## 4. Comandos CLI Disponibles (`main.py`)

```bash
# Compilar un script hacia salida_neoforge/<nombre_script>/ (asistente interactivo de 2 pasos)
python main.py <ruta_script.txt> [--mdk RUTA]
python main.py compile <ruta_script.txt> [--mdk RUTA]

# Compilar sin preguntas: solo generar salida local / o desplegar + generar .jar automáticamente
python main.py <ruta_script.txt> --no-deploy
python main.py <ruta_script.txt> --yes

# Desplegar una compilación ya guardada al MDK (y opcionalmente compilar con Gradle)
python main.py deploy salida_neoforge/<nombre_script> [--mdk RUTA] [--build] [--yes]

# Listar compilaciones disponibles en salida_neoforge/
python main.py list
```

---

## 5. Referencia Técnica y Hoja de Ruta

Consulta [`ARCHITECTURE.md`](ARCHITECTURE.md) para revisar la **BNF formal**, el desglose completo de tokens, las 10 validaciones semánticas, el detalle de `CodeGenVisitor` / `builder.py` / `tests/` y la guía paso a paso de extensibilidad.

**Hoja de Ruta Oficial (Fases Futuras — aún no implementadas):**
1. **Fase 1 (Próxima):** Texturas personalizadas (`.png`) y escalado visual (`scale` + `PoseStack`) sobre modelos base de entidades en el cliente (`ClientModEvents`).
2. **Fase 2:** Sonidos personalizados (`sounds.json`) y generación natural de mobs en biomas (`neoforge/biome_modifier` con `add_spawns`).
3. **Fase 3:** Integración de **GeckoLib** como dependencia en `build.gradle` del MDK para soportar geometrías 3D personalizadas (`.geo.json`) y animaciones (`.animation.json`) de criaturas complejas.
4. **Fase 4:** Generación de mundo y minerales (`ore` / `worldgen`: `configured_feature`, `placed_feature` y `biome_modifier` de `add_features`).
5. **Fase 5:** Tablas de botín (`loot` / `loot_table` en JSON) y efectos de estado avanzados.
