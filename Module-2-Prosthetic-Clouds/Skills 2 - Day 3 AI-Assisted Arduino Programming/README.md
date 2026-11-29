# Day 3 — AI-Assisted Arduino Programming

**RC15 Skills · Prosthetic Clouds · 2026/27 · Four-hour workshop**

On Day 1, we learned to control a single LED and explored programming fundamentals. Today we move from a single LED to a 12 × 8 matrix: first by hand coding, then by collaborating with an LLM, and finally by exploring how AI can interact with programming tools directly.

**The objective is not to avoid programming. It is to understand the mechanism, explore its creative potential and develop judgement about the code we create.** This workshop is self-contained; a working Day 2 logger is not required.

## Learning outcomes

- Address individual pixels, generate frames and animate patterns using arrays, loops and functions.
- Discuss creative intentions with an LLM before requesting code; generate, test and refine a working sketch.
- Understand how programmable light can extend to wearable surfaces.
- Compare conversational coding, Arduino CLI and MCP-assisted workflows.

## Workshop structure

| Elapsed time | Activity |
| --- | --- |
| 00:00–01:15 | Part 1 — Hand coding the LED matrix |
| 01:15–02:15 | Part 2 — Creative coding with AI |
| 02:15–02:30 | Break |
| 02:30–02:45 | Part 3 — From the matrix to the wearable |
| 02:45–04:00 | Part 4 — Conversational coding, CLI and MCP |

**Bring:** Arduino Uno R4 WiFi, USB-C data cable, computer with Arduino IDE 2.x and access to an LLM. No external LED hardware or fabric is required. MCP installation is optional for students; the tutor prepares a working demonstration.

---

# Part 1 — Hand Coding the LED Matrix (75 minutes)

The Uno R4 WiFi has 96 red LEDs arranged in 12 columns and 8 rows. Think of it as a small monochrome display. A pixel can be on (1) or off (0). A frame is the complete image at a particular moment. The Arduino_LED_Matrix library handles the hardware connections; our code controls the image. We use its bitmap interface rather than packed hexadecimal frames so that the relationship between code and image is visible.

Select Arduino Uno R4 WiFi in the IDE, connect the board and upload each sketch separately. No external wiring is needed. Work through the examples without AI first. Save each working sketch in its own folder. References: [official LED matrix tutorial](https://docs.arduino.cc/tutorials/uno-r4-wifi/led-matrix/) · [LED matrix editor](https://ledmatrix-editor.arduino.cc/).

The coordinate origin is the upper-left corner. Valid indices are y = 0–7 and x = 0–11. Always address pixels as `frame[y][x]`; accessing a position outside the array can cause unpredictable behaviour. The matrix library's `renderBitmap(frame, 8, 12)` transfers the image to the display. Changing an array value alone does not update the physical LEDs.

### 001 — Hello Matrix

**Concept:** A pixel is one addressable position in a grid. The onboard matrix has 8 rows and 12 columns.

![Hello Matrix — illustrated 12 by 8 LED matrix](images/matrix-1.svg)

```cpp
// Include the library and create the matrix object
#include <Arduino_LED_Matrix.h>
#include <string.h>
ArduinoLEDMatrix matrix;

// Declare and initialise global variables
byte frame[8][12] = {};  // All pixels initially off

// Setup: runs once when the board starts or resets
void setup() {
  matrix.begin();  // Initialise the LED matrix
  frame[3][5] = 1;  // Row 3, column 5
  matrix.renderBitmap(frame, 8, 12);
}

// Loop: runs repeatedly while the board is powered
void loop() {
  // Nothing to repeat: the displayed frame remains visible.
}
```

**Try it:** Move the pixel to each corner. What happens if you exchange row and column?

### 002 — Drawing with Pixels

**Concept:** A two-dimensional array stores a complete image. The first index is the row (y); the second is the column (x). Both start at zero.

![Drawing with Pixels — illustrated 12 by 8 LED matrix](images/matrix-2.svg)

```cpp
// Include the library and create the matrix object
#include <Arduino_LED_Matrix.h>
#include <string.h>
ArduinoLEDMatrix matrix;

// Declare and initialise global variables
byte frame[8][12] = {
  {0,0,0,0,0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0,0,0,0,0},
  {0,0,0,1,0,0,0,0,1,0,0,0},
  {0,0,0,0,0,0,0,0,0,0,0,0},
  {0,0,0,1,0,0,0,0,1,0,0,0},
  {0,0,0,0,1,1,1,1,0,0,0,0},
  {0,0,0,0,0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0,0,0,0,0}
};

// Setup: runs once when the board starts or resets
void setup() {
  matrix.begin();  // Initialise the LED matrix
  matrix.renderBitmap(frame, 8, 12);  // Display the complete image
}

// Loop: runs repeatedly while the board is powered
void loop() {
  // The image is static.
}
```

**Try it:** Draw your own symbol using only 0 and 1. Try a letter or an abstract motif.

### 003 — Drawing with Loops

**Concept:** Nested loops let us visit every pixel. The outer loop selects a row; the inner loop selects a column.

![Drawing with Loops — illustrated 12 by 8 LED matrix](images/matrix-3.svg)

```cpp
// Include the library and create the matrix object
#include <Arduino_LED_Matrix.h>
#include <string.h>
ArduinoLEDMatrix matrix;

// Declare and initialise global variables
byte frame[8][12] = {};  // All pixels initially off

// Setup: runs once when the board starts or resets
void setup() {
  matrix.begin();  // Initialise the LED matrix
  // Generate a checkerboard using a mathematical rule
  for (int y = 0; y < 8; y++) {
    for (int x = 0; x < 12; x++) {
      frame[y][x] = (x + y) % 2;
    }
  }
  matrix.renderBitmap(frame, 8, 12);
}

// Loop: runs repeatedly while the board is powered
void loop() {
  // The generated pattern is static.
}
```

#### The modulo operator (%) — repetition and wrapping around

The modulo operator `%` returns the remainder after integer division (for the non-negative numbers used here).

| Expression | Result |
| --- | --- |
| `0 % 2` | 0 |
| `1 % 2` | 1 |
| `2 % 2` | 0 |
| `3 % 2` | 1 |
| `4 % 2` | 0 |

Notice how the results alternate between 0 and 1. In our checkerboard, `(x + y) % 2` uses the sum of the row and column indices to decide whether each LED is on or off. Moving one pixel horizontally or vertically changes that sum by one, so neighbouring pixels alternate.

**Watch: The Modulo Operator with Golan Levin — The Coding Train**

[![The Modulo Operator with Golan Levin — video thumbnail](https://img.youtube.com/vi/r5Iy3v1co0A/hqdefault.jpg)](https://www.youtube.com/watch?v=r5Iy3v1co0A)

[Watch on YouTube](https://www.youtube.com/watch?v=r5Iy3v1co0A) · [Tutorial page](https://codingtrain.github.io/website-archive/GuestTutorials/006-golan-levin-modulo-operator)

Golan Levin explores the creative possibilities of modulo using Processing and p5.js. Although the examples use a different programming environment, the mathematical principle is the same in Arduino.

**Try it:** Replace the rule with x % 2 or y % 2. Can you make a diagonal using x == y?

### 004 — Making Things Move

**Concept:** Animation is a repeated change of state. Clear the previous frame, draw the next position, display it, and wait.

![Making Things Move — illustrated 12 by 8 LED matrix](images/matrix-4.svg)

```cpp
// Include the library and create the matrix object
#include <Arduino_LED_Matrix.h>
#include <string.h>
ArduinoLEDMatrix matrix;

// Declare and initialise global variables
byte frame[8][12] = {};  // All pixels initially off
int x = 0;  // Current horizontal position

// Setup: runs once when the board starts or resets
void setup() {
  matrix.begin();  // Initialise the LED matrix
  // The matrix is ready for animation.
}

// Loop: runs repeatedly while the board is powered
void loop() {
  memset(frame, 0, sizeof(frame));  // Clear all pixels
  frame[3][x] = 1;                  // Draw the current position
  matrix.renderBitmap(frame, 8, 12);
  delay(120);                       // Hold this frame briefly
  x = (x + 1) % 12;                 // Advance and wrap to zero
}
```

#### Using modulo to wrap around

`x = (x + 1) % 12;` increases the horizontal coordinate by one and keeps it within the twelve valid column indices (0–11).

| Current x | x + 1 | (x + 1) % 12 |
| --- | --- | --- |
| 9 | 10 | 10 |
| 10 | 11 | 11 |
| 11 | 12 | 0 |
| 0 | 1 | 1 |

When the pixel reaches the last column, it returns to the first. Without this wrap-around, the program would eventually access a position outside the array. For vertical movement, use modulo 8 instead, because the matrix has eight rows.

**Try it:** Change the speed. Move vertically instead. Try making two pixels travel in opposite directions.

### 005 — Frames and Animation

**Concept:** A sequence of stored images is a frame-by-frame animation. Here two frames alternate; the function copies the selected frame into our display buffer.

![Frames and Animation — illustrated 12 by 8 LED matrix](images/matrix-5.svg)

```cpp
// Include the library and create the matrix object
#include <Arduino_LED_Matrix.h>
#include <string.h>
ArduinoLEDMatrix matrix;

// Declare and initialise global variables
byte frame[8][12] = {};  // All pixels initially off
const byte images[2][8][12] = {
  {
    {0,0,0,0,0,0,0,0,0,0,0,0},
    {0,0,0,0,0,0,0,0,0,0,0,0},
    {0,0,0,0,0,0,0,0,0,0,0,0},
    {0,0,0,1,1,1,1,1,1,0,0,0},
    {0,0,0,1,1,1,1,1,1,0,0,0},
    {0,0,0,0,0,0,0,0,0,0,0,0},
    {0,0,0,0,0,0,0,0,0,0,0,0},
    {0,0,0,0,0,0,0,0,0,0,0,0}
  },
  {
    {0,0,0,0,0,0,0,0,0,0,0,0},
    {0,0,0,0,0,1,1,0,0,0,0,0},
    {0,0,0,0,0,1,1,0,0,0,0,0},
    {0,0,0,0,0,1,1,0,0,0,0,0},
    {0,0,0,0,0,1,1,0,0,0,0,0},
    {0,0,0,0,0,1,1,0,0,0,0,0},
    {0,0,0,0,0,1,1,0,0,0,0,0},
    {0,0,0,0,0,0,0,0,0,0,0,0}
  }
};
int index = 0;

// Setup: runs once when the board starts or resets
void setup() {
  matrix.begin();  // Initialise the LED matrix
  // The animation starts in loop().
}

// Loop: runs repeatedly while the board is powered
void loop() {
  showFrame(index);
  delay(300);
  index = (index + 1) % 2;  // Alternate between two frames
}
// Custom function: copy and display one stored frame
void showFrame(int n) {
  for (int y = 0; y < 8; y++) {
    for (int x = 0; x < 12; x++) {
      frame[y][x] = images[n][y][x];
    }
  }
  matrix.renderBitmap(frame, 8, 12);
}
```

**Modulo revisited:** `index = (index + 1) % 2;` cycles through the two stored frames (0, 1, 0, 1, ...). The same operator has now been used to create a spatial pattern, wrap a moving coordinate and repeat an animation.

**Try it:** Design two new frames. Add a third frame and update both the array size and the wrap value.

### 006 — Randomness

**Concept:** A procedural animation calculates its frames instead of storing them. Random numbers introduce variation; a probability controls density.

![Randomness — illustrated 12 by 8 LED matrix](images/matrix-6.svg)

```cpp
// Include the library and create the matrix object
#include <Arduino_LED_Matrix.h>
#include <string.h>
ArduinoLEDMatrix matrix;

// Declare and initialise global variables
byte frame[8][12] = {};  // All pixels initially off
int density = 25;  // Percentage chance of each pixel being lit

// Setup: runs once when the board starts or resets
void setup() {
  matrix.begin();  // Initialise the LED matrix
  // Initialise the display; no stored images are needed.
}

// Loop: runs repeatedly while the board is powered
void loop() {
  for (int y = 0; y < 8; y++) {
    for (int x = 0; x < 12; x++) {
      frame[y][x] = random(100) < density;  // 0 or 1
    }
  }
  matrix.renderBitmap(frame, 8, 12);
  delay(150);
}
```

#### Controlling randomness with density

The function `random(100)` generates a pseudo-random integer between 0 and 99. We compare this number with the variable `density`, which acts as a threshold.

For example, if `density = 25`, any random number below 25 switches the pixel on. All other numbers switch it off. We can express this using the familiar `if` and `else` structure:

```cpp
int r = random(100);

if (r < density) {
  frame[y][x] = 1;
} else {
  frame[y][x] = 0;
}
```

In C/C++, the Boolean values `true` and `false` convert to 1 and 0 respectively. We can therefore write the same operation in a single line:

```cpp
frame[y][x] = random(100) < density;
```

The nested loops make a new random choice for each of the 96 pixels. A density of 25 gives each pixel a 25% chance of being illuminated — approximately 24 LEDs on average, but not necessarily exactly 24 in every frame. Lower densities produce sparse patterns; higher densities produce denser ones.

We are no longer designing individual images, but **designing the rules that generate them**.

Further reading (optional): [Daniel Shiffman — The Nature of Code: Randomness](https://natureofcode.com/random/).

**Try it:** Try density values of 5, 50 and 90. Change the delay. Can you make the density change gradually?

**Looking back:** Stored frames and procedural rules are two different ways of creating animation. Both ultimately produce a grid of pixel values. The simple delays used here are appropriate for a standalone display; later, when combining animation with sensing, we may need non-blocking timing.

---

# Part 2 — Creative Coding with AI (60 minutes)

## Think → Discuss → Specify → Code → Test → Reflect

An LLM can generate code quickly. But compiling successfully does not mean a program behaves as intended.

1. **Think:** What do you want the device to do? Sketch the behaviour.
2. **Discuss:** Ask the LLM about alternative approaches, assumptions and constraints.
3. **Specify:** Define the board, inputs, outputs, timing and criteria for success.
4. **Code:** Request a small working version before adding complexity.
5. **Test:** Upload to the *physical* Arduino and observe the result.
6. **Reflect:** Compare intention with observation and decide what to change.

**Rule for the opening conversation:** Do not request code yet. First explore the problem and its possibilities.

### Example conversation

> I am using an Arduino Uno R4 WiFi with its built-in 12 × 8 LED matrix. I want to create a moving light pattern that feels like a wave travelling across a surface. Before writing code, help me explore three possible visual behaviours. Explain how each might work, which parameters I could control, and how I could test the result on the board.

Notice that this establishes the **hardware**, **creative intention** and **stage of work**.

### Keep your judgement

LLMs may invent library functions, confuse Arduino boards or propose hardware that is not connected. Verify unfamiliar claims using the board documentation and library examples. Treat generated code as a proposal, not as an authority.

---

## Develop your own generative behaviour

Start with one of your working Part 1 sketches. Share it with the LLM, explain what you understand, and discuss possible transformations before asking for code.

| Creative coding idea | Starting point |
| --- | --- |
| [Cellular automata](https://natureofcode.com/cellular-automata/) | Pixels change according to their neighbours |
| Mathematical waves | Calculate a moving line using a sine function |
| [Random walkers](https://natureofcode.com/random/) | A point takes a random step each frame |
| [Particle systems](https://natureofcode.com/particles/) | Several points move independently |
| Noise patterns | Gradually changing values produce coherent variation |
| Emergent behaviour | Simple local rules produce complex collective patterns |

Choose one behaviour. Ask the LLM for three interpretations, then agree on a minimal implementation for the onboard matrix. Specify speed, direction, density, edge behaviour and what would count as success. Keep parameters easy to change. Upload, observe, describe the actual result and refine one aspect at a time. Keep your last working version before each major change.

**Deliverable:** One working AI-assisted animation, its starting sketch, a short specification and evidence of testing. Explain one design decision and one technical limitation.

## Optional challenge — Design a visual language

Imagine your Arduino needs to communicate three states without text:

1. **Ready:** powered on and waiting.
2. **Recording:** actively collecting information.
3. **Attention:** something requires a response.

Design a distinct animation for each. Think about recognisability, not simply visual complexity.

### Step 1 — Specify

| Question | Example |
| --- | --- |
| Hardware? | Uno R4 WiFi onboard 12 × 8 matrix |
| States? | Ready, recording, attention |
| Visual behaviours? | Slow pulse, travelling line, repeating alert |
| Adjustable parameters? | Speed, repetition, spatial distribution |
| Test? | Can another student distinguish the three states? |

### Step 2 — Generate and inspect

Ask for a sketch organised into small functions, for example `showReady()`, `showRecording()` and `showAttention()`. Request comments explaining the visual logic. Check that the generated code uses the correct board and matrix library.

### Step 3 — Observe and refine

Upload the sketch. Describe **what actually happened** to the LLM. A photo or short video can help. Request focused revisions: for example, “Keep the recording animation but make the movement less regular.”

### Step 4 — Document

Save the sketch and record:

- The original visual intention.
- The main changes made during your conversation.
- One decision **you** made.
- One limitation or unresolved question.

# Part 3 — From the Matrix to the Wearable (15 minutes)

**This is a discussion chapter, not an additional hardware exercise.** Today we only program the onboard matrix. The same ideas can, however, extend to much larger, coloured and spatially distributed systems.

### External LED matrices and strips

Commercially available matrices and individually addressable RGB strips (such as WS2812-family devices) offer colour, more pixels and flexible physical arrangements. They can create gradients, travelling signals, distributed animations and generative fields.

They also introduce new design requirements: power supply, voltage, current draw, wiring, layout and libraries. **A large LED array must not be powered directly from an Arduino output pin.**

### LEDs integrated into fabric

LEDs can be sewn, attached or embedded in textiles, becoming part of a wearable surface rather than a conventional screen. Folds, diffusion, movement and the distance between LEDs affect how the pattern is perceived.

This creates a bridge to **Arantza's textile workshop**. Imagine:

- A signal travelling across a garment.
- A pulse responding to physiological measurements.
- A distributed light field changing as a textile moves.
- Patterns that communicate between the wearer and the surrounding environment.

The purpose is to begin thinking of **light as programmable information and as a material of spatial design**.

---


See [Day 1 — Responsive Textiles and Wearable Technologies](../Skills%202%20-%20Day%201%20Arduino%20Coding/README.md#responsive-textiles-and-wearable-technologies) for material and design precedents.

# Part 4 — From Conversational to Agentic Programming (75 minutes)

## A — Conversational coding: discussion and manual code transfer

In today's exercises, the workflow is:

```mermaid
flowchart LR
    S["Student"] --> L["LLM conversation"]
    L --> C["Suggested code"]
    C --> I["Arduino IDE"]
    I --> B["Physical board"]
    B --> S
```

The student evaluates suggestions, uploads the code and observes the hardware. Use the same working LED matrix sketch from Parts 1–2 for all three workflows so that we compare the programming methods rather than different hardware. Allow 15 minutes for this manual workflow, 30 minutes for CLI and 30 minutes for MCP.

**Tool calling** lets an AI assistant request actions through connected tools. An **agentic workflow** may combine steps such as reading project files, editing code, running a build and interpreting diagnostics.

**MCP (Model Context Protocol)** is one way to connect AI applications to external tools and information. MCP does not itself guarantee that an assistant can compile, upload or control an Arduino. Those capabilities depend on the actual connected tools and their permissions.

```mermaid
flowchart LR
    S["Student: intention and approval"] --> A["AI assistant"]
    A --> T["Connected tools"]
    T --> D["Files, build and diagnostics"]
    D --> S
    S --> P["Physical test and judgement"]
```

### Reflect

- When did AI make it possible to attempt something more ambitious?
- When did it introduce unnecessary complexity?
- Which parts of the generated code do you understand?
- What did you learn only by testing the physical Arduino?
- Which actions would you allow an agent to perform automatically, and which should require your approval?

## B — Arduino CLI: From the IDE to the Command Line

### What is Arduino CLI?

**CLI** stands for *Command-Line Interface*. Arduino CLI is an official Arduino tool for managing boards and libraries, compiling sketches, uploading programs and reading serial output. Instead of clicking buttons in the Arduino IDE, we type commands into a terminal.

**Arduino CLI is not a code editor.** We still write our Arduino program in a `.ino` file using an editor such as Arduino IDE, VS Code or even Notepad. The CLI takes that source code, compiles it for a particular board and uploads the resulting program. It can also create an empty sketch, but it does not provide an environment for editing code.

| Tool | What it does |
| --- | --- |
| **Code editor** | Create and change the `.ino` source file |
| **Arduino CLI** | Install board support, compile, upload and monitor |
| **Arduino board** | Run the uploaded program |

The Arduino IDE combines editing and build/upload operations in one graphical application. Arduino CLI exposes the latter operations as commands. This is useful for repeatable workflows, scripts and AI assistants connected to suitable tools.

### Why PowerShell?

On Windows, we will use **PowerShell**, a terminal and scripting environment. A *shell* accepts a command, starts the requested program and displays its output. PowerShell is **not** part of Arduino CLI: the CLI also works in Windows Command Prompt, macOS Terminal and Linux shells.

For example:

```powershell
arduino-cli version
```

Here `arduino-cli` is the program and `version` is the operation we ask it to perform. PowerShell displays the result.

### Installing Arduino CLI on Windows

In PowerShell, enter:

```powershell
winget install --id ArduinoSA.CLI -e
```

**Why this command?** `winget` is Windows Package Manager: it installs software from a package catalogue. `install` requests an installation; `--id ArduinoSA.CLI` identifies the package; and `-e` requires an exact identifier match. This is more repeatable than manually downloading and placing executable files. If `winget` is unavailable, use the [official Arduino CLI installation instructions](https://docs.arduino.cc/arduino-cli/installation/).

Open a **new PowerShell window** after installation and check:

```powershell
arduino-cli version
```

If Windows cannot find `arduino-cli`, check whether the executable's directory is on the **PATH**—the list of folders Windows searches when you type a program name.

### Essential commands

| Command | Purpose |
| --- | --- |
| `arduino-cli help` | Show commands and help |
| `arduino-cli version` | Check the installation |
| `arduino-cli core update-index` | Refresh the board-platform catalogue |
| `arduino-cli core install arduino:renesas_uno` | Install Uno R4 board support |
| `arduino-cli core list` | List installed board platforms |
| `arduino-cli board list` | Find connected boards and ports |
| `arduino-cli sketch new MySketch` | Create a folder with a starter `.ino` file |
| `arduino-cli compile` | Compile source code and report errors |
| `arduino-cli upload` | Upload a compiled sketch to the board |
| `arduino-cli lib search <name>` | Search for a library |
| `arduino-cli lib install <name>` | Install a library |
| `arduino-cli monitor` | Read serial output |

Use `arduino-cli <command> --help` to explore a command's arguments.

### Practical exercise — Compile and upload without the IDE

**1. Prepare the tool and board support:**

```powershell
arduino-cli version
arduino-cli core update-index
arduino-cli core install arduino:renesas_uno
arduino-cli board list
```

Connect the **Uno R4 WiFi** with a USB data cable. Note the port shown by `board list` (for example, `COM6`).

**2. Create a sketch:**

```powershell
arduino-cli sketch new MyFirstSketch
```

Open `MyFirstSketch/MyFirstSketch.ino` in your preferred text editor. Copy your working Part 1 matrix sketch into it. If you want to observe serial output too, add `Serial.begin(9600);` in setup and a short diagnostic message in loop.

**3. Compile the sketch:**

```powershell
arduino-cli compile --fqbn arduino:renesas_uno:unor4wifi MyFirstSketch
```

The **FQBN** (*Fully Qualified Board Name*) identifies the target board. Here it is `arduino:renesas_uno:unor4wifi`. Compilation checks the code and builds a program for that hardware; it does **not** upload anything.

**4. Upload the sketch:**

```powershell
arduino-cli upload -p COM6 --fqbn arduino:renesas_uno:unor4wifi MyFirstSketch
```

Replace `COM6` with your actual port. Uploading transfers the program to the physical board.

**5. Observe the result:**

```powershell
arduino-cli monitor -p COM6 -c baudrate=9600
```

If you added serial diagnostics, the board should print those messages. Otherwise observe the matrix directly. Close any other Serial Monitor before opening this one; the port may not be shareable. Use **Ctrl+C** to stop monitoring.

**Try it:** Change an animation parameter in your editor. What must you do before the board runs the new version? Then deliberately introduce a small syntax error, compile again and read the diagnostic message.

### Why this matters for AI and MCP

The sequence is now explicit:

**Editor → Arduino CLI compile → Arduino CLI upload → Physical board**

An AI assistant with **file-editing tools** could modify the sketch. With an appropriate **command-execution tool**, it could request a CLI compilation, inspect compiler errors and propose a correction. An MCP server is one possible way to expose these capabilities to an AI application. The CLI itself does not generate code, and an LLM does not automatically have permission to run commands or upload to hardware.

In the following demonstration, we use this distinction to understand what the AI assistant does, what the tools do and what still requires human observation and approval.

## C — Arduino MCP: Prepared demonstration (Windows)

**The installation is optional for students.** The tutor should configure and test this on a Windows demonstration computer *before class*. The regular Arduino IDE workflow remains available to everyone, including students without an MCP-compatible desktop AI client.

### What the tools do

- **Arduino CLI:** Compiles, uploads and manages Arduino boards from PowerShell instead of using IDE buttons.
- **Arduino MCP server:** Exposes selected CLI and serial operations as tools to an AI application.
- **MCP-compatible desktop client:** Allows the assistant to request those operations. A browser-only chat session is not sufficient for this particular local setup.

The example below uses the third-party [HardwareMCP Arduino MCP Server](https://github.com/hardware-mcp/arduino-mcp-server). It is **not an official Arduino product** and has not yet been classroom-tested.

### Windows preparation (tutor / optional student appendix)

**1. Install Arduino CLI.** In PowerShell:

```powershell
winget install --id ArduinoSA.CLI -e
```

If this package is unavailable, download the Windows binary from the [official Arduino CLI installation guide](https://docs.arduino.cc/arduino-cli/installation/), extract it, and add its directory to the Windows PATH. Open a **new** PowerShell window:

```powershell
arduino-cli version
arduino-cli core update-index
arduino-cli core install arduino:renesas_uno
arduino-cli board list
```

Connect the Uno R4 WiFi by USB and note its port (for example `COM6`). The board identifier (FQBN) is `arduino:renesas_uno:unor4wifi`.

**2. Verify the CLI without AI.** Use a copy of a working sketch in its own folder:

```powershell
arduino-cli compile --fqbn arduino:renesas_uno:unor4wifi "C:\ArduinoDemo\MatrixDemo"
arduino-cli upload -p COM6 --fqbn arduino:renesas_uno:unor4wifi "C:\ArduinoDemo\MatrixDemo"
```

Replace `COM6` with the detected port. If compilation fails, resolve missing libraries or sketch errors **before** adding MCP.

**3. Install Node.js LTS** from [nodejs.org](https://nodejs.org/) (the server requires Node.js 20 or later). Restart PowerShell and verify:

```powershell
node --version
npm --version
npm install -g arduino-mcp-server
```

**4. Configure Claude Desktop (example local MCP client).** Install Claude Desktop for Windows, then open `%APPDATA%\Claude\claude_desktop_config.json` in a text editor. Add or merge the following configuration:

```json
{
  "mcpServers": {
    "arduino": {
      "command": "npx.cmd",
      "args": ["-y", "arduino-mcp-server"],
      "env": {
        "ARDUINO_CLI_PATH": "arduino-cli",
        "ARDUINO_SKETCH_ROOT": "C:\\ArduinoDemo"
      }
    }
  }
}
```

The `npx.cmd` executable is used for Windows. If the client cannot find `npx.cmd` or `arduino-cli`, locate them with `where.exe npx` and `where.exe arduino-cli` in PowerShell, then configure the absolute executable paths. Restart Claude Desktop after editing the configuration.

**5. Demonstrate the connection.** Ask the assistant to:

1. Check whether Arduino CLI is available and list connected boards.
2. Compile the prepared matrix sketch.
3. Show any compiler diagnostics and propose a minimal correction.
4. **Ask permission before uploading** the sketch to the connected Uno R4 WiFi.
5. Upload and observe the physical LED animation.

Close Arduino IDE's Serial Monitor before opening a serial session through MCP, as two programs may not be able to use the same COM port simultaneously.

**Troubleshooting:** Check PATH, COM port, correct board core, JSON syntax, sketch folder location, and whether another program is using the serial port. Do not let individual installation problems interrupt the core LED matrix workshop.

### Timing for the MCP demonstration (30 minutes)

| Time | Activity |
| --- | --- |
| 5 minutes | Explain Arduino CLI, MCP and the local client |
| 15 minutes | Live demonstration: inspect → compile → correct → approve upload |
| 10 minutes | Discuss what an agent can automate, what still requires judgement, and optional installation |

**Teacher preparation:** Rehearse the entire workflow on the actual Windows demonstration computer and Uno R4 WiFi. Have a working sketch, a deliberately small compiler error, a known COM port and the Arduino IDE fallback ready. These installation instructions are a **proposed setup**, not a verified report of a successful classroom test.

---

## Before leaving

Save your final sketch, specification and evidence of testing. Keep your original hand-coded sketch so you can compare versions and restore a working system.

**Central lesson:** AI can accelerate experimentation, but design intention, technical understanding and critical judgement remain yours.

---

## Further reading and optional extensions

- [Arduino Uno R4 WiFi documentation](https://docs.arduino.cc/hardware/uno-r4-wifi/)
- [Arduino LED matrix tutorial](https://docs.arduino.cc/tutorials/uno-r4-wifi/led-matrix/)
- [Arduino language reference](https://docs.arduino.cc/language-reference/)
- Earlier **Design to Fabrication** tutorials in this repository cover Arduino/Python/Grasshopper connections, OSC, fabrication and PCB design. These remain reference material rather than required exercises for today's workshop.

---

# Appendix A — Add an LED Status Display to the Day 2 Logger

**Optional extension · approximately 90 minutes · requires a working Day 2 logger**

## The brief

On Day 2, we built a data logger with a GSR sensor, GPS receiver and SD card. In this optional extension, add a **visual status interface** using the Uno R4 WiFi's onboard **12 × 8 LED matrix**.

The display must reflect what the logger is **actually doing**. It is not a decorative animation running independently of the sensors and SD card. Keep the existing logger working, including its CSV output.

### Required states

| State | Trigger in the program | Visual intention |
| --- | --- | --- |
| **Waiting for GPS** | SD card initialised, but no valid GPS fix | A calm, repeating pulse |
| **Recording** | GPS fix available and the latest SD write succeeded | A travelling line or wave |
| **SD error** | SD initialisation fails, or a data write fails | An unmistakable warning pattern |

**Priority:** SD error overrides other states. If the SD card is healthy but the GPS fix is lost, return to Waiting. Only show Recording after a successful write, not merely because a GPS fix exists.

These are starting points for the visual language: you may design different animations, provided the three states are clearly distinguishable.

## Stage 1 — Understand the existing code (15 minutes)

Open your **working Day 2 sketch** and locate:

- `readGPS()`: where does the program determine whether a valid GPS fix is available?
- `saveData()`: how can it report that a CSV write succeeded or failed?
- `setup()`: where is SD card initialisation checked?
- `loop()`: where should the status display be updated?

Discuss this with the LLM **without requesting code**:

> I have a working Arduino Uno R4 WiFi data logger with GSR, GPS and SD card modules. I want to add a status display on the onboard 12 × 8 LED matrix. Before generating code, identify where my existing sketch determines GPS validity and SD write success. Suggest how to represent Waiting, Recording and SD Error without disrupting sampling or logging. Preserve the current pins and CSV structure.

Do not assume that a GPS receiver providing serial data means it has a valid **fix**.

## Stage 2 — Specify the interface (15 minutes)

Sketch three patterns on a 12 × 8 grid or describe them in words. Decide:

1. How will each state be visually recognisable?
2. What happens when the state changes?
3. Which state has priority?
4. How frequently must the animation update?

Ask the LLM to propose a **small, separate display module** (for example `updateStatusDisplay()`) and a clear way of representing state. An `enum` such as `WAITING_FOR_GPS`, `RECORDING`, `SD_ERROR` is one possible approach.

## Stage 3 — Implement incrementally (30 minutes)

1. **Start with the Day 2 sketch**, not a rewritten logger.
2. Add the matrix library and initialise it in `setup()`.
3. Implement the three status patterns, initially switching between them with a temporary test variable.
4. Connect the patterns to **real GPS validity and SD success/failure conditions**.
5. Use a **non-blocking animation update**, based on `millis()` or equivalent scheduling, rather than long `delay()` calls. GPS data must still be processed and sensor data logged.

Ask the LLM to explain every change. Preserve the original pin assignments, existing functions and CSV columns. Make one change at a time and compile frequently.

**Important:** A status such as Recording should be based on an actual successful SD write. Decide what should appear before the first successful write; do not invent a success state.

## Stage 4 — Test the whole system (20 minutes)

| Test | Expected result | Evidence |
| --- | --- | --- |
| SD card ready, GPS has no fix | Waiting animation | Observe the matrix |
| Valid GPS fix and confirmed successful CSV write | Recording animation | Observe matrix **and inspect CSV** |
| SD card missing at startup | Error animation | Observe the matrix |
| GPS fix lost after recording | Returns to Waiting | Observe transition |
| Normal operation for several minutes | Animation continues without interrupting logging | Check timestamps and rows in CSV |

**Practical note:** A real GPS fix may be difficult indoors. If so, verify the visual state logic using a **temporary simulated GPS-validity flag**, clearly label this as a simulation, and test with real GPS when reception is available. Do not report a simulated test as a successful GPS test.

If an error occurs, describe the **observed behaviour** and relevant compiler or serial output to the LLM before requesting a fix.

## Stage 5 — Demonstrate and reflect (10 minutes)

Show your three states and explain:

- Which existing functions you changed, and why.
- How the program knows which state to display.
- How the animation avoids blocking GPS reception and SD logging.
- What you tested on real hardware, and what (if anything) was simulated.

**Deliverable:** The modified Arduino sketch, a short state specification, and evidence that the CSV logger still works.

---

# Appendix B — Further Data Logger Extensions (Optional)

These are **optional extensions for students with a functioning logger**. Try them after the workshop if you want to develop the logger further.

- **Continue logging without GPS:** Save GSR readings at a defined interval and mark missing coordinates clearly in the CSV.
- **Improve timing:** Explore a `millis()`-based scheduler to reduce blocking and improve GPS reception while sampling GSR.
- **Your own extension:** Define a new behaviour, specify how it will be tested, and preserve the logger's existing modular structure.
