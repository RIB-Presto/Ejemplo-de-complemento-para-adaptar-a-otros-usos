# Complemento para Presto: Convertir resúmenes a minúsculas

Complemento VBS para Presto que convierte los resúmenes de las partidas (conceptos de naturaleza 5) a minúsculas, respetando dos reglas: la letra inicial del resumen se mantiene en mayúscula, y las palabras que contienen números no se modifican.

Además de ser útil por sí mismo, es un **ejemplo sencillo y comentado** de la estructura de un complemento de Presto, pensado para copiarlo y adaptarlo a otros usos. Para ejemplos más avanzados, consulta [Ejemplos-Vbs](https://github.com/RIB-Presto/Ejemplos-Vbs).

---

# Funcionamiento

- Recorre todas las partidas de la obra activa.
- Convierte el resumen a minúsculas salvo la inicial y los términos que contienen cifras (p. ej. `B500S`, `16mm`).
- Solo modifica los resúmenes que cambian, y al final indica cuántos se han modificado.
- Registra en la ventana de mensajes el valor original (en azul) y el nuevo (en negro) de cada resumen modificado.
- Los cambios son reversibles mediante la función **Deshacer** de Presto.

Ejemplo:

```
HORMIGÓN HA-25/B/20/IIA EN ZAPATAS, VERTIDO CON BOMBA
Hormigón HA-25/B/20/IIA en zapatas, vertido con bomba
```

---

# Uso

1. Descargar el archivo `.vbs` (botón **Download raw file** en GitHub).
2. Abrir la obra en Presto.
3. Ejecutar el complemento desde los complementos de Presto.
4. Confirmar la ejecución en el cuadro de diálogo.
5. Revisar en la ventana de mensajes los cambios realizados.

---

# Adaptarlo a otros usos

El script sigue la estructura habitual de un complemento, comentada al principio del archivo:

1. Acceder a la obra activa con `GetObject("", "Presto.App.18")`.
2. Recorrer una tabla con `SetElement` / `GetElement`, usando una máscara y un filtro.
3. Leer campos con `GetField` y calcular el nuevo valor.
4. Activar Deshacer (`BeginRedo`) antes del primer cambio.
5. Escribir con `SetField` + `UpdateRecord`.
6. Cerrar Deshacer (`EndRedo`).

Para otro uso basta con cambiar la tabla, el filtro (`Conceptos.Nat == 5`) y la función que calcula el nuevo valor (`ConvertirATextoMinusculo`).

> **Importante:** el archivo está codificado en **Windows-1252**, que es la codificación que espera VBScript. Edítalo con un editor que respete esa codificación (Notepad++, VS Code con *Reopen with Encoding*). Si se guarda en UTF-8, los nombres de campo con tilde como `Conceptos.Código` dejan de funcionar.

---

# Notas

- Las palabras que contienen al menos un dígito (p. ej. `HA-25`, `IPE200`) no se convierten a minúsculas.
- Las siglas sin números (p. ej. `PVC`, `EPDM`) sí se convierten; revisa el resultado en la ventana de mensajes y corrígelas si es necesario.
- El núcleo de las funciones auxiliares fue generado originalmente con OpenAI GPT-3.5.

---

# Requisitos

- Presto (versión compatible con automatización mediante VBScript)
- Entorno Windows con VBScript habilitado

---

# Licencia

Publicado bajo **The Unlicense** (dominio público).
Puedes adaptarlo y reutilizarlo según tus necesidades.
