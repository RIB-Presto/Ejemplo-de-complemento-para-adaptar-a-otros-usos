# Complemento para Presto: Convertir resúmenes a minúsculas

Complemento VBS para Presto que convierte los resúmenes de las partidas (conceptos de naturaleza 5) a minúsculas, respetando dos reglas: la letra inicial del resumen se mantiene en mayúscula, y las palabras que contienen números no se modifican.

Además de ser útil por sí mismo, es un **ejemplo sencillo** de la estructura de un complemento de Presto, pensado para copiarlo y adaptarlo a otros usos. Para ejemplos más avanzados, consulta [Ejemplos-Vbs](https://github.com/RIB-Presto/Ejemplos-Vbs).

---

# Funcionamiento

- Recorre todas las partidas de la obra activa.
- Añade un espacio después de cada punto, para separar abreviaturas pegadas a la palabra siguiente.
- Convierte el resumen a minúsculas salvo la inicial y los términos que contienen cifras (p. ej. `B500S`, `16mm`).
- Registra en la ventana de mensajes, para cada partida, el código, el resumen original y el importe (en azul) y el resumen nuevo (en negro).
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

> **Recomendación:** pruébalo primero en una copia de la obra.

---

# Adaptarlo a otros usos

El script sigue la estructura habitual de un complemento:

1. Acceder a la obra activa con `GetObject("", "Presto.App.18")`.
2. Recorrer una tabla con `SetElement` / `GetElement`, usando una máscara y un filtro.
3. Leer campos con `GetField` y calcular el nuevo valor.
4. Activar Deshacer (`BeginRedo`) antes del primer cambio.
5. Escribir con `SetField` + `UpdateRecord`.
6. Cerrar Deshacer (`EndRedo`).

Para otro uso basta con cambiar la tabla, el filtro (`Conceptos.Nat == 5`) y el cálculo del nuevo valor (`ConvertirATextoMinusculo`).

La descripción de todas las funciones disponibles está en el documento [API de Presto: funciones y ejemplos](https://www.rib-software.com/pdf/es/api-funciones-ejemplos.pdf).

---

# Notas

- Las palabras que contienen al menos un dígito (p. ej. `HA-25`, `IPE200`) no se convierten a minúsculas.
- Las siglas sin números (p. ej. `PVC`, `EPDM`) sí se convierten; revisa el resultado en la ventana de mensajes y corrígelas si es necesario.
- El espacio que se añade tras cada punto también afecta a los números con decimales (`1.5` pasa a `1. 5`) y a los puntos que ya iban seguidos de un espacio, que pasan a tener dos.
- El núcleo de las funciones auxiliares fue generado originalmente con OpenAI GPT-3.5.

---

# Requisitos

- Presto (versión compatible con automatización mediante VBScript)
- Entorno Windows con VBScript habilitado

---

# Licencia

Publicado bajo **The Unlicense** (dominio público).
Puedes adaptarlo y reutilizarlo según tus necesidades.
