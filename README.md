# Ray Distributed Training Lab

Comparing sequential vs parallel model training using Ray framework with California Housing dataset.

## Modifications from Original
- Changed train/test split from 80/20 to 75/25
- Modified n_estimators range from `8+4j` to `10+5j` 
- Added R² score metric for model evaluation

## Results
- **Sequential training**: 83.7 seconds  
- **Parallel training**: 19.6 seconds
- **Speedup achieved**: 4.3x

## Dataset
- California Housing (20,640 samples, 8 features)
- Regression task predicting median house values

## Technologies Used
- Ray 2.38.0 for distributed computing
- scikit-learn for RandomForestRegressor
- Python 3.12

## How to Run
```bash
# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook ray_distributed_training.ipynb
```

## Key Learnings
- Distributed computing provides significant speedup for large datasets
- Ray effectively utilizes multiple CPU cores for parallel training
- Overhead costs are justified when dataset/model complexity is sufficient