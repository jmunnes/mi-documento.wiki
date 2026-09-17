Welcome to the mi-documento wiki!

Para preparar tu sistema antes de clonarlo con Clonezilla y lograr que la imagen ocupe el menor espacio posible, el objetivo es limpiar el almacén de componentes de Windows (la carpeta `WinSxS`), que es donde se acumulan gigabytes de actualizaciones antiguas, funciones en desuso y controladores duplicados.

Aquí tienes los pasos exactos que debes seguir utilizando **DISM**, ordenados de menor a mayor agresividad, seguidos de un par de trucos extra para maximizar el ahorro de espacio.

---

### Paso 1: Analizar el almacenamiento (Saber cuánto puedes ahorrar)

Antes de borrar nada, abre el **Símbolo del sistema (CMD) como Administrador** y ejecuta este comando para ver el tamaño real de los componentes y si se recomienda hacer una limpieza:

```cmd
dism /Online /Cleanup-Image /AnalyzeComponentStore

```

> El sistema te mostrará un informe detallado. Fíjate en la línea que dice **"¿Se recomienda limpiar el almacén de componentes?": Sí / No**.

---

### Paso 2: Limpieza estándar y reducción de componentes

Este comando elimina las versiones antiguas de los archivos que han sido reemplazadas por actualizaciones más recientes, pero mantiene las que tienen menos de 30 días por si acaso.

```cmd
dism /Online /Cleanup-Image /StartComponentCleanup

```

---

### Paso 3: El comando clave para Clonezilla (`/ResetBase`)

Este es el comando más importante para tu objetivo. Hace lo mismo que el anterior, pero **elimina absolutamente todas las versiones anteriores de cada componente** (viejas actualizaciones).

```cmd
dism /Online /Cleanup-Image /StartComponentCleanup /ResetBase

```

> ⚠️ **Atención:** Al ejecutar esto, liberarás muchísimo espacio, pero **ya no podrás desinstalar ninguna de las actualizaciones actuales** de Windows si en el futuro dieran fallos. Para una imagen de Clonezilla limpia, esto es ideal.

---

### Paso 4: Eliminar Service Packs antiguos (Si aplica)

Si tu sistema ha pasado por grandes actualizaciones de versión y quedan restos pesados de los antiguos Service Packs o parches de cambio de versión, este comando los fulmina:

```cmd
dism /Online /Cleanup-Image /SPSuperseded

```

---

### 💡 Pasos extra cruciales para reducir la imagen de Clonezilla

DISM limpia el sistema profundo, pero para que Clonezilla no clone archivos temporales gigantescos que no sirven para nada, ejecuta estos tres comandos rápidos en el mismo CMD antes de apagar el equipo:

1. **Desactivar la hibernación temporalmente:** El archivo de hibernación (`hiberfil.sys`) ocupa casi el mismo tamaño que tu memoria RAM (ej. 16GB o 32GB). Elimínalo antes de clonar con:
```cmd
powercfg /h off

```


*(Podrás volver a activarlo con `powercfg /h on` cuando restaures la imagen en el futuro).*
2. **Limpieza final de archivos temporales de usuario:**
```cmd
cleanmgr /sagerun:1

```



Una vez hechos estos pasos, reinicia tu ordenador una última vez para que Windows asiente los cambios, apágalo y arranca desde el USB de Clonezilla. ¡Tu imagen pesará una fracción de lo que iba a pesar originalmente!
