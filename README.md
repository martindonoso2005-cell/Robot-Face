# Ro
## Objetivos
- Darle a una IA conversacional una **presencia física**: una mirada, gestos y voz en vez de una ventana de chat.
- Integrar hardware (servos, Arduino y PCA9685), visión por computador y voz en un solo sistema que reaccione en tiempo real.
- Diseñar y fabricar una montura paramétrica que se sujete a la pantalla de un notebook.
- Tratar los datos biométricos con **consentimiento** y guardarlos solo en el computador.

## Público y contexto de uso
Personas que trabajan frente al computador y quieren conversar con un asistente de forma más natural, y visitantes de una exposición o feria donde varias personas se acercan al robot. Se usa sobre la pantalla de un MacBook (o un PC con Windows), en una sala con luz suficiente para la cámara.

## Video de demostración
[Ver en YouTube](https://www.youtube.com/watch?v=ofJxqUiQPsg) (también integrado en la [página del proyecto](https://martindonoso2005-cell.github.io/Portafolio/robotface/)).

---
botFace: Claude físico y expresivo

Proyecto de **Diseño de Interfaces**, Universidad Adolfo Ibáñez, 2026.

**Equipo:** Martin Donoso, Luis-Felipe Benítez y Ambrosio Valdés. Mecanismo EyeMech ε3.2 por Will Cogley.

**Página del proyecto:** https://martindonoso2005-cell.github.io/Portafolio/robotface/

## Descripción

Unos ojos animatrónicos sobre la pantalla de un MacBook que miran a quien habla, conversan por voz con Claude y muestran emociones con los párpados y con una boca animada en la pantalla. La interfaz no es una pantalla con botones: es una mirada, un gesto y una voz.

La página de la entrega se abre con `pagina.command`, en http://localhost:8730. Desde su **panel en vivo** se enciende y apaga el robot, y se ven la boca, la cámara con las caras, los subtítulos y la conversación. También tiene botones de expresiones y para escanear caras. Solo funciona en el Chrome de este Mac.

## Qué hace

- **Mira.** Sigue las caras con la cámara del Mac y apunta a los ojos de la persona. Si hay varias, mira a la que mueve la boca.
- **Conversa.**
  - Escucha con Whisper, que corre en el Mac.
  - Responde con Claude (Sonnet 5.5) y habla con una voz de Piper que corre en el computador (la misma en Mac y Windows).
  - Mueve la boca en pantalla al ritmo del audio.
  - Se calla si lo interrumpen.
- **Expresa.** Tiene 16 expresiones de ojos (sorpresa, sospecha, guiño, pensar, triste, confundido, dormido, despertar…) y bocas según la emoción. Claude elige la expresión de cada frase.
- **Duerme y despierta.**
  - A los 10 s sin ver a nadie, cierra los ojos y ronca en pantalla.
  - Solo lo despierta ver a alguien, nunca el ruido.
  - Al despertar, abre los ojos mirando a la persona y la saluda.
- **Reconoce, con permiso.**
  - Combina la cara (SFace) y la ropa en una sola nota.
  - Botón **Escanear cara**: guía a la persona por voz en 6 ángulos.
  - Todo queda guardado solo en este computador y se puede olvidar cuando la persona lo pida.

## Hardware y tecnologías

**Software:** Python 3.12, OpenCV (YuNet, SFace), MediaPipe, Whisper, API de Claude, Piper TTS, pygame y CadQuery; Arduino (C++) con la librería de la PCA9685.


| Parte | Detalle |
|---|---|
| Mecanismo | EyeMech ε3.2 de Will Cogley, impreso en PLA |
| Servos | 6 × SG90: 4 para los párpados, 2 para la mirada (X e Y) |
| Control | Arduino UNO + PCA9685 (I2C 0x40; SDA→A4, SCL→A5) |
| Energía de los servos | 5 V por un módulo USB-C, en una cápsula impresa |
| Montura | Base de acrílico de 5 mm, ganchos fijos a 15° sobre la pantalla y pata con varilla M8 hasta la mesa |
| Electrónica | Caja de MDF de 3 mm con grabado de cerebro |

## Proceso de diseño
El proceso completo está en [PROCESO_ENTREGA.md](PROCESO_ENTREGA.md). En resumen:

1. **Hacer que el hardware responda:** calibración servo por servo, y solución de problemas reales (cable USB solo de carga, I2C de la PCA9685, alimentación de los servos).
2. **Ojos vivos:** mirada, parpadeo sincronizado y 16 expresiones. Regla de diseño: los dos ojos parpadean juntos, porque la asimetría se veía como una falla.
3. **Mirar a las personas:** detección de caras con YuNet y de quién habla con MediaPipe. Primero miraba muy arriba; se corrigió apuntando a los ojos de la persona.
4. **Conversar:** Whisper, Claude y voz de Piper, con interrupciones y muletillas solo cuando le hacen una pregunta.
5. **Montura, cuatro iteraciones:** cabeza completa (descartada), pinza tipo cámara web (no aguantaba el peso), frente de MDF (chocaba con los párpados) y **decisión final**: mecanismo a la vista sobre base de acrílico, ganchos a 15° y pata hasta la mesa.

| | | |
|---|---|---|
| ![Boceto](web/img/boceto.jpg) | ![Prueba de MDF](web/img/prueba_mdf.jpg) | ![Frente de MDF descartado](web/img/estudio_frente_mdf.jpg) |
| Boceto | Prueba de ajuste en MDF | Frente de MDF (descartado) |
| ![Electrónica](web/img/proceso_electronica.jpg) | ![Soportes](web/img/proceso_soportes.jpg) | ![Prueba en el notebook](web/img/proceso_prueba_notebook.jpg) |
| Electrónica | Soportes impresos | Prueba sobre el notebook |

**Diagrama de conexiones:** Arduino UNO → PCA9685 por I2C (SDA→A4, SCL→A5, dirección 0x40); los 6 servos SG90 van a los canales de la PCA9685, y su alimentación de 5 V entra por el módulo USB-C. El detalle de canales y calibración está en [calibracion.md](calibracion.md).

---

## Programas

| Archivo | Qué hace |
|---|---|
| `OjosAnimados/OjosAnimados.ino` | Ojos en el Arduino: mirada, parpadeo sincronizado y expresiones. Recibe `M x y`, `E n` y `D` por serie a 115200 |
| `seguir.py` / `seguir.command` | Cámara: detecta caras (YuNet), ve quién habla (MediaPipe), reconoce (SFace + ropa), duerme y despierta, y tiene el escaneo de caras |
| `hablar.py` / `hablar.command` | Voz: Whisper, Claude, voz de Piper y boca en pantalla (pygame) |
| `cabeza/*.py` | Modelos 3D y cortes láser (CadQuery) |
| `servidor.py` / `pagina.command` | Servidor local de la página: enciende y apaga el robot, y pasa la boca y la cámara en vivo al panel |
| `web/` | Página de la entrega (`web/armar.py` arma las imágenes y descargas) |

`seguir.py` y `hablar.py` se comunican por UDP (puertos 47800 y 47801) y con archivos de aviso (`durmiendo`, `saludar`, `decir`, `escaneando`).

## Instalación (macOS con Apple Silicon)

```bash
uv venv .venv --python 3.12 && uv pip install -p .venv -r requisitos.txt
./descargar_modelos.sh
echo "sk-ant-..." > clave_anthropic.txt   # tu clave de la API de Anthropic (no se sube)
```

Para cargar el Arduino, usa `cargar_arduino.command`. Necesita `arduino-cli` en `~/.local/bin`.

Para usarlo, abre `seguir.command` y después `hablar.command`. Cada uno cierra solo la copia anterior que haya quedado abierta.

**Teclas en la ventana de la cámara:**
- **Escanear cara** (botón) o **R**: registra una cara con permiso de la persona.
- **1–9**: expresiones.
- **w** / **s**: suben o bajan la mirada.
- **q**: salir.

**Teclas en la ventana de la boca:**
- **F**: pantalla completa.
- **M**: silenciar.
- **S**: subtítulos.
- **U**: deslizable del umbral de voz.
- **Esc**: salir.

## Privacidad

Las caras son datos biométricos:
- Solo se guardan si la persona dice que sí.
- Quedan solo en este computador (`caras_conocidas.json`, `personas.json`).
- Se borran cuando la persona pide que la olviden.

Ninguno de esos archivos, ni la clave de la API, entra al repositorio (ver `.gitignore`).

## Créditos

- Mecanismo de ojos: [EyeMech ε3.2](https://github.com/will-cogley/EyeMech_Epsilon), de Will Cogley.
- Conversación: Claude, de Anthropic.
- Visión: OpenCV (YuNet, SFace) y MediaPipe.
- Voz a texto: Whisper (MLX en Mac, faster-whisper en Windows).
- Texto a voz: [Piper](https://github.com/OHF-Voice/piper1-gpl), voz `es_MX-claude-high` (Apache 2.0).
