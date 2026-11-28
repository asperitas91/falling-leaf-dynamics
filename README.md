# Falling Leaf Dynamics

An AMATH 732 course project on how oak leaves flutter, turn, and drift during a fall. We recorded slow-motion drop experiments and compared the observed motion with the two-dimensional Pesavento–Wang model for a freely falling plate. This project was done in collaboration with Jaden Saïd.

## Repository structure

```text
falling-leaf-dynamics/
├── README.md
├── reports/
│   ├── report.pdf
│   └── work_breakdown.pdf
├── code/
│   ├── leaf_tracker_final.ipynb
│   ├── leafsys.ipynb
    └── leafsys.py
└── presentation/
│   ├── AMATH 732 Group Project - Falling Leaf Dynamics.key
│   ├── AMATH 732 Group Project - Falling Leaf Dynamics.pdf
|   └── slides/
│       ├── leaf_pspace_anim_1.html
│       └── slide-##.jpg
```

| File | Contents |
| --- | --- |
| [Project report](reports/report.pdf) | Pesavento–Wang model, experimental setup, image analysis, and comparison of observed and simulated motion. |
| [Work breakdown](reports/work_breakdown.pdf) | Project hours and team member contributions. |
| [Leaf tracking notebook](code/leaf_tracker_final.ipynb) | Tracks the leaf in slow-motion footage, estimates its projected centre and tilt, and plots trajectories and body-frame velocities. |
| [Simulation notebook](code/leafsys.ipynb) | Runs falling-leaf simulations and visualizes the model dynamics. |
| [Python model code](code/leafsys.py) | Python implementation of the falling-leaf model. |
| [Keynote presentation](presentation/AMATH%20732%20Group%20Project%20%E2%80%93%20Falling%20Leaf%20Dynamics.key) | Editable presentation deck. |
| [Presentation PDF](presentation/AMATH%20732%20Group%20Project%20%E2%80%93%20Falling%20Leaf%20Dynamics.pdf) | PDF export of the presentation. |
| [Phase portrait animation](presentation/slides/leaf_pspace_anim_1.html) | HTML animation of falling-leaf trajectories in velocity phase space. Download and open it in a browser to play. |
| [Slide images](presentation/slides/) | Individual presentation slides exported as JPEGs. |

## Running the notebooks

Open `code/leaf_tracker_final.ipynb` in Jupyter, set `VIDEO_DIR` to the folder containing your drop videos, and run the cells in order. The tracking workflow uses OpenCV, NumPy, pandas, SciPy, and Matplotlib.

Open `code/leafsys.ipynb` in Jupyter to run the falling-leaf simulations.

## Viewing and editing the animation

Download [leaf_pspace_anim_1.html](presentation/slides/leaf_pspace_anim_1.html) and open it in a web browser to play the velocity phase portrait animation. To make your own version, open the HTML file in a text editor and adjust the settings in its JavaScript section. You can change the model parameters, initial conditions, playback speed, or trail length. Save the file and refresh the browser to see your changes.
