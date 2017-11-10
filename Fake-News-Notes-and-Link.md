Welcome to the FakeNewsDetection wiki!

***

Links to study for the Fake News:
http://sbp-brims.org/2017/videos/index.html

*************Notes from the Video***********************

# Automated Fake News Detection, Sbp grand data challenge, computer fake news Article.
## Kaggle - BSDetector.
https://www.kaggle.com/mrisdal/fake-news
### Details:
Took:
* Sample - 300 articles and fake news - some articles.
* Used Machine Learning - Extracted Linguistic features from it.
* It was 90% Accurate.
### What factors are the predictor of fake news?
* Linguistic and Sociological: Clout, Authenticity, Emotional Tone, Analytical Thinking.
* Low-level features - words per sentence, number of pronouns.
* 80 - 20 split for learning and training, Linguistic features.
* SVM was the best with 87% among Random Forest, log Regression, SVM, K-Neighbours.
### Features: 
* Word Count, Clout or experience, Positivity of Tone, Analytical thinking.
* "You" Frequency, Words per Sentence, Functional words Frequency, Related words (always, never), Auditory process(listen, hear).
* Dataset 2 was 35,129. 92% accuracy. (imbalance data)

Supervised Learning.
Learn labels - fake and valid.
High tone with more he or she - fake.

Advanced Text:

# Sumeet Kumar: Video 2. Fake News On Twitter
Ex: Hillary Clinton had an Alien baby. 
    Pope supports Trump.
TakeAways:
* Complex data collection Strategy to identify Fake news.
* Bots speed up fake news.

## System Design used
Tweets extraction with 3 keys:
* Geo-Coordination
* Keywords
* Users/Actors
Fake news from Kaggle Dataset.
Visualized using some features.
## Some Features of Fake News:
* Mean a number of times a URL was shared in the fake news was more than Normal news. - scatterplot.
* Hash Tags are similar to both fake and Proper news, not a good factor.

Video 3 # Armineh Nourbakhsh - Thomson Reuters
# Key Aspects.
* Identifying Eco chambers - No alternative opinion - which spreads the fake news and very vulnerable.
* No labeled data - 
* Dataset was Kaggle Fake news (seed data).
* shaded dataset - From the fake news extract user then derive other fake news for the total of 25 million tweets. 
* Network Analysis 
* Similarity - pointwise mutual information. 
* Domain of shared with users.
(sample) 
+ Node - user.
+ size of node - partisanship or focus of the user.
+ edge - same domain.
+ width - bias and no of domains.
Do a community analysis - very robust - (n logn) - real time.
Eco- Chamber: Strong intra connectivity - four community.
which topic a Community is misrepresenting:
Distributional semantics:
community and WordModel as a baseline- same dictionary and vocabulary, trained them based on the content.
Deviations with TF-IDF weights - groups of three neighboring terms.
Dataset - BUZZFEED 60 fake stories 60 true stories. Collected tweets which shared those story.
                    Log Reg  DTree SVMLinear.
user + domain         
user + contain
domain + content

# Video 4: Detecting emotions and evocative texts
* 1800 unigrams - 2 or 3 emotional sense.
* 25000 associated emotions with them - anger, anticipation, fear, desire, and trust.
* Age, Gender, Education attainment levels and Digital Natives.

# Video 5: Towards Developing Methodology to stem Tide of Fake news - COSMOS.
## link to the Materials:
https://drive.google.com/drive/folders/0B3cLySHAMrTIYU1heWpsR2NGblE
## Some Techniques.
* Image was used in different Narrative and Dates were Mismatched.
* Contact info of Website Authors - you get redirected to the different website no match to Author.
* Domain Names -  LIWC Tool. Domain Names - sensible words.

# Video 6  Automated Linguistic Classification of Fake and Real News, presenter Grayson Cupit
## Grayson Cupit - University of Memphis.
Only Linguistic feature.
Fake News - 11,568.
Kaggle - getting Real about Fake news.
 

# Video 7 : Exploring the content of misinformation from multiple perspectives, presenter Dian Hu

# Video 8 : Framework for Understanding the Impact of Perspective on Classification of Fake News, presenter Andy Novobilski
















 



