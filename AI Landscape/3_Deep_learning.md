Before going into deep learning, let's understand what is the feature.

## What is the feature?

- A feature is an individual characteristic or property of data that a machine learning model uses to make predictions.
- For example:
    - Ear shape
    - Eye shape
    - Nose size
    - Face shape

### How traditional Machine Learning handles features
- Suppose we are building a cat-and-dog classifier using a traditional machine learning approach.
- we might manually extract certain characteristics from each image.
- For example: Ear shape, Nose size, Face roundness, Animal
- we then give these extracted features to a machine learning algorithm.
- So, we decide which characteristics are important before training the model. This process is called **Feature Engineering.**
- The model learns how to use those features, but we have already decided what information it should look at.

### How Deep Learning handles features
- Now imagine using a Deep Learning model.
- Instead of manually extracting ear shape, nose size, and face roundness, we give the model raw images (pixel values).
- The neural network learns useful patterns and features directly from the training images.
- Deep Learning workflow:
Raw image (pixel values) -> Layer 1(Learns basic patterns such as edges and lines) -> Layer 2(Learns textures and shapes) -> Deeper layers(Learns more complex visual patterns) -> Prediction: Cat or Dog

- Here, the network automatically discovers useful representations from the raw data during training. we don't need to explicitly tell it to look for pointed ears or small noses.
- The network learns which patterns are useful for distinguishing cats from dogs. This is called **Automatic Feature Learning or Representation Learning.**


## What is Deep Learning?
- Deep Learning (DL) is a subset of Machine Learning.
- It uses a special type of model called an Artificial Neural Network (ANN).
- Neural networks are loosely inspired by the structure of biological brains, although their actual operation is mathematical and quite different from human neurons.

A neural network consists of interconnected computational units called neurons.

Typically, it has:
1. Input layer — receives information.
2. Hidden layers — process information and learn patterns.
3. Output layer — produces a result.
For example, consider an image of a cat.

Different layers can learn different kinds of visual features:
- Early layers: edges and basic shapes.
- Intermediate layers: textures, patterns, and shapes.
- Deeper layers: complex structures such as eyes, ears, and faces.
These are intuitive examples of hierarchical feature learning, not fixed responsibilities assigned to every layer.

Why is it called Deep Learning?
Because these networks can have multiple hidden layers.

The word deep refers to the depth of the network.

As we discussed, A traditional machine learning algorithm might depend on manually selected features, whereas deep learning can learn useful features automatically from raw data.

- So, we can say Every deep learning model is a machine learning model, but not every machine learning model is a deep learning model.