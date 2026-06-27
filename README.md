# AC-DC Converter PCB  

## 📌 Overview  
This is a **PCB design** for an **AC to DC converter**, created using **KiCad**. This circuit converts **AC voltage** to **DC voltage** using a bridge rectifier and a smoothing capacitor. An LED indicator shows the circuit is powered.

> ⚠️ **Safety:** depending on the AC source this board can carry mains-level voltage. Treat it as live and do not handle it while powered.

## 🛠️ Specifications  
- **Input Voltage**: AC (e.g., 220V to 12V AC)  
- **Output Voltage**: DC (after rectification and smoothing)

## 🧾 Bill of Materials
| Component | Value / Part | Qty |
|-----------|--------------|:---:|
| Bridge rectifier diodes | 1N4007 | 4 |
| Smoothing capacitor | 1000 µF | 1 |
| Discharge resistor | 10 kΩ | 1 |
| Indicator LED | — | 1 |
| LED series resistor | 2.2 kΩ | 1 |

> Derived from the design specifications.

## 📂 What's in this repo
- **`Images/`** — rendered schematic, PCB layout, and 3D views
- **`Schematics/`**, **`PCB_Design/`** — exported PNG views of the schematic and layout
- **`Gerber_Files/`** — ready-to-manufacture Gerbers (`Gerber files.zip`)

> Note: this repo ships the rendered **images** and the manufacturing **Gerbers**. The editable KiCad project files (`.kicad_pro` / `.kicad_sch` / `.kicad_pcb`) are not included.

## 🖼️ Preview Images  
| Schematic | PCB Layout | 3D Render |
|-----------|------------|------------|
| ![Schematic](Images/schematic.png) | ![PCB](Images/pcb_layout.png) | ![3D](Images/3d_render.png) |

## 🔧 How to Use  
1️⃣ **Review the design** from the schematic and PCB images in `Images/`.  
2️⃣ **Order the board** by sending `Gerber_Files/Gerber files.zip` to any PCB manufacturer.  
3️⃣ **Assemble** using the Bill of Materials above — and mind the safety note.

## 🔗 Links 
- ⚡ **Project Discussion on LinkedIn**: [LinkedIn](https://www.linkedin.com/posts/ramu-roy-b780382b7_pcbdesign-kicad-actodcconverter-activity-7307368889372274690-bA32?utm_source=social_share_send&utm_medium=android_app&rcm=ACoAAEwAX4wBY70YZ3l58lvkiXtyCZcnWWrfJAA&utm_campaign=copy_link)
- 📺 **Ampnics Tutorial**: [YouTube Playlist](https://youtube.com/playlist?list=PLxgq6Jtu7shQPHqYjKUVa28CmktTzHDLp&si=2TdaJywcDumlzVk_)

## 📜 License  
This project is licensed under the **MIT License** – feel free to use and modify it!
