## Opening a virtual desktop
To use GUI interface, you need to open a virtual desktop for `stellar-vis1.princeton.edu` node.

1. Go to https://mystellar.princeton.edu/.
2. From the orange menu bar,
    1. click on "Interactive Apps".
    2. Type number of hours and click "Launch".
    3. Wait until you see "Launch Desktop on Stellar Vis1 node" blue button, and click it.
    4. You are now on the virtual desktop!

See [Princeton Research Computing Knowledge Base](https://researchcomputing.princeton.edu/support/knowledge-base/gui-applications#option1-ondemand) for more information.

## Adding a host profile
A host profile determines, e.g., the number of cores used for parallel computation.
An example host profile for `stellar-vis1` node can be found here: [host_princeton_stellar.xml](https://tigress-web.princeton.edu/~sm69/host_princeton_stellar.xml).
1. Place the host profile to the local directory by
    ```
    $ mv host_princeton_stellar.xml ~/.visit/hosts
    ```
2. Adjust the configuration considering the current load on the cluster (especially `numProcessors`) 

## Using GUI
1. Open a terminal on the virtual desktop (the black square icon next to the firefox icon).
2. Load the required modules:
    ```
    $ module load openmpi/gcc/4.1.0
    $ module load visit/3.1.4
    ```
3. Launch visit by typing `$ vglrun visit`
4. Open a `*.athdf.xdmf` file instead of `*.athdf` file. You will need to turn off "File grouping" to load only one snapshot.
5. A window with the title "Select options for 'stellar-vis1.princeton.edu'" will appear. This reflects the host profile that you put in `~/.visit/hosts` directory with the host name `stellar-vis1.princeton.edu` Select number of processor and press "OK". This will launch Compute Engine.
6. Enjoy your visualization! See [Visit manual](https://visit-sphinx-github-user-manual.readthedocs.io/en/develop/tutorials/VisIt_Basics.html#making-a-plot) to learn how to use visit.

## Running a script using CLI
1. Open a terminal on the virtual desktop (the black square icon next to the firefox icon).
2. Load the required modules:
    ```
    $ module load openmpi/gcc/4.1.0
    $ module load visit/3.1.4
    ```
3. Run your script
    ```
    $ visit -cli -nowin -s script.py
    ```
### Writing a script
A good place to start writing a script is to "record" your actions in GUI. See [Recording GUI actions to python scripts](https://visit-sphinx-github-user-manual.readthedocs.io/en/develop/tutorials/Scripting.html#recording-gui-actions-to-python-scripts).
The resulting script is quite verbose because it includes all the default parameters that do not need to be explicitly set.

### Example script
This script generates a 3D volume rendering movie, where a camera rotates 360 degree.
```python
import numpy as np

# Load machine profile

# Load from existing host profile
# p = GetMachineProfile("stellar-vis1.princeton.edu")
# OpenComputeEngine(p)

# Open compute engine with new parameters
args = ("-np", "16")
OpenComputeEngine("stellar-vis1.princeton.edu", args)

# Load data
OpenDatabase("/scratch/gpfs/sm69/cores/M10.J4.P1.N1024/Cloud.out2.00048.athdf.xdmf")

# Add volume rendering plot
AddPlot("Volume", "dens")

# Set plot attributes
ct = GetColorTable("viridis")
va = VolumeAttributes()
va.SetColorControlPoints(ct)
va.useColorVarMin = 1
va.useColorVarMax = 1
va.colorVarMin = 2
va.colorVarMax = 1000
va.rendererType = va.RayCasting
va.scaling = va.Log
opacity = np.arange(256, dtype=float)
i0 = 230
nn = len(opacity[i0:])
opacity[i0:] -= np.linspace(0, 255, nn)
va.freeformOpacity = tuple(opacity)  # visit takes tuple
SetPlotOptions(va)

# Do rendering
DrawPlots()

# Set camera and save to file
ns = 50
angles = np.linspace(0, 2*np.pi, ns)
for i, theta in enumerate(angles):
    cam = View3DAttributes()
    # Position vector of a camera.
    normal = (np.cos(theta), np.sin(theta), 0)
    # Vector pointing "up" direction.
    up = (0, 0, 1)
    cam.viewNormal = normal
    cam.viewUp = up
    cam.parallelScale = 3.4641
    cam.nearPlane = -6.9282
    cam.farPlane = 6.9282
    SetView3D(cam)

    s = SaveWindowAttributes()
    s.format = s.PNG
    s.outputToCurrentDirectory = 0
    s.outputDirectory = "/tigress/sm69/public_html/files"
    s.fileName = "vr.{:05d}".format(i)
    s.family = 0  # suppress additional suffix ".0000."
    SetSaveWindowAttributes(s)
    SaveWindow()
```