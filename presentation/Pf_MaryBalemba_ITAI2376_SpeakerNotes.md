# My portfolio presentation notes

Mary Balemba | ITAI2376

## Slide 1

This portfolio brings together my work from ITAI2376. I started with framework comparisons and neural network explanations, then worked through a diffusion model and built LearnPath for my final project. The repository has my assignments, results and reflections. Source: Mary Balemba's ITAI2376 coursework. Repository: https://github.com/MaryBalemba618/ITAI2376-Deep-Learning-Portfolio.

## Slide 2

I organized the repository by topic so each assignment is easy to find. The first folders cover frameworks, network types and gradient descent. The later folders contain my Arrival analysis, diffusion midterm and LearnPath project. Each folder has a short reflection and links to my work. Source: Mary Balemba's ITAI2376 coursework.

## Slide 3

Comparing TensorFlow with PyTorch helped me understand different ways to build and train a model. Keras gives me a shorter starting point. PyTorch makes the training loop easier to follow step by step. I would choose between them based on the project and the team's experience. A fair speed comparison would need the same hardware, task and model settings. Sources: A02b; https://www.tensorflow.org/tutorials/quickstart/beginner; https://docs.pytorch.org/tutorials/beginner/basics/quickstart_tutorial.html.

## Slide 4

I used the cheetah's spots to explain how a CNN learns visual patterns. Filters look for local features, and later layers combine them. This was a proposed recognition activity. It also made me think about backgrounds and data splits. A high score would mean more to me after checking the model's mistakes and testing it on unfamiliar images. Sources: A03 CNN Cheetah; https://www.tensorflow.org/tutorials/images/cnn.

## Slide 5

For this assignment, I explained gradient descent to an 11-year-old using a foggy mountain. The height represents loss, the slope helps choose a direction, and the step size represents the learning rate. Small steps can be slow, while large steps can overshoot. Explaining it simply helped me understand it better. Sources: A04; Grant Sanderson, 3Blue1Brown, Gradient descent, how neural networks learn (2017), https://www.3blue1brown.com/lessons/gradient-descent/; https://www.youtube.com/watch?v=IHZwWFHWa-w.

## Slide 6

My notebook records 30 training epochs. The final training noise MSE is 0.0713 and the final validation MSE is 0.0725. The lowest validation loss is 0.0709 at epoch 25, and the generation cell loads the best checkpoint. The mean CLIP similarity is 0.284233 across five samples. I read these scores alongside the generated images because loss and visual quality answer different questions. Sources: my executed midterm notebook; Fashion-MNIST, https://github.com/zalandoresearch/fashion-mnist; Ho, Jain and Abbeel (2020), https://arxiv.org/abs/2006.11239.

## Slide 7

These images come from the saved outputs in my midterm notebook. The upper grid shows generated clothing samples. The lower strip shows the reverse diffusion process. I used a class-conditioned U-Net, then inspected how the image changed as noise was removed. The notebook builds on the classroom diffusion example. Dataset credit: Xiao, Rasul and Vollgraf, Fashion-MNIST, https://github.com/zalandoresearch/fashion-mnist. Copyright 2017 Zalando SE, MIT license in references/FASHION_MNIST_LICENSE.txt.

## Slide 8

Arrival helped me think about ambiguity and context. A word such as tool or weapon can lead to very different interpretations. I connected that problem to language systems that have limited examples or weak grounding. My main lesson is to ask for more context before trusting an uncertain meaning. Sources: A05; Denis Villeneuve, Arrival (2016), https://www.paramountpictures.com/movies/arrival; Bender and Koller (2020), https://aclanthology.org/2020.acl-main.463/.

## Slide 9

LearnPath is my Option 4 learning companion. I built the classroom version with Google Colab and published a browser version for people to try. It covers four Python topics with three practice levels. The learner gets a lesson, an exercise and feedback. A contextual bandit chooses explanation styles, while a separate practice estimate adjusts difficulty. I tested wrong answers, hints, retries and invalid expressions. The policy comparison uses simulated responses. Website: https://marybalemba618.github.io/ITAI2376-Deep-Learning-Portfolio/. Sources: final report and source/evidence/.

## Slide 10

The biggest change in my learning was connecting an explanation with results I could inspect. The framework comparison helped me choose tools. The CNN and gradient descent activities helped me explain concepts. The diffusion notebook gave me training results to analyze, and Arrival reminded me to check meaning and context. LearnPath brought these lessons together. My next steps are lesson review and feedback from students using the app. Sources: my learning reflection and coursework. Repository: https://github.com/MaryBalemba618/ITAI2376-Deep-Learning-Portfolio.
