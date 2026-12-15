# LunarEirLander

I used the course simulator to study whether a classifier could learn to land by copying recorded actions. A small detail mattered when connecting the two. The simulator sends eight numbers at a time, and swapping two of them would still give the model an input of the right size.

The [input check](check_example.py) passes the numbers 0 to 7 through the agent and checks that they come out in order. To try a landing, you’ll need the course files and a trained classifier.

## Notebook guide

- [LunarEirLanderStateVectorClassifierTrainingTEMPLATE](notebooks/LunarEirLanderStateVectorClassifierTrainingTEMPLATE.ipynb)
- [LunarEirLanderVectorStateClassifierAgentTEMPLATE](notebooks/LunarEirLanderVectorStateClassifierAgentTEMPLATE.ipynb)

## Running the notebooks

Train on the state-vector CSV first. Check that the saved classifier and the agent agree on the order of the eight observations. The simulator requires the course module `LunarEirLanderPixels`. Evaluate the agent over several episodes and record the seeds. Correctly predicting recorded actions measures imitation. Episode returns measure the consequences of those actions in the simulator.

Run `check_example.py` to test `obs_to_X` before loading the simulator. The course module must be available to Jupyter for the flight test.

```sh
# In a separate Python environment
python -m pip install jupyterlab -r requirements.txt
python check_example.py
jupyter lab
```

Check the installation cells against your simulator version. Saved outputs and execution counts have been cleared.
