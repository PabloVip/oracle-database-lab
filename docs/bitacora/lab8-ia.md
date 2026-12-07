He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E065

Los commits de este laboratorio los he hecho yo a mano desde mi terminal. La IA no ha hecho ningún commit.

## Entrada 1
- **Herramienta:** Claude Code (asistente en la terminal, modelo Claude Opus 5.5)
- **Prompt (literal, copiado tal cual):**
```text
en descargas tienes el pdf del lab8 de abd, vamos a hacerlo
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** ningún código nuevo: ejecutó las órdenes del kit en este orden
```bash
bash scripts/t8/instalar.sh
bash scripts/t8/caso.sh --preparar
bash scripts/t8/caso.sh C13   # y lo mismo con C01 C02 C03 C04 C09 C14 C05 C06 C12 C15 (las seis fases seguidas)
```
- **Dónde lo usé (parte, script o pregunta):** Partes A, B y C (los 11 casos ★) y el borrador de las respuestas de lab8-respuestas.md
- **Propósito (para qué lo necesitaba):** ejecutar las fases de cada caso en orden, sacar mis cifras de cada evidencia (SID, segundos, saldos, bloques de undo...) y tener un primer borrador de cada respuesta, que después he repasado con las evidencias
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** `instalar.sh` comprueba el contenedor, la base y mi código E065 y crea los alias. `caso.sh --preparar` crea el banco U8 (10 000 cuentas y 200 000 movimientos) y deja el undo en UNDOTBS1. `caso.sh Cnn` ejecuta las seis fases del caso (provocar, entender, diagnosticar, solucionar, validar y observar) y guarda cada salida con mi cabecera en docs/bitacora/lab8/evidencia/casos/.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/ (67 archivos, por ejemplo 20261207T093022Z_C01_diagnosticar.txt y 20261207T093306Z_C06_validar.txt)

## Entrada 2
- **Herramienta:** Claude Code
- **Prompt (literal, copiado tal cual):**
```text
en descargas tienes el pdf del lab8 de abd, vamos a hacerlo
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT s.sid, s.serial#, s.module, s.action, s.status, s.last_call_et AS seg_inactiva, s.event,
       SUBSTR(q.sql_text, 1, 62) AS prev_sql
FROM   v$session s LEFT JOIN v$sql q ON q.sql_id = s.prev_sql_id AND q.child_number = 0
WHERE  s.sid IN (SELECT lo.session_id FROM v$locked_object lo JOIN dba_objects o ON o.object_id = lo.object_id
                 WHERE o.owner = 'U8' AND o.object_name = 'PAGO_PENDIENTE');
SELECT s.sid, t.start_time, t.used_ublk, t.used_urec, t.status
FROM   v$transaction t JOIN v$session s ON s.taddr = t.addr WHERE s.module = 'INC-807';
-- y la línea añadida al principio de /tmp/t8/mantenimiento_807.sql:
ALTER SESSION SET ddl_lock_timeout = 60;
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-807
- **Propósito (para qué lo necesitaba):** saber si la sesión que tenía PAGO_PENDIENTE estaba trabajando o abandonada antes de cortarla, y que el script de mantenimiento espere en vez de fallar
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la primera consulta busca en V$LOCKED_OBJECT qué sesión tiene la tabla PAGO_PENDIENTE. De esa sesión saca de V$SESSION el estado (ACTIVE o INACTIVE), los segundos desde su última llamada (LAST_CALL_ET) y el evento, y con PREV_SQL_ID busca en V$SQL el texto de su última sentencia. La segunda une V$TRANSACTION con V$SESSION por TADDR y dice desde cuándo está abierta su transacción y cuánto undo lleva (USED_UBLK en bloques, USED_UREC en registros). El ALTER SESSION hace que el ALTER TABLE espere hasta 60 s a que la tabla quede libre en lugar de dar ORA-00054 al instante.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/herramientas/20261207T093640Z_INC-807_4_sesion_cobro.txt y 20261207T093736Z_INC-807_7_mantenimiento_arreglado.txt

## Entrada 3
- **Herramienta:** Claude Code
- **Prompt (literal, copiado tal cual):**
```text
en descargas tienes el pdf del lab8 de abd, vamos a hacerlo
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- como DBA, mientras la carga corre en otra sesión (MODULE = 'INC-805'):
DECLARE mx_b NUMBER := 0; mx_r NUMBER := 0; n NUMBER := 0;
BEGIN
  FOR i IN 1 .. 60 LOOP
    FOR t IN (SELECT t.used_ublk, t.used_urec FROM v$transaction t JOIN v$session s ON s.taddr = t.addr WHERE s.module = 'INC-805') LOOP
      n := n + 1; mx_b := GREATEST(mx_b, t.used_ublk); mx_r := GREATEST(mx_r, t.used_urec);
    END LOOP;
    DBMS_SESSION.SLEEP(0.1);
  END LOOP;
  DBMS_OUTPUT.PUT_LINE('máximo USED_UBLK antes de fallar: ' || mx_b || ' bloques · USED_UREC: ' || mx_r);
END;
/
-- como U8, después del arreglo, en la misma sesión que hace la carga y antes del ROLLBACK:
SELECT t.used_ublk, ROUND(t.used_ublk * 8192 / 1048576, 1) AS mb, t.used_urec
FROM   v$transaction t JOIN v$session s ON s.taddr = t.addr
WHERE  s.sid = SYS_CONTEXT('USERENV', 'SID');
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-805 (paso F.2 del PB-8)
- **Propósito (para qué lo necesitaba):** medir cuánto undo necesitaba la carga. Con el undo de 10 MB falla en 1,13 s, así que no daba tiempo a lanzar `t8 transacciones` a mano mientras corría
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el bloque PL/SQL mira V$TRANSACTION 60 veces, cada 0,1 s, durante unos 6 s, y se queda con el máximo de USED_UBLK (bloques de undo) y USED_UREC (registros de undo) de la sesión de la carga. Así veo hasta dónde llegó antes del ORA-30036: 938 bloques. La consulta final la ejecuta la propia sesión de la carga cuando ya ha hecho las 200000 filas. Busca su transacción con su SID (SYS_CONTEXT) y pasa los bloques a MB multiplicando por 8192 bytes: 3923 bloques, 30,6 MB.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/herramientas/20261207T093822Z_INC-805_3_carga_y_used_ublk.txt y 20261207T093905Z_INC-805_5_carga_completa.txt

## Entrada 4
- **Herramienta:** Claude Code
- **Prompt (literal, copiado tal cual):**
```text
en descargas tienes el pdf del lab8 de abd, vamos a hacerlo
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# ev.sh ORIGEN comando...  · ejecuta el comando y guarda su salida en evidencia/herramientas con la cabecera del kit
origen="$1"; shift
tmp=$(mktemp); "$@" > "$tmp" 2>&1
bd=$(... SELECT 'hora=' || TO_CHAR(SYS_EXTRACT_UTC(SYSTIMESTAMP), ...) || ' contenedor=' || i.host_name || ' dbid=' || d.dbid
       || ' arranque=' || TO_CHAR(i.startup_time, ...) || ' scn=' || d.current_scn FROM v$instance i, v$database d; ...)
dest="docs/bitacora/lab8/evidencia/herramientas/$(date -u +%Y%m%dT%H%M%SZ)_${origen}.txt"
{ echo "== EVIDENCIA alumno=$ESTUDIANTE ${bd%% *} origen=t8/$origen"; echo "== EVIDENCIA ${bd#* }"; cat "$tmp"; } > "$dest"
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, para guardar como evidencia las salidas de `t8 locks`, `t8 bloqueos`, `t8 undo`, `t8 alert`, `t8 matar` y las consultas de las entradas 2 y 3
- **Propósito (para qué lo necesitaba):** `t8` solo muestra la salida por pantalla y no guarda evidencia. Quería que los pasos del PB-8 de mis incidentes quedaran en el repositorio con mi cabecera
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** ejecuta la orden que le paso y guarda su salida en un temporal. Después pregunta a mi base la hora UTC, el contenedor (HOST_NAME), el DBID, la hora de arranque y el SCN actual, igual que hace `cabecera()` en scripts/t8/caso.sh. Por último escribe el archivo en evidencia/herramientas con las dos líneas «== EVIDENCIA» delante. La cabecera sale de la base en el momento de ejecutar: no la escribo a mano.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/herramientas/ (14 archivos, por ejemplo 20261207T093629Z_INC-807_2_t8_locks.txt)
