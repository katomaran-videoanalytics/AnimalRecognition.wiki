**AIM**
 
To detect and recognize the animal in residential area.

**METHOD**

The Method used here is **TENSORFLOW IMAGE_CLASSIFIER**.

In this method, we are going to show you how to build an image classifier using deep learning library, created by Google, called **Tensorflow**.

**STEPS TO BE FOLLOWED**

**Prepare your Training Data**

Training data is what you want your computer to learn, to recognize the objects in the images. We need at least two hundred images for each class. For example Here we are going to detect dogs.So Dataset for dogs is downloaded.

![dogs](https://cdn-images-1.medium.com/max/800/1*p71yUSRONu4iMswtWhKvqw.png)

Place the images into different folder for each class as following:

![folder](https://cdn-images-1.medium.com/max/800/1*D20fRGs-w4bZOVsaBp6SQQ.png)

**Start Retraining Process**

At first, get the latest sample code from git TensorFlow repo. The sample code will be in `/tensorflow/tensorflow/examples/image_retraining/retrain.py` Retraining also known as Transform Learning train the customized graph based on Inception which is one of the best Google image classifier. It help us training more accuracy classifier with less effort according our input data.

For training, type the following command by invoking python:


    python {$your-working_directory}/retrain.py

    --bottleneck_dir=/{$your-working_directory}/bottlenecks         

    --how_many_training_steps 500

    --model_dir=/{$your-working_directory}/inception

    --output_graph=/{$your-working_directory}/retrained_graph.pb

    --output_labels=/{$your-working_directory}/retrained_labels.txt

    --image_dir /{$your-working_directory}/${your_training_data_path}

While retrain begins, you will see some bottlenecks being created similar to the screenshot below. The bottlenecks are the last layer before the final layer of the Inception model which will classify your training images.

![bottlenecks](https://cdn-images-1.medium.com/max/800/1*iXuSiaccsXREllQu7JpK1g.png)

After the bottlenecks training is over, the final layer gets trained and you will see **"validation accuracy"** as shown below. At the end, you will see **“Final test accuracy”** and there would be two more files: **“retrained_graph.pb”** and **“retrained_labels.txt”** in your working directory.

**validation accuracy:**

![Valid](https://cdn-images-1.medium.com/max/800/1*YjOp8sofKJxwtY5RSh9KlA.png)

**Final test accuracy:**

![Final](https://cdn-images-1.medium.com/max/800/1*3HqQd1_dAb2_3jQHfO4dfA.png)

**Test Your Image Classifier**

Go to your work directory and create a file called `label_image.py`. Type the following lines of code and save it.

       import tensorflow as tf, sys

       image_path = sys.argv[1]

       # Read in the image_data
       image_data = tf.gfile.FastGFile(image_path, 'rb').read()

       # Loads label file, strips off carriage return
       label_lines = [line.rstrip() for line
           in tf.gfile.GFile("D:/tensorflow_work/retrained_labels.txt")]

       # Unpersists graph from file
       with tf.gfile.FastGFile("D:/tensorflow_work/retrained_graph.pb", 'rb') as f:
           graph_def = tf.GraphDef()
           graph_def.ParseFromString(f.read())
           _ = tf.import_graph_def(graph_def, name='')
      
       # Feed the image_data as input to the graph and get first prediction
       with tf.Session() as sess:
       softmax_tensor = sess.graph.get_tensor_by_name('final_result:0')
       predictions = sess.run(softmax_tensor, 
       {'DecodeJpeg/contents:0': image_data})
       # Sort to show labels of first prediction in order of confidence
       top_k = predictions[0].argsort()[-len(predictions[0]):][::-1]
       for node_id in top_k:
           human_string = label_lines[node_id]
           score = predictions[0][node_id]
           print('%s (score = %.5f)' % (human_string, score))

Run the following command in your terminal to test, for example, an image containing husky: (Here we use training data as input, but you should use others images for validating accuracy.)

![val](https://cdn-images-1.medium.com/max/800/1*KUAt49D91qS0JkntFqgx-w.png)

Now, I get a score of 0.99933 for the test image. This indicates that the classifier is 99.9 percent sure that the image contains a husky. Congratulation! You now can train your own image classifier!

**Result for test our classifier**

![result](https://cdn-images-1.medium.com/max/800/1*ym2-YjlZhWEDQG3dx9B8HA.png)



 

