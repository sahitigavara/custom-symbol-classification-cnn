This project uses a convolutional neural network to classify three hand drawn symbols: heart, star, and circle. The dataset was created manually and consists of 60 images in total

DATASET:
- total images: 60
- classes:
      - heart (20 imgs)
      - star (20 imgs)
      - circle (20 imgs)
  symbols were drawn by hand and images were captured manually to create a custom dataset.

  MODEL ARCHITECTURE
  model was implemented using TensorFlow/Keras and contains:
  - Rescaling layer
  - Two Convolutional layers
  - Two MaxPooling layers
  - Dropout layer
  - Dense layer
  - Softmax output layer

  EXPERIMENTS
  
  1. Baseline Model
     - Optimizer: Adam
     - Learning Rate: 0.001
     - Dropout: 0.3
    
  Result:
     - Training accuracy: 100%
     - Validation accuracy: 100%
 
  2. High LR experiment
     - Learning Rate: 0.1

  Result:
     - Training accuracy: 33.3%
     - Validation accuracy: 33.3%

  Observation:
      The model failed to converge because the learning rate was too high.

  3. No Dropout Experiment
     - Dropout: 0.3
    
  Result:
     - Training accuracy: 100%
     - Validation accuracy: 100%
 
  Observation:
      Removing dropout did not affect performance because the dataset was small and the classes were clearly visually distinct.


  OBSERVATIONS
  - Baseline model successfully learned the dataset.
  - High learning rate caused training failure.
  - Dropout had little impact.
  - CNNs were effective at distinguishing hand drawn symbols
 
  CHALLENGES
  - Understanding CNN architecture.
  - Learning how learning rate affects optimization.
  - Creating and organizing a custom dataset.
