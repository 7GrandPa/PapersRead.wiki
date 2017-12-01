Ladies and Gentlemen,

I am so glad that Lecun, Bengio, Hinton are leading human race to a new era, AI era!

The paper gives a overview about deep learning, and what I appreciate most is that it covers almost all the research recently arise.

what I learned from the paper:
1. Conventional machine-learning techniques were limited in their ability to process natural data in their raw form. In order to get over this situation, deep learning was born. The key aspect of deep learning is that these layers of features are not designed by human engineers: they are learned from data using a general-purpose learning procedure.
2. SGD(stochastic gradient descent) usually find a good set of weights surprisingly quickly when compared with far more elaborate optimization techniques.
3. Saddles. In practise pool local minima are rarely a problem with large networks, the landscape is packed with a combinatorially large number of saddle points where the gradient is zero and the surface curves up in most dimensions and curves down in the remainder.
4. why all units in a feature map share the same filter bank? First and foremost, in array data such as images, local groups of values are often highly correlated, forming distinctive local motifs that are easily detected. Second, the local statistics of images and other signals are invariant to location.
* In images, local combinations of edges form motifs, motifs assemble into parts, and parts form objects. The pooling allows representations to vary very little when elements in the previous layer vary in position and appearance.(shift invariant)

Glad to see so many papers in reference, save my time to find all by myself.
