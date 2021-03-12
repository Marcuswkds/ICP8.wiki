
In Class Programming for NLTK libraries, multiple techniques such as stemming, tokenization, n-grams, lemmatization, named entity recognition, and parts of speech tagging.

Marcus Wong Ken Ji

3/6/2021

Description of ICP: Learning and using NLTK libraries, observing accuracy with different classifiers and vectorizers, using multiple techniques such as stemming, tokenization, n-grams, lemmatization, named entity recognition, and parts of speech tagging.

# Question 1.

I begin by running the text_classification.py to get the initial accuracy using the Naives Bayes method and obtained an accuracy score of 0.7738980350504514.Then, I imported the LinearSVC method from the sklearn.svm library and changed the the MultinomialNB classifier with LinearSVC and obtained an accuracy of 0.8531598513011153. Then, I set the TfidfVectorizer ngram_range argument to (1,2) in order to use Bigrams to obtain my second accuracy score of 0.8574083908656399. Lastly I added the tfidf vectorizer argument stop_words='english' and obtained my third accuracy score of 0.8562134891131173. I observed that the accuracy increased when I changed the classifier and ngram range, but decreased when I added the stop_words argument.

text_classification code and accuracy score.

![image](https://user-images.githubusercontent.com/72952948/110197606-4fe74600-7e12-11eb-9de5-daa83de1942f.png)

Q1(a) code and accuracy score.

![image](https://user-images.githubusercontent.com/72952948/110197542-d4859480-7e11-11eb-9fe8-fb2a1efa0143.png)

Q1(b) code and accuracy score.

![image](https://user-images.githubusercontent.com/72952948/110197568-0a2a7d80-7e12-11eb-91e7-f74a32eb6dd3.png)

Q1(c) code and accuracy score.

![image](https://user-images.githubusercontent.com/72952948/110197601-3b0ab280-7e12-11eb-904c-7a4ecc7a33a8.png)

# Question 2.

For Question 2, I began by immporting packages for web scraping and modules from nltk. Then, I scraped information from the given webpage and parsed that information from the webpage content. Next, I extracted the text from the parsed webpage content and opened a .txt file named "input.txt" in order to write in it. After that, I implemented several methods such as tokenization, parts of speech, stemming, lemmatization, trigrams, and named entity recognition and saved that information into the "input.txt" file.

Question 2 Code.

![image](https://user-images.githubusercontent.com/72952948/110197816-b882f280-7e13-11eb-9ccb-9319ced2c21e.png)
![image](https://user-images.githubusercontent.com/72952948/110197841-d0f30d00-7e13-11eb-929c-6e20d6f955ea.png)
![image](https://user-images.githubusercontent.com/72952948/110197855-e0725600-7e13-11eb-9724-8cf282acd452.png)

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