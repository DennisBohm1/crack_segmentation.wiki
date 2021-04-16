Written by:
* Thijmen Langendam, 4592646, T.S.L.Langendam@student.tudelft.nl
* Dennis Böhm, 4689305, D.Bohm@student.tudelft.nl

![Poster](https://i.imgur.com/MTOcAFS.png)

In this blog, we will discuss the results of our reproduction of the paper titled:
"Automated Pavement Crack Segmentation Using U-Net-Based Convolutional Neural Network" by S. Lau et al.

# Process
In this section, we will briefly explain how the paper describes the workings of the neural network, obviously not going into further detail as that can be found [in the paper itself.](https://arxiv.org/abs/2001.01912)

In brief, crack image segmentation, or the detection of cracks in the pavement is deemed a hard task. This becomes easy to understand when one thinks about the conditions around an image. These include and are likely not limited to the angle of the image, lighting conditions, the material the pavement is made out of and more. The paper by S. Lau et al. proposes a new CNN based technique to ease the work required (such as feature engineering) and speed up the process in general. The CNN is based on a U-Net-based architecture, adapted from its initial task in the medical field to crack segmentation.

Some examples of the variety of pavement will be shown on the left, accompanied with the cracks themselves as identified by the network in the middle, and an overlay of the two on the right.

![Crack 1](https://i.gyazo.com/6494b5d89d8b3db778446e9bdba6e4a7.png)
![Crack 2](https://i.gyazo.com/25877307ea4e36f1b824859eefc8950b.png)
![Crack 3](https://i.gyazo.com/5e76139c37f65b269e00203d3aa931a4.png)
![Crack 4](https://i.gyazo.com/6c06e5b8a8df606099a16e627e4badf5.png)

Looking at these images from top to bottom, they can be described as:
- A regular picture, taken top-down of pavement
- A picture of a street at an angle
- A top-down picture of pavement, partially obscured by nature
- A regular picture, taken of the side of a wall, with a distinctly different color

The network architecture that is used in the paper is as said a U-Net-based architecture with a ResNet-34 encoder. This encoder starts off with a convolutional layer, having a 7x7 kernel size and stride of 2. After this convolutional layer there is a batch normalisation (BN) layer, which is followed by a rectified linear unit (ReLU) and a max-pooling layer which is configured to have a stride of 2 as well. The next layer is on its turn connected to repeated residual blocks which also consist of convolutional, BN and ReLU layers. The decoder is made of repeating upsampling blocks that consist of a BN layer, ReLu layer and transpose convolution layer (2x2 kernel and stride 2) respectively, doubling the spatial resolutions of the output activations and halving the number of channels. Between the BN and transpose convolutional layer there is a so-called concurrent spatial ands channel squeeze and excitation module added. [[1]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9121269)

**#DENNIS_TODO Explain the paper a bit more into detail, how it works et cetera.**

# Implementation
To start the process of reproducing this paper, we decided to adapt an existing repository: [Khanhha's Crack Segmentation Repository](https://github.com/khanhha/crack_segmentation). We have adapted the code of this repository to match the hyperparameters from the paper as much as possible. These hyperparameters include weight decay, epsilon (the added value to avoid a divide by zero in updating terms) and the learning rate. As the learning rate of this paper was not fixed, but rather adapted over the three layer-groups of the neural network, we decided to do a hyperparameter study with fixed learning rates using the following learning rates: 0.2, 0.1, 0.05, 0.02, 0.015, 0.01, 0.005 and 0.001. Due to Neural Networks having different values over multiple runs, that usually average out to the correct value, we decided to run each of these learning parameters three times over both the Crack500 and the CFD datasets. 

There was only one hyperparameter we did not change, which was the epochs. The paper states "We train the second and third layer-groups normally for 15 epochs" and "We continue the training from the first stage for an additional 30 epochs", meaning their entire network was split up into 3 parts, each being trained for different epochs. This was mostly done due to their implementation of different learning rates per layer. We decided to just fix this amount of epochs as we were running a fixed learning rate, however, we did not use 15 nor 30, but 10 epochs instead. This was purely decided due to the fact that our first test run took around 2-3 hours for 10 epochs, and we would not have been able to properly test multiple learning rates three times within our time frame.

Last but not least, we adapted the loss function of the code in this repository, as it did not yet use the Dice loss function, but the BCE with Logits loss instead.

BCE with Logits Loss:
![BCEWithLogitsLoss](https://i.gyazo.com/570a084ca0a9c2168faba4e5e9c11432.png)

Dice Loss:
![Dice Loss](https://i.gyazo.com/1dac76e79abe0655af1ff9e27d1a97fb.png)

# Difficulties
In reproducing these results there were several challenges we encountered. The most important challenge was the fact that the code used for this paper is not published. This makes it difficult to reproduce the paper, since there is no way to know if the algorithm one uses to reproduce is exactly equal to the algorithm used in the paper. To overcome this, we used [another algorithm](https://github.com/khanhha/crack_segmentation) and tweaked that so that it would come close to the original paper. However, as mentioned, it is impossible to know for sure the algorithms are equal which is why our results can not be exactly the same.
**#DENNIS_TODO difficulties we've had? (google vm cloud is kut, gpu niet werkend en shit, omzetten loss function (wel deels al besproken above), maybe more?)**

# Results
In the table below, we can see the results by S. Lau et al, due to us reproducing the paper using ResNet-101, we will only look at the entry of this row for the comparison with our reproduction.

### Paper results
% ![Paper Results](https://i.gyazo.com/0c91da93292e53d9ce7500010a533472.png)

In the two figures below, we have plotted the results from our reproduction. We have run both the CFD and Crack500 dataset with eight different fixed learning rate values, compared to the adaptive learning rate of the paper itself. The three distinctly coloured lines show different model training values with the same input. 

### Crack 500 results
![Crack 500 values](https://i.gyazo.com/dd3b9c30154caeba5a8f57cc742533c3.png)

### CFD results
![CFD values](https://i.gyazo.com/0df5f37ecd5814d175e0a96d558b49dc.png)

In the following table we display the results achieved by the original authors as described in the paper and our best results:

Dataset | Pr | Re | F1
--- | --- | --- | ---
CRACK500 Paper | 0.7426 | 0.7285 | 0.7327
CRACK500 0.1 LR | 0.6693 | 0.8188 | 0.7143
CFD Paper | 0.9702 | 0.9432 | 0.9555
CFD 0.1 LR | 0.5972 | 0.5514 | 0.5500

Here we see very interesting results. Firstly, the performance on the Crack500 dataset gets rather close to the the performance of the original authors. The overall F1 score is a little lower, but the recall score is actually quite a lot higher. The precision on the other hand is a little lower as well. This is probably due to the fact that our algorithm generally marks more positives. This makes the recall higher, but since there are also more false positives, the precision is lower. It is the question however what is deemed more important. One could make an argument that the recall is more important for recognising cracks in pavement, since we want as much true positives and as little false negatives as possible to know what pavement to prepare.

Looking at the complexity of our algorithm and the algorithm of the original authors, we see that the algorithm used by the authors adds a lot of complexity to the algorithm. They implement variable learning rates, variable number of epochs and a lot more "bells and whistles". The question is whether that is worth the extra complexity of the model, since it will be harder to maintain and harder to reason about the results. With our algorithm just having a fixed learning rate, it is definitely easier to comprehend and the results are relatively close to those of the more complex model, even with only 10 epochs compared to the 15 or 30 of the original algorithm. This suggests a huge decrease in runtime as well, however we do not have numbers to back this claim up.

Looking at the results of the CFD dataset however, the tables are turned. We see a dramatic decrease in performance for our algorithm. With all scores nearly halved we can confidently say that the algorithm of the original authors performs way better when training this dataset. The question as to why is hard to answer. It could be that the fixed learning rate does not allow a quick adaption to the data, meaning that "only" 10 epochs is not enough for the network to properly learn all the properties of the data. For future work, it would be interesting to see what happens when the algorithm can run for 20 or 30 epochs. This might give the algorithm more time to learn more about the data and achieve better performance.

When we compare our Dice values to the one of the paper itself, we can unfortunately not know whether the author used the lowest value from the CFD or Crack500 dataset in their results table.
If we assume that this was from the Crack500 dataset (which is unlikely), then our lowest value is achieved with a learning rate of 0.001. We achieved a Dice mean of 0.6488 and a variance of 0.1969. Now we stated that it was unlikely that the Crack500 dataset was the one stated in the results table, this is because, after our many runs, we found out that the Crack500 dataset was way harder to accurately train compared to the CFD. Unfortunately, the paper only states that their learning rates across layers are scaled with ratios of 1/9:1/3:1, but no actual learning rate has been given. When we look again at our dice mean and variance in the figure above, we can see that with a decreasing learning rate, approaching 0, the mean of the loss is decreasing, whilst the variance is still a bit chaotic, yet slightly increasing if one were to approximate it with a curve.

When we look at the values we got from the CFD dataset, the values in the results table from the paper are more realistic. Neglecting the LR runs of 0.02 and 0.001, which definitely look like either corrupt, something went wrong or these exact values of learning rates are causing issues, our lowest "stable" dice mean and variance was achieved with a learning rate of 0.002, with the lowest mean being 0.3372 and variance of 0.2038, which, just like the Crack500 dataset, the mean appears to be decreasing when the LR approaches 0 further, whilst the variance is a bit more chaotic and seems to increase.

If we were to assume that our LR runs of 0.02 and 0.001 are entirely valid, as some of the runs do seem to show nonzero values, which, again, is very unlikely, we'd have made a massive breakthrough in the field of pavement crack detection as our losses seem to be nonexistent, and we'd have made a perfect classifier for cracked pavement. For this reason, we assume these runs to be invalid.