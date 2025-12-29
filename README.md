<div align="center">
    <h1>Classifying MNIST colorectal histology images</h1>
</div>

# Results
We used transfer learning with the ResNet model to achive 94% accuracy classifying histology images. 

# Methods
We augmented the data using up-down flips, left-right flips, and 90-degree rotations. We also adjusted the gamma - the brightness of the images. We then used the convolutional layers of ResNet, along with its weights, as a base for our model. We then added a 128-neuron dense layer followed by a 50% dropout layer and 