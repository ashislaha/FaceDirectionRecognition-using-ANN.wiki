Problem Definition :

We can uniquely identify the direction of Face into 4 categories : 1. Left, 2. Right, 3. Top, 4.Straight. Input : Captured image by Camera or from Photo-library.

Training Phase :

-- Image Pre-Processing : Firstly, Image is converted into grayscale. It is normalised into 50*45 dimension. Then Gaussain Filter is used to remove noise. Canny Edge detection gives us the image containing only Edges. That is more informative for Face Direction Recognition. The result of Canny and corresponding direction is saved in core data which is used as Training Examples.

I collect a lot of training samples which help us to train the Neural Network. I use BackPropagation to train the network.

Testing Phase :

After proper training, an unknown sample is given to ANN, it will generate output near about some specific direction. That is the actual requirement.
