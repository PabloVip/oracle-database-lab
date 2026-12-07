# Laboratorio 8 · Respuestas · E065

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

   Bloqueaba la sesión 225 (SERIAL# 20337, ACTION `pantalla-ana`). Estaba INACTIVE desde hacía 15 s (LAST_CALL_ET) y su última sentencia era el `UPDATE cuenta SET saldo = saldo - 10`. Esperaban 3 sesiones (67, 176 y 177, las tres transferencias) en `enq: TX - row lock contention`, entre 9 y 12 s cada una. En V$LOCK la 225 tenía el TX en X(6) con BLOCK = 1 y las otras tres pedían X(6) (REQUEST). Por ROW_WAIT_* la fila era la cuenta 1 (Ana). Antes, en entender, el `FOR UPDATE WAIT 5` falló a los 5,01 s con ORA-00054 + ORA-40097 (transacción 9.29.755), mientras que el SELECT normal leía 1000 sin esperar.
   Evidencia: `casos/20261207T093022Z_C01_diagnosticar.txt` y `casos/20261207T093021Z_C01_entender.txt`.

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

   El nivel de aislamiento solo cambia lo que ven los lectores. Un escritor espera al bloqueo TX de fila en cualquier nivel (con SERIALIZABLE además podría saltar ORA-08177), así que no arregla nada. Reiniciar la base deshace el UPDATE de Ana igual que el KILL, pero tira a todos los usuarios y no quita la causa: una transacción abierta mientras el usuario está fuera. Lo correcto fue un `ALTER SYSTEM KILL SESSION '225,20337' IMMEDIATE` solo a esa sesión. MAX_IDLE_BLOCKER_TIME (26ai, en minutos) termina sola una sesión INACTIVE que lleve más de N minutos bloqueando a otras. Puse 5. Tras el arreglo: 0 esperas y la cuenta 1 en 1015 (1000 + 3×5; el −10 de Ana se deshizo).
   Evidencia: `casos/20261207T093026Z_C01_solucionar.txt` y `casos/20261207T093027Z_C01_validar.txt`.

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

   ```
   Resource Name                            process session holds waits serial  process session holds waits serial
   TX-000A0010-000002C2-CE1992F3-00000000        38      21     X        15561       89     226           X  11242
   TX-00050013-00000613-CE1992F3-00000000        89     226     X        11242       38      21           X  15561
   ```
   La sesión 21 tiene (holds X) la transacción 000A0010, es decir, la fila que ya había actualizado, y espera (waits X) la transacción 00050013, que es de la 226. La 226 tiene la 00050013 y espera a la 000A0010 de la 21. Es un ciclo: L1 tenía la cuenta 201 y pedía la 202, y L2 tenía la 202 y pedía la 201. La traza era `FREE_ora_1823.trc`.
   Evidencia: `casos/20261207T093037Z_C02_diagnosticar.txt`.

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

   Oracle solo deshizo la sentencia de la víctima, el segundo UPDATE de L1 que estaba esperando, y le devolvió ORA-00060. La transacción de L1 seguía abierta con su primer UPDATE, y fue el manejador del lote el que hizo ROLLBACK. Por eso quedó 201 = 1020 y 202 = 980: la suma sigue en 2000, pero falta la transferencia de L1 (en L8_LOTE, L2 OK y L1 ORA-00060). El procedimiento corregido bloquea primero las dos filas con `... WHERE id_cuenta IN (origen, destino) ORDER BY id_cuenta FOR UPDATE`. Así las dos sesiones piden siempre antes la 201 y después la 202. La segunda se queda esperando en la primera fila sin tener ninguna, y no puede haber ciclo. Validar: 0 ORA-00060 y saldos 1010 / 990.
   Evidencia: `casos/20261207T093036Z_C02_entender.txt`, `casos/20261207T093038Z_C02_solucionar.txt` y `casos/20261207T093044Z_C02_validar.txt`.

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

   El DELETE (sesión 21, `bajas`) esperaba en `enq: TX - row lock contention`, bloqueado por la 226 (`cafeteria`, INACTIVE). En V$LOCK pedía REQUEST S(4) sobre el TX de la cafetería, no X(6) como en un bloqueo de fila normal. ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, la tabla hija, donde la baja no toca ninguna fila: la cuenta 10003 tiene 0 movimientos. La consulta de FK sin índice sacó `FK_MOV_CUENTA` (MOVIMIENTO.ID_CUENTA → PK_CUENTA).
   Evidencia: `casos/20261207T093056Z_C03_diagnosticar.txt` y `casos/20261207T093054Z_C03_entender.txt`.

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

   Antes del índice, el DELETE no terminaba: en entender llevaba 4 s esperando y habría seguido así mientras la cafetería no confirmara. Con el índice terminó en 0,01 s aunque el INSERT de la hija seguía abierto, y quedaron 0 sesiones esperando. El índice tardó 1,02 s en crearse. Lo creé ONLINE para no cortar el DML sobre MOVIMIENTO mientras se construye. Sin ONLINE, el CREATE INDEX necesita la tabla en modo share, choca con cualquier transacción abierta y además frena los INSERT nuevos. ONLINE solo espera a las transacciones que ya estaban abiertas.
   Evidencia: `casos/20261207T093100Z_C03_solucionar.txt` y `casos/20261207T093108Z_C03_validar.txt`.

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

   Esperado 1300, obtenido 1100. No hubo errores ni esperas (0 sesiones en enq: TX).
   ```
   s0,6  I1 lee saldo = 1000
   s1,0  I2 lee saldo = 1000
   s1,5  I3 lee saldo = 1000
   s1,6  I1 escribe 1000+100 = 1100, COMMIT
   s2,0  I2 escribe 1000+100 = 1100, COMMIT   <- pisa el ingreso de I1
   s2,5  I3 escribe 1000+100 = 1100, COMMIT   <- pisa el de I2
   ```
   ORA_ROWSCN de la fila 400 = 4421773: es el último cambio, el que «ganó».
   Evidencia: `casos/20261207T093114Z_C04_entender.txt` y `casos/20261207T093114Z_C04_diagnosticar.txt`.

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

   - **FOR UPDATE (pesimista):** puedo decidir con el valor leído (el antifraude), y es la que aplicó solucionar (1300 en validar). A cambio, los ingresos se serializan (tardaron unos 4 s) y, si alguien deja la transacción abierta, bloquea a todos, como en C01.
   - **`saldo = saldo + x` (atómico):** es lo más simple y rápido, porque el bloqueo dura solo la sentencia. No sirve si hay que decidir algo con el saldo leído antes de escribir.
   - **Optimista con columna de versión:** no bloquea mientras se piensa, así que va bien para pantallas. El UPDATE lleva `WHERE version = :v` y, si actualiza 0 filas, hay que reintentar: más código, y con mucha contención falla a menudo.

   Evidencia: `casos/20261207T093115Z_C04_solucionar.txt` y `casos/20261207T093119Z_C04_validar.txt`.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

   La sesión 21, MODULE `L8-C09` y ACTION `cobros`, INACTIVE desde hacía 4 s, tenía PAGO_PENDIENTE en LOCKED_MODE RX(3). DDL_LOCK_TIMEOUT valía 0, así que el ALTER TABLE no esperó nada: ORA-00054 con tipo TM. El `FOR UPDATE NOWAIT` del pago 1 también falló al instante, con ORA-00054 + ORA-40097 (transacción 2.13.923).
   Evidencia: `casos/20261207T093128Z_C09_diagnosticar.txt` y `casos/20261207T093127Z_C09_entender.txt`.

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

   Con SKIP LOCKED el segundo cobrador cogió los pagos 3, 4, 5 y 6 y se saltó el 1 y el 2, que estaban reservados. El ALTER TABLE con `ddl_lock_timeout = 60` esperó 5,08 s, justo hasta que terminó el cobro, y amplió ESTADO a VARCHAR2(12). Las tres opciones de `FOR UPDATE`:
   - **NOWAIT:** falla al momento con ORA-00054 si la fila está cogida.
   - **WAIT n:** espera como mucho n segundos y luego da el mismo error (en C01 fallo a los 5,01 s con WAIT 5).
   - **SKIP LOCKED:** ni espera ni falla, devuelve solo las filas libres. Es lo que pide una cola de trabajo.

   DDL_LOCK_TIMEOUT es el equivalente de WAIT n para los DDL.
   Evidencia: `casos/20261207T093136Z_C09_solucionar.txt` y `casos/20261207T093136Z_C09_validar.txt`.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

   Antes del arreglo la comisión daba ORA-02290 (CK_SALDO_NO_NEGATIVO), y el ROLLBACK del manejador dejaba 501 / 502 / 503 = 1000 / 1000 / 0: el pago se perdía. Después, con `SAVEPOINT antes_comision`, quedan 900 / 1100 / 0 y 1 comisión pendiente anotada. ROLLBACK TO deshace solo lo posterior al savepoint y deja lo anterior. En diagnosticar, tras el ROLLBACK TO, 501 seguía en 900 y 502 volvía a 1000. La transacción sigue abierta porque ROLLBACK TO no la termina: LOCAL_TRANSACTION_ID seguía siendo 3.13.768 hasta el COMMIT o ROLLBACK final.
   Evidencia: `casos/20261207T092944Z_C13_entender.txt`, `casos/20261207T093000Z_C13_diagnosticar.txt` y `casos/20261207T093002Z_C13_validar.txt`.

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

   S2 (sesión 67) se había puesto a esperar a la transacción de S1 (225), no a la fila. Tras el ROLLBACK TO, en el segundo 6,8 seguía en `enq: TX` con bloqueador 225, y solo actualizó en el 11,0, cuando S1 hizo ROLLBACK. S3 llegó después, ya con la fila liberada, y la cogió con `FOR UPDATE NOWAIT` al instante. La tabla CUENTA estaba en RX(3) por el UPDATE de S1. SHARE (S, 4) es incompatible con RX y, como era NOWAIT, dio ORA-00054 (tipo TM). ROW SHARE (RS, 2) sí convive con RX, así que «Table(s) Locked».
   Evidencia: `casos/20261207T093000Z_C13_diagnosticar.txt`.

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

   Salió DIFERENCIA=500 con READ COMMITTED, 0 con SERIALIZABLE y 0 con READ ONLY. En READ COMMITTED cada SELECT ve lo confirmado cuando empieza esa sentencia. El ingreso de 500 se confirmó en el segundo 1,7 y la segunda suma empezó en el 3,6, así que lo vio: cada suma está bien por separado, pero son dos fotos distintas. Con SERIALIZABLE o READ ONLY la foto es la del inicio de la transacción, y Oracle reconstruye con el undo los bloques que cambiaron después.
   Evidencia: `casos/20261207T093142Z_C14_entender.txt`, `casos/20261207T093147Z_C14_diagnosticar.txt` y `casos/20261207T093151Z_C14_validar.txt`.

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

   Dio `ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction`. El precio es que, cuanto más dura la transacción, más vieja es su foto y más undo hay que conservar para reconstruirla. Si ese undo ya se ha reutilizado (aquí UNDOTBS1 con UNDO_RETENTION = 900 s), la consulta falla con ORA-01555, como en C05. Por lo demás no molesta a nadie: el ingreso quedó confirmado (cuenta 1 = 1500) y hubo 0 sesiones esperando.
   Evidencia: `casos/20261207T093147Z_C14_diagnosticar.txt` y `casos/20261207T093151Z_C14_validar.txt`.

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

   El undo de la PDB era UNDO_L8: 10 MB, AUTOEXTENSIBLE = NO (MAX_MB 0) y UNDO_RETENTION = 900 s. El informe falló a los 20,27 s, después de leer 1 fila, con `ORA-01555: snapshot too old: rollback segment number 16 with name "_SYSSMU16_3957152875$" too small`. Los lotes habían terminado en 1,71 s sin errores. En V$UNDOSTAT (franja de las 09:28):
   - **SSOLDERRCNT = 1:** es ese ORA-01555. NOSPACEERRCNT = 0.
   - **UNDOBLKS = 7873:** unos 61 MB de undo generados en un undo de 10 MB.
   - **TUNED_UNDORETENTION = 26 s:** muy lejos de los 900 pedidos; con el fichero fijo no cabía más.
   - **MAXQUERYLEN = 0:** la franja de 10 minutos aún estaba abierta y la consulta fallida todavía no se había contabilizado.

   Además, 9 MB estaban UNEXPIRED y el alert log registra el ORA-01555 a las 09:32:31.
   Evidencia: `casos/20261207T093232Z_C05_entender.txt`, `casos/20261207T093232Z_C05_diagnosticar.txt` y `casos/20261207T093211Z_C05_provocar.txt`.

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

   Lo sufre el lector, el informe, que no había cambiado nada. Lo provocan los escritores, los lotes que confirman cada 1000 filas. Al confirmar, su undo deja de ser necesario para ROLLBACK y, como no hay sitio, se reutiliza aunque el informe aún lo necesite para reconstruir su foto. El arreglo fue dar espacio y retención juntos: 200 MB con `AUTOEXTEND ON NEXT 50M MAXSIZE 2G` y UNDO_RETENTION = 1800. Con eso, INFORME OK con 200000 filas leídas. RETENTION GUARANTEE no es gratis: Oracle deja de reutilizar undo UNEXPIRED, así que, si se acaba el espacio, el que falla es el escritor con ORA-30036 (C06). Cambias informes fallidos por transacciones fallidas.
   Evidencia: `casos/20261207T093233Z_C05_solucionar.txt` y `casos/20261207T093255Z_C05_validar.txt`.

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

   La carga necesitaba 5651 bloques de undo (USED_UBLK), 44,1 MB. Lo medí en validar, cuando ya cabía. Cuando falló, el undo era UNDO_L8 de 10 MB sin autoextensión, con 8,4 MB UNEXPIRED y 0,6 MB EXPIRED. El UPDATE de 200000 filas falló a los 1,13 s con `ORA-30036: unable to extend segment by 8 in undo tablespace 'UNDO_L8'` y V$UNDOSTAT lo contó en NOSPACEERRCNT = 1. Necesitaba más de 4 veces el undo que había. La sentencia se deshizo entera, sin dejar nada a medias. El arreglo fue el mismo que en C05: el fichero a 200 MB con autoextensión.
   Evidencia: `casos/20261207T093300Z_C06_entender.txt`, `casos/20261207T093301Z_C06_diagnosticar.txt` y `casos/20261207T093306Z_C06_validar.txt`.

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

   La carga dejaría de ser atómica. Si falla en el lote 120 de 200, quedan 120000 filas cambiadas y confirmadas y el resto no, y ya no hay ROLLBACK que lo arregle. Habría que saber por dónde iba y reanudar. Aquí además `REVERSE(relleno)` no es idempotente: repetir un lote ya hecho lo deshace. Y al confirmar antes, el undo se libera antes, con lo que se perjudica a los lectores que estén leyendo esa tabla (ORA-01555, C05). Lo aceptaría si la carga fuera reanudable (por ejemplo, con una marca de «procesado» por fila), si no hubiera informes leyendo a la vez y si no se pudiera ampliar el undo.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

   Tras el STARTUP, la cuenta 1 vale 1111 y la cuenta 2 vale 1000. La 1 sobrevive porque se confirmó: en el COMMIT, LGWR escribió su redo en los redo log en línea, y en la recuperación se vuelve a aplicar aunque el bloque no hubiera llegado al datafile. La 2 (2222) no tenía COMMIT, así que se deshizo con el undo. Mientras la instancia estaba caída, la aplicación recibía ORA-12514 y el DBA ORA-01034. Líneas del alert log:
   ```
   Shutting down Oracle instance (abort) (OS id: 3717).
   Instance terminated by USER, PID = 3717
   09:34:17 Crash Recovery excluding pdb 2 which was cleanly closed.
   09:34:17 Started redo application at
   09:34:17 Completed redo application of 15.40MB
   09:34:20 Completed crash recovery at
   ```
   Evidencia: `casos/20261207T093318Z_C12_diagnosticar.txt`, `casos/20261207T093425Z_C12_solucionar.txt` y `casos/20261207T093427Z_C12_validar.txt`.

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

   El roll forward aplica todo el redo en línea desde el último checkpoint (aquí 15,40 MB), tanto lo confirmado como lo no confirmado, y también los cambios en los bloques de undo. Así los datafiles quedan como estaban en el instante de la caída. Después se abre la base («Database opened» a los 66,8 s). El rollback usa el undo para deshacer lo que no tenía COMMIT, como la cuenta 2, y lo hacen SMON o la sesión que tropieza con esas filas. No hubo que restaurar porque SHUTDOWN ABORT solo mata la instancia (memoria y procesos): datafiles, controlfile y redo en línea estaban intactos. Basta con STARTUP, sin backup ni archivelogs. Con FAST_START_MTTR_TARGET = 0, Oracle estimaba un MTTR de 37 s.
   Evidencia: `casos/20261207T093425Z_C12_solucionar.txt` y `casos/20261207T093427Z_C12_observar.txt`.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

   El SCN anotado fue 5428911. La cuenta 77 tenía 20 movimientos antes del borrado y 0 después del DELETE + COMMIT. Con `SELECT ... FROM u8.movimiento AS OF SCN 5428911` se veían las 20, y el `INSERT ... SELECT ... AS OF SCN` las recuperó («20 rows created»; validar = 20). Se podían recuperar mientras el undo de ese DELETE no se reutilizara. UNDOTBS1 tiene UNDO_RETENTION = 900 s (15 minutos), pero en NOGUARANTEE, así que es un objetivo y no una garantía. Pasado ese tiempo, o si hace falta el espacio, la consulta daría ORA-01555. Mi base está en ARCHIVELOG, pero la consulta flashback no usa los archivelogs: lee el undo.
   Evidencia: `casos/20261207T093431Z_C15_provocar.txt`, `casos/20261207T093435Z_C15_diagnosticar.txt`, `casos/20261207T093436Z_C15_solucionar.txt` y `casos/20261207T093437Z_C15_validar.txt`.

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

   Insertar 20000 filas en la tabla temporal U8.L8_TMP generó 125136 bytes de redo con TEMP_UNDO_ENABLED = FALSE y solo 280 bytes con TRUE. Con TRUE, el undo de la tabla temporal va a TEMP y ya no genera redo. Al hacer `ALTER SYSTEM SET undo_tablespace = UNDO_L8B`, los 10 segmentos de UNDOTBS1 quedaron OFFLINE y los 10 de UNDO_L8B ONLINE. No salió PENDING OFFLINE porque no había ninguna transacción usando el undo antiguo. Solo hay un undo activo por PDB. Después volví a UNDOTBS1 y se borró UNDO_L8B.
   Evidencia: `casos/20261207T093435Z_C15_diagnosticar.txt` y `casos/20261207T093436Z_C15_solucionar.txt`.

## Parte D · Incidente 1 · INC-807
- **Síntoma (con números):** el script `/tmp/t8/mantenimiento_807.sql` (`ALTER TABLE pago_pendiente MODIFY (estado VARCHAR2(12))`) falla a los 0,03 s con ORA-00054, tipo TM («DML»), sobre el objeto 74031 (PAGO_PENDIENTE). ESTADO seguía en VARCHAR2(10), y el primer verificar dio 2 FALLO: longitud 10 y 1 sesión con PAGO_PENDIENTE bloqueada (`incidentes/20261207T093619Z_INC-807_verificar.txt`, `herramientas/20261207T093625Z_INC-807_1_mantenimiento_tal_cual.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):**
  - **Paso 0:** ORA-00054, así que el apartado C.
  - **C.1:** el error completo dice que es un bloqueo TM de tabla.
  - **C.2:** `t8 locks PAGO_PENDIENTE` muestra la sesión 175 (MODULE INC-807) con TX X(6) y TM RX(3) desde hacía 12 s. `t8 bloqueos` sale vacío porque el DDL falla en vez de esperar. En V$SESSION, 175,5436 tiene ACTION `cobro`, está INACTIVE desde hace 23 s y su última sentencia es `UPDATE pago_pendiente SET estado = 'COBRANDO' WHERE id_pago = 6`. En V$TRANSACTION tiene 1 registro de undo desde las 09:36:17.
  - **C.3:** con `ddl_lock_timeout = 30` esperó 30,01 s y volvió a fallar.
  - **C.4:** al ser una transacción abandonada, esperar no basta y toca volver al apartado A.

  Evidencias: `herramientas/…_INC-807_2_t8_locks.txt`, `…_3_t8_bloqueos.txt`, `…_4_sesion_cobro.txt` y `…_5_ddl_lock_timeout_30.txt`.
- **Causa raíz:** una sesión de la pasarela de cobros dejó abierta una transacción, el UPDATE del pago 6 sin COMMIT, y se quedó inactiva. Mientras siga así tiene PAGO_PENDIENTE en RX(3), y el ALTER TABLE necesita la tabla en exclusiva. Además el script no esperaba nada (DDL_LOCK_TIMEOUT = 0).
- **Arreglo aplicado (órdenes exactas) y por qué ese:** primero `t8 matar 175`, es decir, `ALTER SYSTEM KILL SESSION '175,5436' IMMEDIATE`. Se podía cortar porque estaba INACTIVE y solo tenía una marca `COBRANDO` sin confirmar: al deshacerse, el pago 6 queda en PENDIENTE (lo comprobé) y la pasarela lo vuelve a coger, sin perder ningún cobro confirmado. Después añadí `ALTER SESSION SET ddl_lock_timeout = 60;` al principio del script de mantenimiento y lo ejecuté como U8: «Table altered» en 0,13 s y ESTADO en VARCHAR2(12). No valía solo esperar (probado con 30 s) ni parar la pasarela, que «nunca se para» (`herramientas/…_INC-807_6_t8_matar.txt`, `…_7_mantenimiento_arreglado.txt`). Efecto secundario: el ALTER TABLE invalidó U8.L8_PAGAR, que depende de PAGO_PENDIENTE (la verificación final lo detectó: 1 objeto inválido). Lo recompilé con `ALTER PROCEDURE u8.l8_pagar COMPILE` y no tenía errores (`herramientas/20261207T094138Z_INC-807_9_recompilar.txt`). Tras un DDL hay que revisar siempre los dependientes.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261207T093742Z_INC-807_verificar.txt`. Da 3 OK: ESTADO ampliada a 12 y 0 sesiones con PAGO_PENDIENTE bloqueada.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
  - **`ddl_lock_timeout = 60` dentro del script:** el DDL espera a los cobros normales, que duran segundos. El precio es que el mantenimiento puede tardar hasta 60 s más y, si aun así falla, hay que repetirlo.
  - **`ALTER SYSTEM SET max_idle_blocker_time = 5`** (`herramientas/…_INC-807_8_prevencion.txt`): un cobro abandonado que bloquee a otros más de 5 minutos se corta solo. El precio es que esa sesión pierde lo que no había confirmado y la aplicación tiene que reconectar.
  - **Lo correcto en el código:** la pasarela debería confirmar enseguida y reservar los pagos con `FOR UPDATE SKIP LOCKED`, como en C09.

## Parte D · Incidente 2 · INC-805
- **Síntoma (con números):** la carga masiva (`UPDATE movimiento SET relleno = REVERSE(relleno)`, 200000 filas en una sola transacción) falla a los 1,13 s con `ORA-30036: unable to extend segment by 8 in undo tablespace 'UNDO_L8'` y se deshace entera. El primer verificar dio 2 FALLO: la carga falla con ORA-30036 y el undo no es AUTOEXTENSIBLE (`incidentes/20261207T093755Z_INC-805_verificar.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):**
  - **Paso 0:** ORA-30036, así que el apartado F.
  - **F.1:** `t8 alert 10 ORA-30036` sale vacío, porque el alert log no registra este error (el ORA-01555 sí). El tablespace lo dice el propio mensaje: UNDO_L8.
  - **F.3:** `t8 undo` muestra undo_tablespace = UNDO_L8, de 10 MB, AUT = NO y NOGUARANTEE, con 8,4 MB UNEXPIRED y 0,6 MB EXPIRED. V$UNDOSTAT cuenta 1 en la columna de ORA-30036. UNDOTBS1, sin usar, tiene 485 MB y AUT = YES.
  - **F.2:** muestreando V$TRANSACTION cada 0,1 s mientras corría la carga, llegó a 938 bloques de undo (7,3 MB) y 108424 USED_UREC antes de fallar.

  Evidencias: `herramientas/…_INC-805_1_t8_alert.txt`, `…_2_t8_undo.txt` y `…_3_carga_y_used_ublk.txt`.
- **Causa raíz:** el undo de la PDB se había cambiado a UNDO_L8, un tablespace de 10 MB que no puede crecer. «Ayer funcionaba» con UNDOTBS1. La carga, al ser una única transacción, necesita todo su undo a la vez, porque el undo de una transacción viva no se puede reutilizar: son 3923 bloques (30,6 MB), unas 3 veces lo que había.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SYSTEM SET undo_tablespace = UNDOTBS1;`, tras lo cual los 10 segmentos de UNDO_L8 pasaron a OFFLINE y los de UNDOTBS1 a ONLINE. Después, `DROP TABLESPACE undo_l8 INCLUDING CONTENTS AND DATAFILES;`. Elegí volver a la configuración que funcionaba (485 MB, autoextensible) porque se hace en caliente y no cambia la carga. Ampliar UNDO_L8 con RESIZE + AUTOEXTEND, como en C06, también valía. Descarté partir la carga en lotes con COMMIT: rompe la atomicidad (un fallo a la mitad deja parte confirmada), REVERSE no es idempotente para reintentar y además perjudica a los lectores (ORA-01555) (`herramientas/…_INC-805_4_arreglo_undo.txt`).
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261207T093854Z_INC-805_verificar.txt`. Da 3 OK: la carga cabe y el undo es AUTOEXTENSIBLE. Lo medí aparte: «200000 rows updated» en 0,52 s con USED_UBLK = 3923 bloques (30,6 MB) (`herramientas/20261207T093905Z_INC-805_5_carga_completa.txt`).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
  - **Dimensionar el undo por la transacción más grande:** se mide en pruebas con V$TRANSACTION.USED_UBLK y se deja margen, que aquí son 31 MB solo para esta carga. Mejor un undo autoextensible con MAXSIZE que uno fijo.
  - **Cambiar el undo solo con gestión de cambios:** el incidente nace de una «optimización» que nadie probó.
  - **Vigilar V$UNDOSTAT.NOSPACEERRCNT.**
  - **El precio es disco:** el undo crece con las cargas grandes y hay que vigilar el espacio. En mi equipo el disco está al 95 %.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

   El que más se parece es el C04. En la práctica de ReservaSalud (reserva de citas) el flujo típico es comprobar si el hueco está libre y después insertar la cita. Es el mismo patrón leer → decidir → escribir: dos pacientes que reservan a la vez pueden ver el hueco libre y quedarse los dos con él, sin ningún error, igual que los tres ingresos que dejaron 1100 en vez de 1300. Ahora no lo dejaría en la lógica de la aplicación. Pondría una restricción UNIQUE sobre (médico, fecha y hora) o bloquearía el hueco al leerlo (`FOR UPDATE`), y para repartir trabajo de una cola usaría `SKIP LOCKED`, como en C09.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

   No he hecho los casos sin ★ en este laboratorio.
