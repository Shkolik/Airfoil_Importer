# Airfoil Importer - FreeCAD Macro

Import Selig-format (UIUC) airfoil `.dat` files as BSpline-based wires in
FreeCAD.

## Installation

1. Copy `Airfoil_Importer.FCMacro` and the `Airfoil_Importer_UI_Files/` folder
   into FreeCAD's `Macro/` directory (on most systems this is under
   `%APPDATA%/FreeCAD/Macro/` on Windows or `~/.FreeCAD/Macro/` on Linux/macOS).

```
Macro/
├── Airfoil_Importer.FCMacro
└── Airfoil_Importer_UI_Files/
    └── Airfoil_Importer.svg
```

2. In FreeCAD: **Macro → Macros… → Airfoil_Importer → Execute**.

## Usage

1. Run the macro — a modal dialog appears.
2. **Browse** to select a `.dat` file in Selig format.
3. Choose **Orientation** (XY / XZ / YZ).
4. Optionally check **Split airfoil** to separate upper/lower surfaces.
5. Select **Mode**:
   - **Unit length** — chord = 1 mm, airfoil as-is from the `.dat` file.  
   ![Unit length mode](images/unit_dialog.png) 
   - **Scaled** — enter **Chord length** and optionally **Trim trailing edge**
     with a desired **TE thickness** in mm.  
   ![Scaled length mode](images/scale_dialog.png)
6. Click **Import**.

On success the airfoil appears as a `Part::Feature` containing a wire in the
active document. On error the dialog stays open, shows the error in a
collapsible panel, and prints it to the **FreeCAD Console** — you can correct
the data and retry.

## Selig format

A minimal `.dat` file looks like:

```
NACA 2412
1.00000  0.00000
0.95000  0.04620
...
0.00000  0.00000
...
0.95000 -0.04620
1.00000  0.00000
```

- First data line = airfoil name.
- Subsequent lines = ``x  y`` coordinate pairs (whitespace-separated).
- Lines starting with ``#`` are ignored.
- A minimum of 3 points is required.

## License

LGPL 2.1+ — see the copyright header in `Airfoil_Importer.FCMacro`.
