# Data-Generation-using-Modelling-and-Simulation-for-Machine-Learning

# Project Overview

In this assignment, I explored how simulation can be used to generate structured data for machine learning.

Instead of using a pre-existing dataset, I created my own synthetic dataset using a physics simulator. I then trained multiple machine learning models on this generated data and compared their performance to identify the best one.

# Objectve

The goal of this assignment was to:
- Select a relevant simulation tool
- Study its parameters and define their lower and upper bounds
- Generate randomized simulations
- Record outputs from each simulation
- Train and compare multiple ML models
- Report the best-performing model

# Simulation Tool Used

- PyBullet

I used PyBullet, a physics simulation engine widely used in robotics and reinforcement learning.

In this project, I simulated a simple physical system:
- A small cube dropped from different heights
- Random orientation applied
- Small horizontal external force added
- Gravity affecting motion
- Impact detection when the cube hits the ground


# Simulation Steps

The simulation environment was configured as follows:

- Gravity: −9.81 m/s²
- Ground plane loaded
- Cube object loaded from URDF
- Simulation run in DIRECT mode (no GUI)

For each simulation:
- A random initial height was generated
- A small random horizontal force was applied
- The cube was dropped
- The simulation ran until impact
- Time taken and impact velocity were recorded
- Small Gaussian noise was added to make the dataset more realistic

A total of 1000 simulations were generated.


# Machine Learning Task

- Target Variable=initial_height

- Input Features:
  
- time_steps
- final_velocity
- applied_force_x

# Models Implemented

I trained and compared the following 6 regression models:
- Linear Regression
- Random Forest Regressor
- Decision Tree Regressor
- Support Vector Regressor (SVR)
- K-Nearest Neighbors (KNN)
- Gradient Boosting Regressor

# Evaluation Metrics

Each model was evaluated using:

- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- R² Score

Models were ranked based on lowest RMSE.


# Results

After training:

- A comparison table was generated
- Models were sorted by RMSE
- The best-performing model was automatically selected
- A prediction vs actual scatter plot was created

In general, ensemble models like Random Forest and Gradient Boosting performed better because the relationship between physical motion variables is non-linear.


# Visualization

A scatter plot was generated showing:
- X-axis: Actual Height
- Y-axis: Predicted Height

If the predictions were perfect, all points would lie on the diagonal line. The closer the points are to this line, the better the model performance.
