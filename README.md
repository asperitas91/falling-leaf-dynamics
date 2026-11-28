# Falling Leaf Dynamics

An AMATH 732 course project on how oak leaves flutter, turn, and drift during a fall. We recorded slow-motion drop experiments and compared the observed motion with the two-dimensional Pesavento–Wang model for a freely falling plate.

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
| [Project report](report/falling_leaf_report.pdf) | Model, experimental setup, image analysis, and comparison of observed and simulated motion. |
| [Hours and contributions](project-log/hours_and_contributions.pdf) | Project hours and division of work. |
| [Leaf tracking notebook](notebooks/leaf_tracker.ipynb) | Detects and tracks the leaf in recorded footage, estimates its projected centre and tilt, and plots trajectories and body-frame velocities. |
| [Falling leaf attractor notebook](notebooks/falling_leaf_attractor.ipynb) | Simulates three nearby initial conditions and animates their body-frame velocity trajectories. |
| [Presentation](presentation/falling_leaf_presentation.pdf) | Summary of the model, drop experiments, and image-analysis results. |

## Running the notebooks

Open the notebooks in Jupyter. For the tracking notebook, set `VIDEO_DIR` to the folder containing your drop videos, then run the cells in order. The tracking workflow uses OpenCV, NumPy, pandas, SciPy, and Matplotlib.

The attractor notebook generates its own trajectories and can run without experimental footage. Install FFmpeg and make it available on your system path to render the MP4 in the final cell.
