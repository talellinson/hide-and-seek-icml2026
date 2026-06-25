Navigation
1. The Hide&Seek model is found in hide_and_seek/model.py.
2. The main function is run_feature_selection_model in utils/tools.py. It runs all the models in the paper.
3. If you would like to reproduce synthetic experiments, use utils/run_multiple_tests.py or utils/run_synthetic_tests.py
4. Experiment notebooks live under experiments/; third-party model code under packages/. repo_paths.py helps with imports.

Packages
- SHAP was installed from: https://pypi.org/project/shap/
- xgboost from: https://pypi.org/project/xgboost/
- lasso and random forest from: https://pypi.org/project/scikit-learn/
- code for running, invase, realx, l2x, lime, and knockoff-perturbations are in packages/. invase, realx, l2x have been updated from their original code to handle multiclass prediction. Some other minor edits were made, flagged in the files.

Environments:
- hide_and_seek, invase, lime are run using the 'hide-and-seek' environment, env_hide_and_seek.yml, python 3.9
- realx is run using the 'realx' environment, env_realx.yml, python 3.10
- l2x is run using the 'l2x2018' environment, env_l2x2018.yml, python 3.6
- xgboost (and associated shap) is run using the 'xgboost' environment, env_xgboost.yml, python 3.9

