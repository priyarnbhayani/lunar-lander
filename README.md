# LunarEirLander

Train a classifier on state-vector inputs for supervised control in a lunar landing simulation. Coursework uses supplied environment templates.

## Notebook guide

Open these files in Jupyter. Saved cell outputs and execution metadata have been cleared. Review data paths, model downloads and API calls before running.

- [LunarEirLanderStateVectorClassifierTrainingTEMPLATE](notebooks/LunarEirLanderStateVectorClassifierTrainingTEMPLATE.ipynb)
- [LunarEirLanderVectorStateClassifierAgentTEMPLATE](notebooks/LunarEirLanderVectorStateClassifierAgentTEMPLATE.ipynb)

This source selection excludes the original data, credentials and model weights. Some experiments require additional local inputs.

## Running the notebooks

Train on the state-vector CSV first. Check that the saved classifier and the agent agree on the order of the eight observations. The simulator requires the course module `LunarEirLanderPixels`. Evaluate the agent over several episodes and record the seeds. Correctly predicting recorded actions measures imitation. Episode returns measure the consequences of those actions in the simulator.

Use a separate environment for this project. Install the main packages with `python -m pip install jupyterlab -r requirements.txt`. Run `python check_example.py` to check `obs_to_X` on small inputs without loading a model or reading the study data. Open the notebooks with `jupyter lab`. Check any installation cells against your hardware before running them.
