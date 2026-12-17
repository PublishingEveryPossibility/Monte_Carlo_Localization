# Monte Carlo localization on a known map

Can five distance readings locate a robot between two walls? The notebook places a robot at (50, 50) on a 100 × 100 grid. Five simulated beams span 90 degrees. Each candidate position predicts its own readings, and closer matches receive more weight.

## Run the notebook

Open [Week_4.ipynb](Week_4.ipynb) in a Python 3 Jupyter environment. Install the dependencies in a notebook cell with `%pip install numpy matplotlib`. Run the cells in order.

The algorithm starts with 100 random particles and resamples them once. Blue points show the resampled positions. Red marks their mean. Compare the estimate with (50, 50) over several runs.

## Limits of the simulation

The map and heading are fixed. Different positions can produce similar readings, and averaging two clusters can put the estimate between them. If all weights underflow to zero, normalization fails. A stable update can subtract the largest log weight before exponentiation.
