# Tabular Q-Learning for Rover Navigation

Random and epsilon-greedy exploration, TD updates and tabular policy extraction.

## Approach
- Implemented random and epsilon-greedy policies.
- Tracked temporal-difference updates and extracted greedy navigation policy.
- Ran exhaustive sweeps over known transitions.

## Recorded results
- Recorded 32,768 greedy updates and 1,960 observed states; exhaustive process completed 14 sweeps and exported a 2,048-state policy.

## Limitations
State coverage is not task success rate and does not establish real-world robotics performance. Course-provided simulator retained subject to permission.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [requirements.txt](requirements.txt)
- [rover_q_learning.ipynb](rover_q_learning.ipynb)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


The course-provided RoverSimulator is embedded; confirm sharing permission.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.

### Original course references

- https://github.com/bu-cds-dx704/dx704-project-08
- https://github.com/bu-cds-omds/dx601-examples
- https://github.com/bu-cds-omds/dx602-examples
- https://github.com/bu-cds-omds/dx603-examples
- https://github.com/bu-cds-omds/dx704-examples
