# ⚡ Circuit Lab

### Build circuits. Learn electronics. Create the future.

> **بسم الله الرحمن الرحيم**

Circuit Lab is a free, web-based circuit builder made for kids ages 6–14 (and curious adults too!). Think of it as your virtual electronics workbench — drag batteries, LEDs, resistors, and sensors onto a realistic breadboard, wire them up, and hit **POWER ON** to watch your circuit come alive.

No downloads. No accounts. No cost. Just open and build.

🌐 **3 Languages:** English · Français · العربية الفصحى (with full right-to-left support)

---

## 🤔 What Can I Do With This?

Imagine you have a real breadboard, a pile of electronic components, and a robot friend named **Sparky** who explains everything. That's Circuit Lab!

You can:

- 🔋 **Build circuits** by dragging parts onto a breadboard and connecting them with colorful wires
- 💡 **Simulate circuits** — press POWER ON and watch LEDs glow, motors spin, buzzers buzz
- 📐 **See 3 views** of the same circuit — Breadboard, Schematic, and PCB (just like real engineers use!)
- 🧊 **3D View** — orbit around your circuit in full 3D with glowing LEDs, realistic wires, and spinning motors
- 📚 **Learn electronics** through interactive lessons with pictures and experiments
- 🏆 **Earn badges** as you learn and build
- 🌙 **Night mode** — turn off the lights and watch only your LEDs shine

---

## 🎮 Three Modes — You Choose!

Circuit Lab has **three modes**. None of them are locked. You can switch between them anytime. They just change how much stuff you see on screen.

### 🌱 Newbie Mode (Ages 6–9)

Perfect if you're just starting out!

- **6 components** visible: Battery, LED, Resistor (we call it "Protector"), Switch, Buzzer ("Beeper"), and Motor
- The breadboard is already placed for you
- Sparky talks a lot and helps you every step of the way
- Big icons, big buttons, easy to tap on a tablet
- When your circuit works, you get confetti! 🎉

> **Tip:** You can always tap "Show all parts" to see everything — nothing is locked!

### 🔭 Explorer Mode (Ages 9–12)

Ready to dig deeper? Explorer mode shows you more.

- **~25 components** including RGB LEDs, temperature sensors, potentiometers (fancy dials!), capacitors, and a 7-segment display
- A toolbar appears at the top with Undo, Redo, Rotate, Delete, and more
- Parts are organized into categories with emoji icons: ⚡💡🔊🎛️🌡️🔌
- Sparky is quieter — he waits for you to ask for help with the 💡 Hint button
- You drag the breadboard onto the workspace yourself

### 🚀 Advanced Mode (Ages 11–14+)

For future engineers and coders!

- **50+ components** including Arduino Uno, OLED displays, servo motors, ultrasonic sensors, and more
- Code editor appears when you place an Arduino (Blocks → Blocks+Code → full C++)
- Serial Monitor for debugging
- Full schematic and PCB editing
- Sparky is silent unless you click "🤖 Ask Sparky"

---

## 🚀 How to Use Circuit Lab

### Step 1: Open It

Just open `index.html` in any web browser. That's it. No installation needed.

You can also host it on GitHub Pages, Netlify, or any web server — it's a single HTML file.

### Step 2: Pick Your Mode

Look at the top-right corner. You'll see three buttons:

| Button | Mode | Best For |
|--------|------|----------|
| 🌱 | Newbie | Ages 6–9, first time |
| 🔭 | Explorer | Ages 9–12, want more |
| 🚀 | Advanced | Ages 11–14+, love challenges |

Click any of them. You can switch anytime!

### Step 3: Build Your First Circuit

Here's how to make an LED light up:

1. **Go to the Build page** — click 🔨 Build in the top navigation
2. **Add a Battery** — find 🔋 Battery in the parts panel on the left. Click it (or drag it onto the workspace)
3. **Add a Resistor** — find ⚡ Resistor and add it the same way
4. **Add an LED** — find 💡 LED and add it
5. **Wire them together** — click a hole on the breadboard, then click another hole. A colored wire appears!
6. **Press ⚡ POWER ON** — the green button at the top right. Watch your LED glow!

> 🤖 **Sparky says:** "Every circuit needs a complete loop! Electricity flows from the battery's + side, through your components, and back to the − side."

### Step 4: Explore the Inspector

Click on any component you've placed. The **Inspector panel** slides open on the right side. Here you can:

- **Change resistance** — slide the Ω slider for resistors
- **Change voltage** — slide the V slider for batteries (1.5V, 3V, 4.5V, 6V, 7.5V, 9V)
- **Change LED color** — click a color swatch to pick red, green, blue, yellow, white, or purple
- **Learn more** — click "📚 Learn about this" to jump to the lesson for that component
- **Delete** — click 🗑 Delete to remove the component

### Step 5: Learn!

Click 📚 **Learn** in the navigation. You'll find lessons organized into modules:

| Module | What You'll Learn |
|--------|------------------|
| ⚡ Electricity Basics | What is electricity, open vs closed circuits, short circuit safety |
| 🔧 Meet the Components | How batteries, LEDs, resistors, and switches work |
| 🧪 Big Ideas | Voltage, current, resistance, Ohm's Law, series vs parallel |
| 🚀 Arduino & Code | Programming with blocks and C++ (Advanced mode) |

Each lesson has:
- A visual concept illustration
- Clear explanations with real-world analogies
- Previous / Next buttons to go through in order (or jump around — your choice!)

### Step 6: Check Your Progress

Click 🏆 **My Lab** to see:

- **📁 My Projects** — your saved circuits (click ➕ to start a new one)
- **🎖 Badges** — achievements you've earned
- **📊 Stats** — how many components and wires you've used
- **📋 Templates** — pre-built circuits you can open and learn from

---

## ⌨️ Keyboard Shortcuts

| Key | What It Does |
|-----|-------------|
| `R` | Rotate selected component 90° |
| `Delete` or `Backspace` | Delete selected component |
| `G` | Toggle grid dots on/off |
| `Escape` | Close the Inspector panel |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |

---

## 🌍 Changing Language

Click the language button in the top-right corner (it shows `EN`, `FR`, or `AR`). Each click cycles to the next language:

- **EN** 🇬🇧 — English
- **FR** 🇫🇷 — Français
- **AR** 🇸🇦 — العربية الفصحى (Modern Standard Arabic)

When you switch to Arabic, the entire layout flips to **right-to-left (RTL)** — menus, text, buttons, everything mirrors automatically. The breadboard and wires stay the same because circuits don't have a reading direction!

---

## 🍞 Understanding the Breadboard

The breadboard is the big beige board in the center of your workspace. Here's how it works:

```
+ + + + + + + + +    ← Red power rail (connects all holes horizontally)
− − − − − − − − −    ← Blue ground rail (connects all holes horizontally)

  1  2  3  4  5  ...   ← Column numbers
a ● ● ● ● ●          ← Rows a–e: each COLUMN is connected vertically
b ● ● ● ● ●             (hole a1 connects to b1, c1, d1, e1)
c ● ● ● ● ●
d ● ● ● ● ●
e ● ● ● ● ●
  ═══ GAP ═══          ← Center gap separates top from bottom
f ● ● ● ● ●
g ● ● ● ● ●          ← Rows f–j: same idea, connected vertically per column
h ● ● ● ● ●
i ● ● ● ● ●
j ● ● ● ● ●

+ + + + + + + + +    ← Another power rail
− − − − − − − − −    ← Another ground rail
```

**Key rules:**

- **Power rails** (red + and blue −) run **horizontally** across the entire board. Use them to distribute power to your components.
- **Main rows** (a–e and f–j) are connected **vertically within each column**. Holes a1 through e1 are all connected. But a1 is NOT connected to a2.
- **The center gap** separates the top half from the bottom half. Row e and row f are NOT connected.

**To wire things:**

1. Click a hole (it turns green and pulses)
2. Click another hole (a colored wire appears connecting them)
3. That's it! The wire carries electricity between those two holes.

---

## 🧊 The 3D View

Click the **🧊 3D** tab in the Build page to see your circuit in three dimensions!

**What you'll see:**

- A **realistic breadboard** on a dark table surface, with holes, power rails (red/blue strips), and the center gap
- Your **components in 3D** — batteries are golden boxes, LEDs are glowing domes, resistors are tiny cylinders laid flat, the Arduino has a USB port, chip, and header pins
- **Wires as curved tubes** that arc above the breadboard in their actual colors
- **Shadows and lighting** from multiple angles, giving everything depth and realism

**Controls:**

| Action | Mouse | Touch |
|--------|-------|-------|
| Rotate | Left-click + drag | One finger drag |
| Zoom | Scroll wheel | Pinch two fingers |
| Pan | Right-click + drag | — |

**Toolbar buttons (bottom of 3D view):**

- **⟲ Reset** — snap the camera back to the default angle
- **↻ Spin** — toggle auto-rotation (the scene slowly spins so you can admire your work!)
- **◇ Wire** — toggle wireframe mode (see through everything — cool for understanding structure)

**Simulation in 3D:**

When you press **⚡ POWER ON**, the 3D view comes alive:

- LEDs **glow with colored light** that illuminates nearby components
- Wires **emit a soft glow** showing current flow
- Motors **spin** in real time
- Arduino's **power LED** lights up green

> 🤖 **Sparky says:** "The 3D view shows what your circuit would look like if you built it for real on your desk!"

---

## 🤖 Meet Sparky

Sparky is your robot companion. He lives in the bar at the bottom of the Build page.

- In **🌱 Newbie mode**: Sparky talks all the time, guides you step by step, and celebrates your wins
- In **🔭 Explorer mode**: Sparky waits quietly. Click **💡 Hint** when you need help
- In **🚀 Advanced mode**: Sparky is silent. Click **🤖 Ask Sparky** for expert help

Sparky speaks all three languages. He uses kid-friendly explanations like:

| Component | Sparky Says |
|-----------|------------|
| Battery | "The heart that pumps electricity" |
| Resistor | "A speed bump for electricity" |
| LED | "A tiny light that only goes one way" |
| Capacitor | "A tiny rechargeable battery" |
| Diode | "A one-way street for electricity" |

---

## 📁 Project Structure

```
circuit-lab/
├── index.html       ← The entire app (single file, ~85KB)
├── icon-512.png     ← Workshop DIY logo
└── README.md        ← You are here!
```

Yes, the whole app is **one HTML file**. No build tools, no npm, no frameworks to install. Just HTML + CSS + JavaScript.

---

## 🖥️ Technical Details

**For parents, teachers, and developers:**

- **Platform:** 100% client-side web app. Runs in any modern browser (Chrome, Firefox, Safari, Edge).
- **No server needed.** Works offline once loaded. Can be saved to desktop or hosted anywhere.
- **No tracking.** No cookies, no analytics, no data collection.
- **No accounts.** Nothing to sign up for. Just open and use.
- **Touch friendly.** Works on tablets and Chromebooks (great for classrooms).
- **Lightweight.** Single HTML file, under 100KB. Loads instantly on slow connections.
- **Accessible.** High contrast dark theme, large touch targets in Newbie mode, keyboard shortcuts, RTL support.

**Design system:**

- Dark navy background (`#020617`) with electric green accents (`#22c55e`)
- Typography: Outfit (display), IBM Plex Mono (code), Noto Kufi Arabic (Arabic)
- Pill-shaped buttons, glass-morphism headers, glowing accents
- Radial gradient backgrounds and animated gradient text
- Workshop DIY brand aesthetic throughout

**Inspired by:**

- [Fritzing](https://fritzing.org/) — 3-view system (Breadboard → Schematic → PCB)
- [Tinkercad Circuits](https://www.tinkercad.com/) — Visual simulation, blocks coding
- [Wokwi](https://wokwi.com/) — Display rendering, Arduino simulation, community

**What we added:** A 4th view — interactive 3D powered by Three.js, with orbit controls, realistic lighting, component shadows, LED point lights during simulation, and wireframe mode.

---

## 🏫 For Teachers

Circuit Lab works great in classrooms! Here are some ideas:

1. **First lesson:** Have students open Circuit Lab in Newbie mode and build the "Hello LED" circuit (battery + resistor + LED)
2. **Group challenge:** Who can make a traffic light circuit with 3 LEDs and proper timing?
3. **Homework:** Explore the Learn section and write about one thing you learned about electricity
4. **Advanced project:** Use Explorer mode to build a circuit with a sensor and explain how it works

No installation required — just share the link or the HTML file. Works on school Chromebooks!

---

## 🤲 Contributing

Circuit Lab is open source and built with love. Contributions are welcome!

**Ways to help:**

- **Translations:** Improve the Arabic or French translations, or add a new language
- **Lessons:** Write new lesson content for the Learn section
- **Components:** Add new component types with SVG graphics
- **Simulation:** Improve the circuit simulation engine
- **Accessibility:** Help make Circuit Lab work better with screen readers
- **Bug reports:** Found something broken? Open an issue!

---

## 📜 License

MIT License — free to use, modify, and share.

---

## 🙏 Credits

Built with 💚 by **Workshop DIY**

A project to make electronics education accessible to every kid, everywhere — in their own language.

> *"If you can drag, you can build."*

---

<div align="center">

**⚡ Circuit Lab** · [Workshop DIY](https://github.com/workshop-diy)

🌱 Newbie · 🔭 Explorer · 🚀 Advanced

🇬🇧 English · 🇫🇷 Français · 🇸🇦 العربية

</div>
