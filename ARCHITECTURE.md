# Arquitectura y Guía Técnica Integral de NeoJS

> **Fuente única de verdad técnica** del proyecto **NeoJS** (compilador DSL declarativo y automatizador *End-to-End* para mods de **Minecraft NeoForge 1.21.1** sobre **Java 21**). Toda descripción en este documento refleja el estado verificado del código fuente actual en el repositorio.

---

## 1. Naturaleza del Compilador y Justificación de Arquitectura

### 1.1. Lenguaje Origen $\rightarrow$ Lenguaje Objetivo
* **Lenguaje Origen:** **NeoJS**, un Lenguaje de Dominio Específico (DSL) declarativo escrito en archivos de texto (`.txt`) orientado a describir contenido de Minecraft (`item`, `weapon`, `recipe`, `mob`, `modify`) mediante bloques clave-valor con tipado estático validado.
* **Lenguaje Objetivo:** **Java 21** (usando la API oficial de **Minecraft NeoForge 1.21.1**) combinado con archivos **JSON *Data-Driven*** de recursos y datos propios de Minecraft 1.21.

### 1.2. Por qué NeoJS no utiliza LLVM (Transpilación *Source-to-Source*)
NeoJS **no utiliza LLVM IR** ni compila a código objeto nativo de máquina (`x86_64` / `aarch64`), debido a que su entorno de ejecución destino no es el sistema operativo directo sino la **Máquina Virtual de Java (JVM)** bajo el cargador de mods **NeoForge 1.21.1**.

Para integrarse con los registros diferidos, anotaciones, jerarquías de clases de Minecraft y el sistema *Data-Driven* de Mojang, el compilador adopta un enfoque de **transpilación fuente a fuente (*source-to-source*)**:
1. El backend (`CodeGenVisitor`) traduce el Árbol Sintáctico Abstracto (AST) validado a código fuente **Java 21** y manifiestos **JSON**.
2. Un puente propio en Python (`builder.py`) inyecta la salida transpilada en la plantilla oficial MDK de Gradle y delega en el compilador `javac` / Gradle (`./gradlew build`) la generación del bytecode JVM (`.class`) y su empaquetado final en un archivo `.jar`.

### 1.3. Flujo Completo *End-to-End* (`.txt` $\rightarrow$ `.jar`)

```mermaid
flowchart TD
    A["Script NeoJS (.txt)"] --> B["1. Frontend ANTLR4<br/>(NeoJSLexer + NeoJSParser)"]
    B --> C["2. Middle-end Semántico<br/>(SemanticVisitor: 10 reglas)"]
    D["Plantilla MDK NeoForge<br/>(gradle.properties)"] --> E["3. Inyección Dinámica<br/>(builder.leer_propiedades_mdk)"]
    C --> F["4. Backend Transpilador<br/>(CodeGenVisitor)"]
    E --> F
    F --> G["salida_neoforge/&lt;nombre_script&gt;/<br/>(.java + resources JSON)"]
    G --> H{"5. Orquestador CLI / Asistente<br/>(main.py: compile, deploy, --yes, --no-deploy)"}
    H -- "Paso 1: desplegar_a_mdk" --> I["MDK NeoForge / IntelliJ<br/>(src/main/java + src/main/resources)"]
    I -- "Paso 2: compilar_jar_mdk<br/>(./gradlew build)" --> J["dist/&lt;mod_id&gt;-&lt;mod_version&gt;.jar"]
```

### 1.4. Estructura Real del Repositorio

```text
NeoJS/
├── NeoJS.g4                     # Gramática ANTLR4 (reglas de parser y lexer)
├── antlr-4.13.2-complete.jar    # Jar de ANTLR 4.13.2 para regenerar gen/
├── main.py                      # Orquestador CLI (compile, deploy, list) y asistente interactivo
├── builder.py                   # Puente desacoplado con el MDK de NeoForge y Gradle
├── gen/                         # Artefactos Python generados por ANTLR 4.13.2
│   ├── NeoJSLexer.py
│   ├── NeoJSParser.py
│   ├── NeoJSVisitor.py
│   ├── NeoJSLexer.tokens / NeoJS.tokens
│   └── NeoJSLexer.interp / NeoJS.interp
├── semantic/
│   └── semantic_visitor.py      # Analizador semántico (tablas de símbolos y 10 reglas)
├── codegen/
│   └── code_gen_visitor.py      # Transpilador Java 21 + JSON para NeoForge 1.21.1
├── tests/
│   ├── correct/                 # correct1..10.txt y general_mod.txt
│   └── errors/                  # error1..10.txt (1 por cada regla semántica)
├── salida_neoforge/             # Salidas intermedias aisladas: <nombre_script>/
├── dist/                        # Entrega final de los .jar compilados (ej. bookiemod-1.0.0.jar)
├── AGENT.md                     # Guía ejecutiva y operativa para agentes de IA
└── ARCHITECTURE.md              # Este documento (fuente de verdad técnica)
```

---

## 2. Frontend: Reglas Léxicas y Gramática Libre de Contexto (`NeoJS.g4` y `gen/`)

El frontend está generado con **ANTLR 4.13.2** en modo Visitor (`-Dlanguage=Python3 -visitor`) a partir de `NeoJS.g4`.

### 2.1. Especificación Léxica (17 Tokens)

| Categoría | Token | Expresión / Literal en `NeoJS.g4` | Descripción |
|---|---|---|---|
| Palabra clave | `TK_ITEM` | `'item'` | Declara un ítem base. |
| Palabra clave | `TK_WEAPON` | `'weapon'` | Declara un arma cuerpo a cuerpo (`SwordItem`). |
| Palabra clave | `TK_RECIPE` | `'recipe'` | Declara una receta de crafteo. |
| Palabra clave | `TK_MOB` | `'mob'` | Declara una entidad personalizada. |
| Palabra clave | `TK_MODIFY` | `'modify'` | Declara sobrescritura de entidad o ítem vanilla. |
| Booleano | `TRUE` | `'true'` | Literal booleano verdadero. |
| Booleano | `FALSE` | `'false'` | Literal booleano falso. |
| Delimitador | `LBRACE` | `'{'` | Apertura de bloque de atributos. |
| Delimitador | `RBRACE` | `'}'` | Cierre de bloque de atributos. |
| Delimitador | `SEMI` | `';'` | Fin de sentencia de atributo. |
| Delimitador | `COLON` | `':'` | Separador clave-valor en atributos. |
| Literal | `PERCENTAGE` | `[0-9]+ ('.' [0-9]+)? '%'` | Porcentaje numérico (ej. `25%`, `12.5%`). |
| Literal | `NUMBER` | `'-'? [0-9]+ ('.' [0-9]+)?` | Entero o decimal con signo negativo opcional. |
| Literal | `STRING` | `'"' ~["\r\n]* '"'` | Cadena de texto en una sola línea. |
| Identificador | `ID` | `[a-zA-Z_] [a-zA-Z_0-9]* (':' [a-zA-Z_] [a-zA-Z_0-9]*)*` | Identificador simple o con namespace (`minecraft:zombie`). |
| Ignorado | `COMMENT` | `'//' ~[\r\n]* -> skip` | Comentario de una línea descartado por el lexer. |
| Ignorado | `WS` | `[ \t\r\n]+ -> skip` | Espacios en blanco y saltos de línea descartados. |

### 2.2. Reglas Sintácticas en `NeoJS.g4` (Formato ANTLR4)

```antlr
program : declaration* EOF ;

declaration
    : itemDecl
    | weaponDecl
    | recipeDecl
    | mobDecl
    | modifyDecl
    ;

itemDecl   : TK_ITEM ID LBRACE attrList RBRACE ;
weaponDecl : TK_WEAPON ID LBRACE attrList RBRACE ;
recipeDecl : TK_RECIPE ID LBRACE attrList RBRACE ;
mobDecl    : TK_MOB ID LBRACE attrList RBRACE ;
modifyDecl : TK_MODIFY (TK_ITEM | TK_MOB) ID LBRACE attrList RBRACE ;

attrList   : (attr SEMI)+ ;
attr       : ID COLON value ;

value
    : NUMBER
    | STRING
    | PERCENTAGE
    | TRUE
    | FALSE
    | ID
    ;
```

**Regeneración de `gen/`** (cuando se modifique `NeoJS.g4`):
```bash
java -jar antlr-4.13.2-complete.jar -Dlanguage=Python3 -visitor NeoJS.g4 -o gen
```

### 2.3. Gramática Libre de Contexto (GLC) en Notación BNF Formal Pura

Para su uso en especificación formal, la gramática equivalente de `NeoJS.g4` expresada sin operadores EBNF (`*`, `+`, agrupaciones) mediante recursividad y $\varepsilon$ se define como $G = (V_N, V_T, S, P)$:

* **Símbolo inicial:** $S = \langle \text{program} \rangle$
* **Símbolos no terminales ($V_N$):**
  $$V_N = \{ \langle \text{program} \rangle, \langle \text{declList} \rangle, \langle \text{declaration} \rangle, \langle \text{itemDecl} \rangle, \langle \text{weaponDecl} \rangle, \langle \text{recipeDecl} \rangle, \langle \text{mobDecl} \rangle, \langle \text{modifyDecl} \rangle, \langle \text{modifyTarget} \rangle, \langle \text{attrList} \rangle, \langle \text{attrListTail} \rangle, \langle \text{attr} \rangle, \langle \text{value} \rangle \}$$
* **Símbolos terminales ($V_T$):**
  $$V_T = \{ \text{TK\_ITEM}, \text{TK\_WEAPON}, \text{TK\_RECIPE}, \text{TK\_MOB}, \text{TK\_MODIFY}, \text{TRUE}, \text{FALSE}, \text{LBRACE}, \text{RBRACE}, \text{SEMI}, \text{COLON}, \text{PERCENTAGE}, \text{NUMBER}, \text{STRING}, \text{ID}, \text{EOF} \}$$
* **Producciones ($P$):**

```bnf
<program>      ::= <declList> EOF
<declList>     ::= <declaration> <declList> | ε
<declaration>  ::= <itemDecl>
                 | <weaponDecl>
                 | <recipeDecl>
                 | <mobDecl>
                 | <modifyDecl>

<itemDecl>     ::= TK_ITEM ID LBRACE <attrList> RBRACE
<weaponDecl>   ::= TK_WEAPON ID LBRACE <attrList> RBRACE
<recipeDecl>   ::= TK_RECIPE ID LBRACE <attrList> RBRACE
<mobDecl>      ::= TK_MOB ID LBRACE <attrList> RBRACE
<modifyDecl>   ::= TK_MODIFY <modifyTarget> ID LBRACE <attrList> RBRACE
<modifyTarget> ::= TK_ITEM | TK_MOB

<attrList>     ::= <attr> SEMI <attrListTail>
<attrListTail> ::= <attr> SEMI <attrListTail> | ε
<attr>         ::= ID COLON <value>

<value>        ::= NUMBER
                 | STRING
                 | PERCENTAGE
                 | TRUE
                 | FALSE
                 | ID
```

---

## 3. Middle-end: Analizador Semántico (`semantic/semantic_visitor.py`)

Implementa `SemanticVisitor(NeoJSVisitor)`, encargado de validar reglas de dominio antes de generar código. Acumula todos los mensajes diagnósticos en `self.errores` con el número de línea exacto (`[Línea N]`) para reportar múltiples fallos en una sola pasada.

### 3.1. Tablas de Símbolos y Estructuras de Control

* **4 Tablas de Símbolos (diccionarios):**
  * `self.items_declarados`: `{nombre_id: attrs}`
  * `self.weapons_declaradas`: `{nombre_id: attrs}`
  * `self.recipes_declaradas`: `{nombre_id: {"linea": linea, "attrs": attrs}}`
  * `self.mobs_declarados`: `{nombre_id: attrs}`
* **Lista de modificaciones vanilla:** `self.modificaciones` (`{"kind": "mob"|"item", "target": target_id, "attributes": attrs}`).
* **Diccionario de tipado (`self.reglas_tipos`, 22 atributos):**
  * `STRING`: `name`, `asset_path`, `rarity`, `effect`, `ingredients`, `behavior`
  * `ID`: `base_item`, `result`, `base_model`
  * `NUMBER`: `stack_size`, `damage`, `durability`, `attack_speed`, `amount`, `hp`, `defense`, `armor`, `hitbox_w`, `hitbox_h`, `scale`
  * `BOOLEAN`: `fire_immune`
  * `PERCENTAGE`: `crit_chance`
* **Matriz contextual (`self.atributos_por_contexto`, 6 contextos):**
  * `item`: `{"name", "base_item", "asset_path", "rarity", "stack_size", "fire_immune"}`
  * `weapon`: `{"name", "base_item", "asset_path", "rarity", "damage", "durability", "attack_speed", "effect", "fire_immune", "crit_chance"}`
  * `recipe`: `{"result", "amount", "ingredients"}`
  * `mob`: `{"name", "base_model", "asset_path", "behavior", "hp", "damage", "defense", "armor", "hitbox_w", "hitbox_h", "scale", "effect"}`
  * `modify_mob`: `{"hp", "damage", "defense", "armor", "scale"}`
  * `modify_item`: `{"damage", "durability", "attack_speed", "crit_chance", "stack_size", "fire_immune"}`
* **Dominios cerrados:**
  * `self.rarities_validas = {"common", "uncommon", "rare", "epic"}`
  * `self.behaviors_validos = {"aggressive", "passive", "neutral"}`

### 3.2. Las 10 Validaciones Semánticas y Ejecución en Dos Fases

En `visitProgram`, `SemanticVisitor` recorre primero todas las declaraciones (`self.visit(decl)`) poblando las tablas de símbolos y ejecutando las reglas 1–7, 9 y 10. Al terminar ese recorrido, ejecuta una **segunda fase** (`self._validar_referencias_recetas()`) para validar la regla 8 independientemente del orden en que se hayan escrito las recetas respecto a los ítems o armas.

| # | Regla Semántica | Dónde se valida | Criterio exacto en el código |
|---|---|---|---|
| **1** | Identificador Duplicado | `visitItemDecl`, `visitWeaponDecl`, `visitRecipeDecl`, `visitMobDecl` | `item` y `weapon` comparten espacio de colisión (`items_declarados` \| `weapons_declaradas`); `recipe` y `mob` validan unicidad en su propia tabla. |
| **2** | Tipo Incompatible | `_procesar_atributos` | Compara el tipo inferido en `visitValue` contra `self.reglas_tipos[nombre_attr]`. |
| **3** | Atributo No Reconocido o Fuera de Contexto | `_procesar_atributos` | Verifica primero que `nombre_attr` exista en `self.reglas_tipos` y luego que pertenezca a `self.atributos_por_contexto[contexto]`. |
| **4** | Propiedad Duplicada | `_procesar_atributos` | Rechaza un `nombre_attr` si ya se encuentra en el diccionario `atributos` del bloque actual. |
| **5** | Enumeración Inválida | `_validar_dominios_comunes` | Exige que `rarity.lower()` $\in$ `rarities_validas` y `behavior.lower()` $\in$ `behaviors_validos`. |
| **6** | Rango Numérico o Porcentaje Inválido | `_validar_dominios_comunes` | `stack_size` entero en $[1, 64]$; `hp`, `durability`, `hitbox_w`, `hitbox_h`, `scale`, `amount` $> 0$; `damage`, `defense`, `armor` $\ge 0$; `crit_chance` en $[0\%, 100\%]$. |
| **7** | Atributo Obligatorio Faltante | `visitWeaponDecl`, `visitRecipeDecl` | `weapon` requiere obligatoriamente `damage`; `recipe` requiere obligatoriamente `result` e `ingredients`. |
| **8** | Referencia No Declarada en Receta | `_validar_referencias_recetas` *(Fase 2)* | Si `result` o cualquier token de `ingredients` (separados por `+`) no contiene `:`, exige que exista en `items_declarados \| weapons_declaradas`. |
| **9** | Namespace Faltante | `visitModifyDecl`, `_validar_dominios_comunes` | Exige `:` en el `ID` objetivo de `modify`, y en `base_item` y `base_model` (ej. `minecraft:diamond`). |
| **10** | Inconsistencia de Comportamiento | `visitMobDecl` | Rechaza cualquier `mob` con `behavior == "passive"` que declare `damage > 0`. |

---

## 4. Backend: Funcionamiento Interno de `CodeGenVisitor` (`codegen/code_gen_visitor.py`)

### 4.1. Inyección de Dependencias (Cero Hardcodeo)
`CodeGenVisitor(NeoJSVisitor)` exige en su constructor:
```python
def __init__(self, mod_id: str, base_package: str):
    if not mod_id or not base_package:
        raise ValueError("Se requieren 'mod_id' y 'base_package' (leídos desde gradle.properties del MDK).")
```
* **Sin valores hardcodeados:** Ni `CodeGenVisitor` ni los métodos de generación contienen identificadores fijos de un mod particular; `main.py` inyecta siempre el `mod_id` y el `mod_group_id` leídos dinámicamente desde `<mdk_path>/gradle.properties`.

### 4.2. Rol Dual de los Artefactos Generados en NeoForge 1.21.1

#### A. Archivos `.java` (Lógica, Jerarquía de Clases y Registros en `src/main/java/<base_package>/`)
1. **`items/<Nombre>Item.java`** (`package <base_package>.items`):
   * Hereda de `net.minecraft.world.item.Item`. Configura `stacksTo(...)`, `rarity(Rarity.<RARITY>)` y `.fireResistant()` cuando `fire_immune` es verdadero.
2. **`weapons/<Nombre>Weapon.java`** (`package <base_package>.weapons`):
   * Hereda de `net.minecraft.world.item.SwordItem`. Define un `Tier` propio con `SimpleTier`, configura los atributos de ataque mediante `SwordItem.createAttributes(...)` y sobrescribe `hurtEnemy(...)` para aplicar efectos de poción (`MobEffects.WITHER`, `MOVEMENT_SLOWDOWN`, `POISON` o `WEAKNESS`, 100 ticks, amplificador 1) según el string `effect`.
3. **`mobs/<Nombre>Entity.java`** (`package <base_package>.mobs`):
   * Si `behavior == "aggressive"`: hereda de `Zombie`, pertenece a `MobCategory.MONSTER` y parte de `Zombie.createAttributes()`.
   * Si `behavior != "aggressive"` (`passive` o `neutral`): hereda de `WanderingTrader`, pertenece a `MobCategory.CREATURE`, importa `net.minecraft.world.entity.Mob` y parte de `Mob.createMobAttributes()` (en Minecraft 1.21.1 `WanderingTrader` no define `createAttributes()` propio).
   * Añade `Attributes.MAX_HEALTH`, `Attributes.ATTACK_DAMAGE` y `Attributes.ARMOR`, y declara constantes `HITBOX_WIDTH`, `HITBOX_HEIGHT`, `VISUAL_SCALE`, `DEFAULT_VANILLA_SKIN` y `CUSTOM_SKIN_TEXTURE`.
4. **`events/VanillaOverridesHandler.java`** (`package <base_package>.events`):
   * Clase anotada con `@EventBusSubscriber(modid = NeoJSMod.MOD_ID)` escuchando `EntityJoinLevelEvent`. En el lado servidor (`!event.getLevel().isClientSide()`), evalúa el `ResourceLocation` de cada `LivingEntity` y aplica las modificaciones de `self.mod_mobs` (`MAX_HEALTH` + `setHealth`, `ATTACK_DAMAGE` y `ARMOR`).
   * *Nota de implementación actual:* `visitModifyDecl` también recolecta bloques `modify item` en `self.mod_items`, aunque la lógica generada en `VanillaOverridesHandler.java` aplica actualmente únicamente `self.mod_mobs`.
5. **`NeoJSMod.java`** (`package <base_package>`):
   * Clase principal anotada con `@Mod(NeoJSMod.MOD_ID)` con `MOD_ID = "{self.mod_id}"`.
   * Define tres registros diferidos: `ITEMS` (`DeferredRegister.Items`), `ENTITY_TYPES` (`DeferredRegister<EntityType<?>>`) y `CREATIVE_TABS` (`DeferredRegister<CreativeModeTab>`), registrando además la pestaña creativa `NEOJS_TAB` y los huevos generadores `DeferredSpawnEggItem`.
   * Incluye las **3 piezas obligatorias de NeoForge 1.21.1 por cada mob**:
     1. Registro del `EntityType` en `ENTITY_TYPES`.
     2. Suscriptor **`ModBusEvents`** (`@EventBusSubscriber(modid = NeoJSMod.MOD_ID, bus = EventBusSubscriber.Bus.MOD)`) escuchando `EntityAttributeCreationEvent` (`event.put(...)`).
     3. Suscriptor cliente **`ClientModEvents`** (`@EventBusSubscriber(modid = NeoJSMod.MOD_ID, bus = EventBusSubscriber.Bus.MOD, value = Dist.CLIENT)`) escuchando `EntityRenderersEvent.RegisterRenderers`, vinculando mobs agresivos a `ZombieRenderer::new` y pasivos/neutrales a `WanderingTraderRenderer::new` (evitando crashes por renderer nulo en el cliente).

#### B. Archivos `.json` (Datos y Apariencia *Data-Driven* en `src/main/resources/`)
Minecraft 1.21.1 desacopla la lógica Java de la apariencia visual, textos y crafteos mediante archivos JSON:
1. **Modelos de ítems y armas** (`resources/assets/<mod_id>/models/item/<short_id>.json`): usan `minecraft:item/generated` (ítems) o `minecraft:item/handheld` (armas) y referencian la textura base `minecraft:item/<tex_name>` derivada de `base_item`.
2. **Modelos de huevos generadores** (`resources/assets/<mod_id>/models/item/<short_id>_spawn_egg.json`): usan `{"parent": "minecraft:item/template_spawn_egg"}`.
3. **Traducciones** (`resources/assets/<mod_id>/lang/en_us.json` y `es_es.json`): mapean `itemGroup.<mod_id>.neojs_tab`, `item.<mod_id>.<short_id>`, `entity.<mod_id>.<short_id>` y `item.<mod_id>.<short_id>_spawn_egg`.
4. **Recetas de crafteo** (`resources/data/<mod_id>/recipe/<short_id>.json`): formato `minecraft:crafting_shaped` de 1.21 (carpeta singular `recipe/` y campo `"result": {"id": ..., "count": ...}`), patrón `["M", "M", "S"]` y claves `"M"` y `"S"` extraídas de `ingredients`.

### 4.3. Emisión Aislada por Script (`emitir`)
El método `emitir(self, carpeta_salida="salida_neoforge")` elimina y recrea **únicamente** la carpeta indicada (`shutil.rmtree(carpeta_salida)` + `os.makedirs(carpeta_salida, exist_ok=True)`). Al recibir `salida_neoforge/<nombre_script>` desde `main.py`, cada compilación queda aislada sin borrar ni sobrescribir las salidas previas de otros scripts.

---

## 5. Puente de Integración con el MDK de NeoForge y Gradle (`builder.py`)

El módulo `builder.py` conecta la salida transpilada de NeoJS con una plantilla real del MDK de NeoForge 1.21.1 (`DEFAULT_MDK_PATH = "/home/bookie/Proyectos/Neoforge-myMod-1.21.1"`).

### 5.1. Funciones del Módulo

| Función | Responsabilidad exacta |
|---|---|
| `leer_propiedades_mdk(mdk_path)` | Lee `<mdk_path>/gradle.properties`, ignora comentarios/líneas vacías y extrae las 3 claves obligatorias: `mod_id`, `mod_group_id` y `mod_version`. |
| `limpiar_mdk(mdk_path, base_package)` | Elimina `<mdk_path>/src/main/java/` (removiendo clases ejemplo de la plantilla para impedir anotaciones `@Mod` duplicadas) y recrea `src/main/java/<base_package>/`. En `src/main/resources/` elimina únicamente `assets/` y `data/`, **preservando intacto `META-INF/neoforge.mods.toml`**. |
| `copiar_fuentes_a_mdk(carpeta_salida, mdk_path, base_package)` | Copia `carpeta_salida/resources/` hacia `src/main/resources/` y los `.java`/subpaquetes (`items/`, `weapons/`, `mobs/`, `events/`, `NeoJSMod.java`) hacia `src/main/java/<base_package>/`. |
| `ejecutar_gradle_y_extraer_jar(mdk_path, mod_id, mod_version, dist_dir="dist")` | Aplica `os.chmod(..., 0o755)` a `gradlew`, ejecuta `subprocess.run(["./gradlew", "build"], cwd=mdk_path, check=True)`, localiza `<mod_id>-<mod_version>.jar` en `build/libs/` (descartando `-sources.jar` y `-dev.jar`) y lo copia a `dist/`. |
| `desplegar_a_mdk(carpeta_salida, mdk_path, props=None)` | Valida que `carpeta_salida` existe, obtiene `props` si faltan, ejecuta `limpiar_mdk` + `copiar_fuentes_a_mdk` y retorna `props`. Deja el MDK listo para abrirse o depurarse en IntelliJ (`runClient`). |
| `compilar_jar_mdk(mdk_path, dist_dir="dist", props=None)` | Obtiene `props` si faltan y ejecuta `ejecutar_gradle_y_extraer_jar`, retornando la ruta del `.jar` generado en `dist/`. |
| `construir_mod(carpeta_salida, mdk_path, dist_dir="dist", props=None)` | Fachada retrocompatible que invoca secuencialmente `desplegar_a_mdk` y `compilar_jar_mdk`. |

### 5.2. ¿Por qué se genera el archivo `.jar`?
Durante el desarrollo puede ejecutarse la tarea `runClient` directamente desde IntelliJ sobre el código inyectado en el MDK. Sin embargo, para jugar fuera del entorno de desarrollo, el mod debe distribuirse como un **archivo `.jar` compilado**:
* Encapsula el bytecode Java 21 (`.class`) compilado contra las librerías de Minecraft y NeoForge 1.21.1, junto con los recursos JSON (`assets/` y `data/`) y el descriptor obligatorio `META-INF/neoforge.mods.toml`.
* Constituye el artefacto binario estándar de la JVM/NeoForge listo para colocarse directamente en la carpeta `mods/` del cliente oficial de Minecraft o de launchers como CurseForge y Prism Launcher sin requerir IntelliJ ni el MDK.

---

## 6. Orquestador CLI y Flujo Interactivo (`main.py`)

`main.py` expone la interfaz de línea de comandos construida con `argparse` (`construir_parser()`, `main()`).

### 6.1. Comandos y Opciones Disponibles

```bash
# 1. Compilar script (modo por defecto o subcomando explícito 'compile')
python main.py <ruta_script.txt> [--mdk RUTA] [--yes | -y] [--no-deploy]
python main.py compile <ruta_script.txt> [--mdk RUTA] [--yes | -y] [--no-deploy]

# 2. Desplegar una compilación ya guardada hacia el MDK
python main.py deploy <ruta_carpeta> [--mdk RUTA] [--build] [--yes | -y]

# 3. Listar compilaciones aisladas disponibles en salida_neoforge/
python main.py list
```

* **Compatibilidad directa:** Si `argv[0]` no es `compile`, `deploy`, `list`, `-h` ni `--help`, `main()` antepone automáticamente `"compile"` para aceptar `python main.py <ruta_script.txt>` directamente.
* **`--mdk RUTA`:** Sobrescribe `DEFAULT_MDK_PATH` para apuntar a cualquier plantilla MDK NeoForge 1.21.1.
* **`-y` / `--yes`:** Omite las preguntas interactivas (en `compile` ejecuta despliegue + Gradle build; en `deploy` ejecuta Gradle build tras desplegar). Mutuamente excluyente con `--no-deploy` en `compile`.
* **`--no-deploy`:** Ejecuta análisis léxico/sintáctico/semántico y genera `salida_neoforge/<nombre_script>/`, terminando sin preguntar ni modificar el MDK.
* **`--build`:** En `deploy`, ejecuta `./gradlew build` automáticamente tras copiar al MDK.

### 6.2. Flujo del Asistente Interactivo de 2 Pasos
Cuando `compilar_archivo` corre sin `--no-deploy` ni `--yes`, primero transpila hacia `salida_neoforge/<stem>/` y luego ejecuta `preguntar_si_no()` (acepta `s`, `si`, `sí`, `y`, `yes`; Enter vacío equivale a **No**; maneja `KeyboardInterrupt` y `EOFError` cancelando sin traceback):
1. **Paso 1:** `¿Deseas mover y reemplazar esta lógica en el proyecto MDK de IntelliJ (<mdk_path>)? [s/N]: `
   * Si responde **Sí**, invoca `desplegar_a_mdk(...)`.
   * Si responde **No**, finaliza mostrando la ruta de `salida_neoforge/<stem>/` y el comando exacto `python main.py deploy salida_neoforge/<stem>`.
2. **Paso 2 (`_solicitar_y_compilar_jar`, solo si Paso 1 fue Sí):** `¿Deseas compilar el mod con Gradle ('./gradlew build') y extraer el .jar en 'dist/'? [s/N]: `
   * Si responde **Sí**, invoca `compilar_jar_mdk(...)` y entrega el `.jar` en `dist/`.
   * Si responde **No**, finaliza indicando que las fuentes ya están listas en IntelliJ para ejecutar `runClient`.

---

## 7. Suite de Pruebas y Validación (`tests/`)

### 7.1. Casos Válidos (`tests/correct/`)

| Archivo | Qué prueba exactamente |
|---|---|
| `correct1.txt` | Declaración `item` (`LingoteTitanio`: rareza `"epic"`, `stack_size: 64`, `fire_immune: true`, base `minecraft:diamond`). |
| `correct2.txt` | Declaración `item` (`CristalVacio`: rareza `"rare"`, `stack_size: 16`, `fire_immune: false`, base `minecraft:amethyst_shard`). |
| `correct3.txt` | Declaración `weapon` (`EspadaTitanio`: `damage: 48`, `durability: 2400`, `attack_speed: -2.0`, `effect: "wither_strike"`, `crit_chance: 25%`, `fire_immune: true`). |
| `correct4.txt` | Declaración `weapon` (`DagaVacio`: `damage: 32`, `durability: 1800`, `attack_speed: -1.2`, `effect: "poison_touch"`, `crit_chance: 45%`, `fire_immune: true`). |
| `correct5.txt` | Declaración `recipe` modular (`RecetaEspadaTitanio` con `EspadaTitanio`, `LingoteTitanio` y `minecraft:stick`; sus referencias locales se resuelven al integrarse en `general_mod.txt`). |
| `correct6.txt` | Declaración `recipe` modular (`RecetaDagaVacio` con `DagaVacio`, `CristalVacio` y `minecraft:blaze_rod`; sus referencias locales se resuelven al integrarse en `general_mod.txt`). |
| `correct7.txt` | Declaración `mob` agresivo (`ZombieMutante`: `behavior: "aggressive"`, `hitbox_w: 0.85`, `hitbox_h: 2.40`, `scale: 1.35`, `hp: 100`, `damage: 16`, `defense: 12`, `effect: "slowness"`). |
| `correct8.txt` | Declaración `mob` pacífico (`MercaderTitanio`: `behavior: "passive"`, `damage: 0`, `hp: 60`, `defense: 15`, base `minecraft:wandering_trader`). |
| `correct9.txt` | Declaración `modify mob` (`minecraft:zombie`: `hp: 50`, `damage: 10`, `armor: 6`). |
| `correct10.txt` | Declaración combinada `modify mob` (`minecraft:skeleton`) y `modify item` (`minecraft:iron_sword` con `damage: 14`, `durability: 650`, `crit_chance: 15%`). |
| `general_mod.txt` | Suite integral completa del mod: 4 `item` (`LingoteTitanio`, `CristalVacio`, `EscamaDragonCarmesi`, `EsenciaEterea`), 4 `weapon` (`EspadaTitanio`, `DagaVacio`, `MandobleCarmesi`, `SableEtereo`), 4 `recipe`, 4 `mob` (2 agresivos: `ZombieMutante`, `GuardiaAbisal`; 2 pasivos: `MercaderTitanio`, `EruditoEtereo`) y 6 `modify` (4 mobs + 2 ítems vanilla). |

### 7.2. Casos de Error Semántico (`tests/errors/`)

| Archivo | Regla disparada | Caso específico contenido en el script |
|---|---|---|
| `error1.txt` | **Error #1** (Identificador Duplicado) | Redeclara el `item LingoteTitanio` dos veces. |
| `error2.txt` | **Error #2** (Incompatibilidad de Tipos) | En `weapon EspadaRota`, asigna `damage: "cuarenta_y_ocho"` (`STRING` en lugar de `NUMBER`). |
| `error3.txt` | **Error #3** (Atributo No Reconocido / Fuera de Contexto) | En `item GemaSolar`, usa `hitbox_w: 0.8` (válido solo en `mob`) y `mana_cost: 50` (inexistente en NeoJS). |
| `error4.txt` | **Error #4** (Propiedad Duplicada) | En `mob GolemHierroOscuro`, declara `hp` dos veces (`100` y `250`). |
| `error5.txt` | **Error #5** (Enumeración Inválida) | En `mob DragonEtereo`, usa `behavior: "volador_hostil"` fuera de `{"aggressive", "passive", "neutral"}`. |
| `error6.txt` | **Error #6** (Rango Inválido) | En `item PolvoEstelar`, `stack_size: 999` (`> 64`); en `weapon DagaCaos`, `crit_chance: 175%` (`> 100%`). |
| `error7.txt` | **Error #7** (Atributo Obligatorio Faltante) | `weapon MartilloSinFilo` omite `damage`; `recipe RecetaIncompleta` omite `ingredients` (además de referenciar `LingoteTitanio` no declarado en ese archivo). |
| `error8.txt` | **Error #8** (Referencia No Declarada) | `recipe RecetaFantasma` referencia `result: EspadaInexistente` y `MineralFantasma` sin declarar. |
| `error9.txt` | **Error #9** (Namespace Faltante) | `modify mob zombie` omite el prefijo obligatorio con `:` (`minecraft:zombie`). |
| `error10.txt` | **Error #10** (Inconsistencia de Comportamiento) | `mob AldeanoPacifista` declara `behavior: "passive"` junto con `damage: 35` (`> 0`). |

---

## 8. Estado Actual (Hito 3), Hoja de Ruta y Guía de Extensibilidad

### 8.1. Estado Completado
* **Hito 1 (Frontend + Middle-end):** Gramática `NeoJS.g4`, generación de parser ANTLR 4.13.2 y las 10 reglas semánticas operativas.
* **Hito 2 (Backend Codegen):** Generación completa de clases Java 21 (`Item`, `SwordItem`, `Zombie`/`WanderingTrader`, `EntityJoinLevelEvent`, `NeoJSMod`) y recursos JSON 1.21 (`models/item`, `lang`, `recipe`).
* **Hito 3 (Puente End-to-End y CLI):**
  * Lectura dinámica de `gradle.properties` desde el MDK (`mod_id`, `mod_group_id`, `mod_version`), cero hardcodeo.
  * Aislamiento de compilaciones por script en `salida_neoforge/<nombre_script>/`.
  * Despliegue al MDK, registro de renderizadores cliente en `ClientModEvents` (`ZombieRenderer::new` / `WanderingTraderRenderer::new`) evitando crashes al spawnear mobs, compilación automática `./gradlew build` y entrega de `.jar` en `dist/`.
  * Asistente interactivo de 2 pasos y subcomandos CLI (`compile`, `deploy`, `list`).
  * Verificado en juego en Minecraft 1.21.1 (NeoForge) con ítems, armas, recetas, modificaciones a mobs vanilla y entidades personalizadas funcionando.

### 8.2. Hoja de Ruta Oficial (Fases Futuras Pendientes)
Las siguientes capacidades **aún no están implementadas** y constituyen la secuencia planificada de evolución:

1. **Fase 1 (Próxima):** Texturas personalizadas (`.png`) y escalado visual (`scale` + `PoseStack`) sobre modelos base de entidades en el cliente (`ClientModEvents`).
2. **Fase 2:** Sonidos personalizados (`sounds.json`) y generación natural de mobs en biomas (`neoforge/biome_modifier` con `add_spawns`).
3. **Fase 3:** Integración de **GeckoLib** como dependencia en `build.gradle` del MDK para soportar geometrías 3D personalizadas (`.geo.json`) y animaciones (`.animation.json`) de criaturas complejas.
4. **Fase 4:** Generación de mundo y minerales (`ore` / `worldgen`: `configured_feature`, `placed_feature` y `biome_modifier` de `add_features`).
5. **Fase 5:** Tablas de botín (`loot` / `loot_table` en JSON) y efectos de estado avanzados.

### 8.3. Regla Permanente de Sincronización Documental
En **toda iteración futura** sobre este repositorio es obligatorio mantener `AGENT.md` y `ARCHITECTURE.md` completamente sincronizados con el código real antes de finalizar cualquier tarea (actualizando tokens, reglas semánticas, plantillas generadas, funciones de `builder.py`, comandos CLI, pruebas y estado de la hoja de ruta).

### 8.4. Guía Rápida de Extensibilidad (4 Pasos)
Al añadir cualquier nueva característica al DSL de NeoJS:
1. **Gramática (`NeoJS.g4`) + Regenerar `gen/`:** Agregar el token (`TK_*`), la regla `*Decl` en `declaration` y regenerar con `java -jar antlr-4.13.2-complete.jar -Dlanguage=Python3 -visitor NeoJS.g4 -o gen`.
2. **Semántica (`semantic/semantic_visitor.py`):** Añadir la tabla de símbolos en `__init__`, registrar nuevos atributos en `reglas_tipos` y `atributos_por_contexto`, e implementar `visit<NuevaRegla>Decl` conservando la numeración de errores `#1`–`#10`.
3. **Generación de código (`codegen/code_gen_visitor.py`):** Implementar `visit<NuevaRegla>Decl`, parametrizar rutas Java/JSON usando `self.base_package` y `self.mod_id`, y registrar en `finalizar()` dentro de `NeoJSMod.java` (ej. `DeferredRegister.Blocks` para bloques `block`, `ArmorItem` + `ArmorMaterials` para armaduras `armor`, o copia de binarios `.png` en `emitir()` hacia `resources/assets/<mod_id>/textures/`).
4. **Puente MDK (`builder.py`):** Verificar que `limpiar_mdk` y `copiar_fuentes_a_mdk` limpien y copien las nuevas subcarpetas bajo `src/main/java/<base_package>/` y `src/main/resources/{assets,data}` preservando siempre `META-INF/neoforge.mods.toml`.
