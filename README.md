# Notas Rápidas Veterinaria 🐾

Aplicación de escritorio para escribir una **observación** rápida en una veterinaria y dejarla a la vista como nota activa.
Hecha con **Java Swing** en NetBeans.

![Java](https://img.shields.io/badge/Java-Swing-orange)
![NetBeans](https://img.shields.io/badge/IDE-NetBeans-blue)
![License](https://img.shields.io/badge/license-MIT-green)

<!-- Agrega aquí una captura de pantalla de la app:
![Captura](docs/captura.png) -->

## ✨ Características

- **Transferir:** copia la observación escrita a la sección *Nota Activa*.
- **Bloqueo del texto:** después de transferir, el campo ya no se puede editar.
- **Nueva Nota:** borra el campo y la nota, vuelve a habilitar la escritura y pone el cursor en el campo.

## ✅ Reglas y comportamiento

| Momento | Comportamiento |
|---|---|
| Al escribir | El campo de observación está habilitado |
| Al pulsar *Transferir* | La nota se muestra y el campo se bloquea |
| Al pulsar *Nueva Nota* | Todo queda limpio para empezar otra vez |

## 🛠️ Tecnologías

- Java (Swing para la interfaz)
- Apache Ant + NetBeans para compilar
- Componentes `JTextField`, `JLabel`, `JButton` y `JPanel`

## 🚀 Cómo compilar y ejecutar

**Requisitos:** JDK 26 (es la versión configurada en `javac.source`, dentro de
`nbproject/project.properties`) y, opcionalmente, Apache Ant.

**Con NetBeans:**
1. Abre la carpeta del proyecto (*File → Open Project*).
2. *Clean and Build* (`Shift + F11`) y luego *Run* (`F6`).

**Con Ant en la terminal** (desde la raíz del proyecto):

```bash
ant clean jar
java -jar dist/blocnotasveterinaria_NoteTransfer_.jar
```

## 🗂️ Estructura del proyecto

```
.
├── src/         código fuente y formularios (.form)
├── nbproject/   configuración de NetBeans
├── manifest.mf  manifiesto del .jar
└── build.xml    script de Ant
```

Archivos principales en `src/`:

```
src/
├── NewJFrame.java
└── NewJFrame.form
```

## 🧩 Cómo está organizado el código

| Clase | Qué hace |
|---|---|
| `NewJFrame` | La ventana y la lógica de los botones *Transferir* y *Nueva Nota*. |

## ⚠️ Limitaciones conocidas

- Las notas no se guardan: se pierden al cerrar la ventana.
- Se puede transferir una observación vacía.

## 🤖 Uso de IA

La redacción de este README se hizo con ayuda de Claude (Anthropic), a partir del código del proyecto.

## 👤 Autor

**Alexander Wilson** — [@alexanderwilson001](https://github.com/alexanderwilson001)

## 📄 Licencia

Distribuido bajo la licencia MIT. Consulta el archivo [`LICENSE`](LICENSE).
