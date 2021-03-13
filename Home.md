
In Class Programming for Deep Learning and its importance, how to build a neural network and the implementation of neural networks along with Keras modules. 
Marcus Wong Ken Ji

3/12/2021

Description of ICP: Learning the importance of Deep Learning, how to build a neural network and the implementation of neural networks along with Keras modules. 

# Question 1.

I begin by running the basicOP.py to get the initial accuracy using just one hidden layer and obtained an accuracy score of 0.6822916865348816.Then, I modified the existing code by adding more dense layers to see how the accuracy would change. I added two more hidden layers with 30 and 40 nodes respectively and obtained an accuracy of 0.7239583134651184. I was able to observe that the accuracy improved when using more than one hidden layer.

basicOP code and accuracy score.

![image](https://user-images.githubusercontent.com/72952948/111019551-88909d80-8385-11eb-9335-a3b58ff7edf3.png)
![image](https://user-images.githubusercontent.com/72952948/111019560-a100b800-8385-11eb-9165-3e535fd2ed51.png)

Question 1 Code and Accuracy score.

![image](https://user-images.githubusercontent.com/72952948/111019585-c1c90d80-8385-11eb-924c-2a64d50b4e3f.png)
![image](https://user-images.githubusercontent.com/72952948/111019595-d3121a00-8385-11eb-9cd4-051447c140d0.png)

# Question 2.

For Question 2, I began by making the appropriate changes to the source code such as changing the data source to the breastcancer.csv dataset. Then, I removed the Unnamed:32 which contained null values and converted the dataset into numerical values in order to split it into the testing and training sets respectively. After that, I repeated most of the steps in question 1 and added the same amount of dense layers but changing the input dim to 30 and obtained an accuracy of 0.88111889362335.

Question 2 Code and Accuracy score.

![image](https://user-images.githubusercontent.com/72952948/111019789-fc7f7580-8386-11eb-8d5a-bc4262032302.png)
![image](https://user-images.githubusercontent.com/72952948/111019807-1ae57100-8387-11eb-9aa0-35d3a4cc3334.png)


Word and Sentence tokens.

![image](https://user-images.githubusercontent.com/72952948/110197909-321ae080-7e14-11eb-867a-55560dfab6f0.png)

Parts of speech.

![image](https://user-images.githubusercontent.com/72952948/110197925-52e33600-7e14-11eb-91cc-5a867f9a550e.png)

Lancaster, Porter and Snowball stemmers.

![image](https://user-images.githubusercontent.com/72952948/110197950-71493180-7e14-11eb-95a6-99eb4c299e80.png)

Lemmatization.

![image](https://user-images.githubusercontent.com/72952948/110197970-9b025880-7e14-11eb-9980-79909dc8695c.png)

Trigrams.

![image](https://user-images.githubusercontent.com/72952948/110197984-b1a8af80-7e14-11eb-91dc-e91ad97dbbaa.png)

Named Entity Recognition.

![image](https://user-images.githubusercontent.com/72952948/110197995-cdac5100-7e14-11eb-86bf-82b21f18d4ef.png)


Video Link: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ce6495da-d199-4298-b8fb-ace3005d36b3

# Conclusion

This week I was able to learn about how classifiers can affect the accuracy score of a given source code. I also learned to implement different learning methods on a data set that was scraped from a webpage using modules from NLTK. I learned the definition of each method before implementing them in order to get a better idea of what they do, and why it is important to use them.