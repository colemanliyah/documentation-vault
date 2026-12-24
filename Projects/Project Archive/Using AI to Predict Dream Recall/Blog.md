# Blog: Using AI to Predict Dream Recall

Weekly posts from my senior project, February to May 2019, copied from [the blog](https://predictingdreamrecall.blogspot.com/). Reader comments and joke images are left out. My understanding grew as I went, so read the *Corrections* post for the technical parts.

Back to the [project page](README.md).

---

## Introduction: “I Dreamed A Dream” But I Can’t Remember What It Was…

*February 13, 2019 5:18 pm*

Yellow there! “ I dreamed a dream” but I can’t remember what it was. I am diving into the most complex system we know, our brain, to look into how we are able to remember our dreams. I invite you and the unique complexity that is your brain to join me as I work to discover the neural correlations of dream recall.

My project is going to use Artificial Intelligence algorithms to predict dream recall. I am going to be looking at the world inside our brains when we recall a dream through the lens of machine learning. Dreaming is a conscious experience and part of this experience is based on being able to remember a dream upon wakefulness. I am interested in discovering the objective reasoning behind how and why some individuals are able to recall a dream while others are not. Do you remember your dreams? If so, how often? Why are we sometimes able to remember our dream but other times not? What is happening in the brain when we recall? While each and every brain is different, knowing the framework of how the brain works will lead to more exploration into how this recall experience is generated in each individual.

Aside from my interest in programming and artificial intelligence, I have chosen to look at this problem from a machine learning perspective because this technique has proven to provide the most accuracy when building predictions and finding correlations within the brain. This approach also requires a lot of individual brain data which helps to find commonalities amongst the brains aside from the individual differences. Machine learning is a good approach for problem-solving complex issues and in combination with the field of neuroscience, the results are able to be interpreted and either affirmed or refuted by neuroscientists. Machine learning has also never been applied to the problem of dream recall that said making my research original and open to new discoveries. With all of this in mind, I have established an internship with Intel where I will be working with programming and machine learning gurus to build a deep learning classifier through neural networks. This classifier will examine the dreaming brain from several participants of a sleep study done in 2017 with the University of Wisconsin.

This interdisciplinary research study will create a dynamic environment for work and research that really excites me. While I intend on detailing the technical side of my project, I will be sure to mention all of the not so technical parts too and connect everything together as the journey unfolds.

Thank you for being here, I hope you enjoyed your stay and plan to come back to this dreamland soon.

Side Note: The phrases I put in quotation marks are song references I make about dreams. I will be sure to cite each song at the conclusion of my blogs. But be prepared to see a few more of these along the way.

From today’s post: Song – “I dreamed a dream”; Artist – Le Miserables

From my abstract: Song – “Don’t Dream It’s Over”; Artist – Crowded House

## Internship: “This Is What Dreams Are Made Of”

*February 16, 2019 9:35 am*

Welcome back to this dreamland! I woke up at 3:30 am to go to Intel on Monday and in the time it took to walk from the bus stop to the building my whole body was numb from the cold but “hey now, [I guess] this is what dreams are made of!”

It was exciting and nerve-wracking starting at Intel because it was a dive into the real world of working and engineering. While I have mentor support, I was left to truly be independent while working on this project. It reminded me when a teacher of mine once said, “Science is mostly taking a problem and not knowing where the heck to start in solving it.” The hardest thing for me, in the beginning, was realizing that I would have to change my approach when asking for help. I was unsure about the beginning of how to start my project because while I understand the concept conceptually, I have not had much experience with putting it into practice. When in school, it is easier because the teachers are always there to answer your questions but in a work setting, while I have the blessing of having supportive mentors who want me to succeed, they also have their jobs to attend to as well. It was definitely overwhelming at first but I learned to adjust quickly and setup checkmarks of accomplishments for myself along the way to help me stay motivated and focused. But now the doors have been opened and I am officially on the roster…there is no turning back now!

![intel lobby](attachments/intel-lobby.jpg)

![intel badge](attachments/intel-badge.jpg)

The first stage of my project is exploratory data analysis (EDA) which is the fancy way of saying look at what the data says on the first initial readings. But first a little more background into the setup of this project:

Background:

Upon prior research, and as mentioned, I found a study from the University of Wisconsin entitled, “The Neural Correlates of Dreaming.” This paper was designed to determine the activity in the brain that must be present in order to say someone is indeed dreaming or not when they sleep. They were able to accurately identify that high-frequency activity in the posterior cortical ‘hot zone’ in the brain signified that a person was having a dream experience. One element included was looking at individuals under rapid eye movement (REM) and nonrapid eye movement (NREM). After speaking with one the Ph.D. professors on this study he agreed to share the data from the project with me so I can isolate the dreaming brain and focus on looking at recall.

The data is organized in individual .mat files and is the electroencephalogram(EEG) of each dreaming brain. An electroencephalogram records brain waves and this is done through various electrode channels that are placed on the brain:

![eeg channel map](attachments/eeg-channel-map.png)

An added complexity is that I am working with time series data. So every recording was taken every second. There were 500 data samples per second equating to 150,000/5 minutes for just one individual and there are a total of 32 brain samples. Now if there is one thing to know about Machine Learning(ML) analyst and programmers it is that they like big data and they can not lie! The variables taken were the specific EEG channels, the time, and the number of awakenings that happened. After each awakening, (the number of awakenings differed from each person) the scientist calculated three things:

Whether the individual was under REM or not

Whether or not they reported a dream experience

Whether the individual recalled that dream experience

There are not many studies currently looking at dream recall. The ones that are have created a linear model for their analysis. I am looking to yield more accurate results by using a new approach, applying deep learning neural networks to the extraction and processing of EEG data. A neural network(NN) looks like this:

![neural network](attachments/neural-network.png)

Whereas a deep neural network(DNN) looks like this:’

![deep neural network](attachments/deep-neural-network.png)

When using a linear analysis, researchers take the variables and input them in a y = mx + b model and do a statistical analysis. In a nutshell, I think it is worth mentioning the hierarchy present with these different types of analysis. For instance, it goes from artificial intelligence -> machine learning -> neural networks with DNNs being a type of NN. So for neural networks, the input variables go through “hidden layers” as a way of decoding each variable on a deeper level to yield a more accurate correlation and output to the problem.  A deep neural network increases the number of layers and in order for this to work a LOT of data is required. However, if supplied with an adequate amount of data, this technique has a lot of potential to solve problems in the realm of engineering, business, etc. DNNs have already begun to be adopted by larger companies and it has become a valuable skill set to be able to apply DNNs to the extraction and processing of EEGs.

Exploratory Data Analysis:

So far at Intel, I have been instructed that my initial tasks to EDA are:

To translate the .mat (or Matlab files) of each individual brain into .csv or .npz files through python for better readability and to be able to plot the data on a graph

Apply rudimentary statistics to the raw EEG data. Doing so will yield a scatter plot with all the variables from the EEG file so I can determine the initial correlations between the variables and decide which ones will be most helpful and useful to me when doing my analysis

Determine which variables together and alone translate into recall, the question is: how can we characterize and differentiate recall based on the given variables and initial correlations?

After fully completing each one of these steps, my mentors will start guiding me on the best preprocessing techniques for formatting and labeling the data (more on this later). From there we will be able to decide which learning model will be best for training and testing the datasets to find neural correlations. I may have felt overwhelmed initially by my lack of knowledge on carrying out these tasks and by the time I was spending trying to understand/formulate a plan of action but I came to two realizations:

Stack Overflow and Google will indeed be my new best friends

A proper approach to tackling a ML problem requires about 80% of the time to be spent on EDA and looking at the data while 20% should be spent on the actual analysis and development of the algorithm to train/test the model

So…I guess I am doing something right!

From today’s post, I referenced:

Song – What Dreams Are Made Of; Artist: Hilary Duff

Song – Baby Got Back; Artist – Sir Mix-A-Lot

## Helping Hands: “You Make My Dreams Come True”

*February 26, 2019 10:16 am*

They say it takes a village to raise a child and what I am discovering is that it takes two villages, the country next door, and an extra alpaca to make a dream come true! This week was filled with lightheartedness and human kindness which together took away the overwhelming feelings of last week. The support and kindness from the people I met only reaffirm how blessed I am in this whole process which I am grateful for because it helps me to stay afloat when things get extra challenging.

My advisor, Claire, has been giving me an amplitude amount of opportunities to network around Intel. Each time I meet someone new I am always ready to play my game of twenty (plus) questions to learn as much as I can. I really connected with one guy I met, Aniekeme, because of the energy and humor he brings into the office. I learned that he has a passion for programming but currently works more with clients. Now there is a stigma around people who work desk jobs of them being really serious because of stressed deadlines and from doing work in a logical field. I will admit, I fell into the same mindset and let this be my hesitation in being sure that I wanted to pursue this field. However, Aniekeme showed me that it’s all about what you choose to bring to your work environment and how you choose to create your atmosphere. He adds color to the workplace because he is himself, humorous and friendly but serious when he needs to be. He may not always be programming but he was driven to this line of work by his passion which keeps him in good spirits. His perspective and humbling nature reminded me to not create a picture based off of popular opinion but rather create a picture that is made from my experience from following my passion and being myself.

He introduced me to another person, Rob, who was really intrigued by my project. He recommended this open software system, OpenVino, to put my algorithm in because it comes with a tool kit and the chance to easily transfer my algorithm into a physical device. Physical device hm….interesting….very interesting indeed.

So how is this dreamland going? Well with that we get into our friend EDA’s (exploratory data analysis) second part of the story.

EDA Part Two:

I met with one of my comentors, Mariano, to talk about the project. He is very passionate about this subject which made him very entertaining and easy to learn from. He also uses pictures and has a very interactive teaching technique. From him, I gained a better understanding of the process and direction of what it is I will be working on, which was great because in my opinion, understanding is the best gift.

So in the last post, I explained the hierarchy of things in artificial intelligence(AI). (AI -> machine learning -> deep learning). Now let me better illustrate why deep learning is a wonderful, beautiful thing:

![deep vs machine learning](attachments/deep-vs-machine-learning.png)

So if I wanted to tell you apart from your mom for instance, what features would I need to look at? Your eye shape, your hair color, etc. Well, deep learning uses an algorithm to determine all these features and picks out the ones that are important like hair color and filters out the features that are unimportant like how many ears you have. You both have the same number of ears so this feature would not be helpful in telling you two apart. If you step back from deep learning and just do machine learning then you have to do the filtering of these features yourself.

There are two variables to look at to see if deep learning can be a candidate for feature filtration:

1.) The number of Samples (n):

The number of samples is what you are going to use to build your algorithm. For me, a sample is each time someone was woken up from sleeping. However, the 32 individuals were woken up a different amount of times. For instance, person 21 was woken up 11 times so that is 11 samples, person 20 was woken up 5 times so 5 samples and so forth. When I add all of the awakenings, I get n = 283 samples

2.) The feature vectors (d):

The feature vectors are how many characteristics and features are present in each awakening. If we were looking at two people (you and your mom) the feature vector total would be all the possible features that tell you apart. For me, all of the features are the brain activity that was recorded by the EEG during an awakening. A graph of one awakening looks like this:

![one awakening](attachments/one-awakening.png)

That line has all the features for one awakening or in our other example, you or your mom. The flat parts of the line represent the insignificant features to answering our problem. For instance, in our example, the fact that you have two ears would be on the flat part of the line because everyone has two ears so that is not going to help us see that you are different from your mother. However, the peaks and raises represent the significant features like hair color. In total, for my research, this line has 150,000 features meaning 150,000 samples of brain activity. I other words, each awakening has 150,000 features so d = 150,000. In our example, your ears would be 1/150,000 features.

The problem is that when d is way bigger than n we get overfitting. This means that the algorithm will not predict recall accurately. Instead, it will only predict well for the data it already knows. It’s similar to if you already knew some of the questions before a test, you may do well on that test because you knew the answers but if given a new test you would have a hard time. But when n is bigger than d then we got ourselves a deep learning employee.

To fix the difference between the samples and feature vectors (n and d) I have to do dimensionality reduction to reduce the number of feature vectors. However, doing so will require me to take the machine learning approach with signal processing to pick out all the important features, in this case where all the peaks are in my graphs. However, I predict that I may find a way to use a deep neural network model when it comes to comparing the accuracy of predicting recall (More on this later). That my friends is called hacking the system!

So it looks like EDA will remain our main character for a little while longer.

Current Tasks:

Now you should get behind the glass because it is time to let the snake out to explore a little more. I will continue to use python to analyze each awakening line by:

Classifying each awakening line in our three categories: not dreaming, dreaming with recall, and dreaming without recall. The purple line above is an example of one awakening where when the person woke up they were not dreaming at all.

Look at all the awakening lines for the first class, that being not dreaming at all, and try to find similarities in the data peaks of each line. Then do the same for the other three classes.

By determining the similarities and irrelevant features, we are getting closer to really define what recall looks like from a data standpoint! Later on, we’ll be able to see what recall looks from a neural standpoint and hopefully determine which brain region are responsible for recall. Now I know I was a little vague on the specifics for the features in my project but stay tuned because we will be exploring that next.

Fin:

Time flies when you sleep, the next thing you know it’s morning. Time also flies when you are having fun. I want to say a sincere thank you to everyone thus far that has commented on and read my blog and helped me along. Truly, “You make my dreams come true!”  You didn’t think I would leave without a song reference, did you?

By the way, let me know if anything I explained was not clear that way I can be sure to improve next time! Come back on Thursdays and Saturdays as those will become my regular posting days and I’d love to have you back on this dreamland!

For today’s post I referenced:

Song – You Make My Dreams; Artist – Hall and Oats

## Ladies And Gentleman: “Life Is But A Dream”

*February 27, 2019 8:56 am*

One morning my advisor mentioned that she would be a little late coming into the office but that I could start working in the lobby. While I waited in the lobby, I started seeing all these men and women dressed up really professionally crowd in. There was not a single wrinkle in their clothes and I overheard that some of them came from out of state. I could tell they were there for a meeting or conference of some sort. All I saw were straight backs, polite smiles, and head nods. When I was observing their conversations I noted that everything seems better with a slight laugh. I am very excited especially when I see the women be so confident and sure in themselves, women power for the win. It is so thrilling to me because in this situation all the qualities I aspire to grow and have (such as strength, confidence, and leadership) are what is essential to make you thrive and succeed.

I loved the atmosphere that was in the room. The small talk, the anticipation, all of it was leading up to a big event. The fate of some new product or idea was about to be decided. I had a strong inclination to go and introduce myself and make conversation. I thought, what is the worst that can happen? Will this be the first adventure of the day? It took everything in me to sit in that chair and just wait. The only thing holding me to that chair was the responsibility I have as an intern. But even just observing was exciting. Aside from the demonstration of those qualities I mentioned, it’s like the feeling you get when you are about to perform a piece of music that you have been working on for months. Or the feeling you get when you are about to compete in a competition after endless hours of preparation. Right now it is my time to observe, later it will be my time to attend and hopefully speak.

It was a Wednesday when this happened and Michael, who is usually at the front desk and gives me my badge, was not there. I was wondering why this new crew was not saying anything about me just sitting there for all that time, perhaps just thought I was apart of that event. No…I think that idea just happened in my head! I am pretty sure that thought is more of me entertaining myself rather than having actual truth behind it.

But then there they went, into the secret chamber that is this conference? Presentation?

When my advisor, Claire, arrived and when I told her about the people in the lobby she mentioned how she is doing a conference with A.S.U later in March and was going to see if she could bring me. I asked and god listens. With that I left this dreamboat and to get back to my current dreamland I “rowed, rowed, rowed my boat gently down the stream. Merely, merrily, merrily, merrily life is but a dream.”

Our Friend EDA(Exploratory Data Analysis):

This is what you missed on the last week’s episode of EDA’s story:

(I will start putting this key at the end of each blog post for reference)

So I thought that I would show you guys a fuller picture of what the data looks like so far:

![eleven awakenings](attachments/eleven-awakenings.png)

This image is one individual, one EEG channel, and 11 awakenings (each awakening is a line). The key in this graph shows which awakening has which of our three classes. The time goes up to 150,000 seconds, coincidence? (wink, wink) I think not!

We still have too much data so my tasks are still to chuck down each line to just the important pieces. This was more of a recap of the recap so stay tuned for the rest of this week’s updates. As for my progress… I think this picture sums up how I am feeling:

For today’s post I referenced:

Song – Row Row Row Your Boat; Artist – Sophie Barker

## The Dream Team

*February 28, 2019 10:25 am*

Welcome back! If you are new to my blog, welcome, and I have a “Key + Updates” sheet at the end of this blog to help you catch up on what this project is about and where I am at. If you are revisiting, welcome back! I love a familiar reader!

One of my favorite outcomes of learning throughout this project is being able to have a conversation about my interests with the brain and engineering. I am happy to be able to be knowledgeable about this field, speak confidently about it, and formulate my own thoughts and opinions on it as well. A lady from Princeton interviewed me and asked about my opinion on the topic we were discussing regarding the brain. When she did I was able to completely express myself in how I felt and show my passion for it but also support my opinion/thought with the deeper knowledge I now have of the subject. Subsequently, and more so on the engineering side of things, I am able to get more jokes and relate to my mentors’ nerdy, technical sense of humor. Being able to understand a technical joke always delights me and in my opinion is a much better indicator of knowing that you learned and understand a concept compared to the metrics of a test.

This week I spoke more with one of my mentors, Marino, and I had a conference call with Indira who is familiar with EEGs but who also connected me with someone she worked with who knows more about the filtering process. All with the help of Claire who always gives me many avenues to help me succeed. And just like that, I am building my dream team.

As for what Mariano and I discussed, we were talking more about how I can filter and look at the data. The main points we discussed are:

Using a Transform such as:

Short time Fourier Transform

Continuous Wavelet Transform

The Transform just lets us plot the data with different variables on the axis. For instance, right now I look at the data on a graph where time is the x-axis and voltage is the y-axis. The transforms, however, may plot frequency on the x-axis and power density of the y-axis which will just help for visualization and analysis.

Using common filtering techniques to pick out the important features such as:

Spatial information

Spectral frequency

Temporal information

These techniques help to find which features of the data is important which is helpful with raw data because with raw data we have no idea what is important just by looking at it! It is like if you have a big box of green, blue, and yellow m&ms but you want to find the one m&m that is different from all of the rest. So what do you have to do? You need to figure out the most efficient way to filter out the green m&ms, then the red, etc. Now the task would be more difficult if you couldn’t differentiate the colors. Then you really couldn’t tell which m&m is important because they all look the same. The solution: you need an even more efficient way to filter out all the same colored m&ms without knowing which colors they are.

Well, that is all for now. Just remember that team work makes the dream work so I hope you all keep commenting and coming back (Thursdays and Saturdays) to be apart of my dream team!

Key + Updates

## A Detour: “Dream On” My Friends

*March 5, 2019 12:42 pm*

\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*

Have you ever since the movie Joy with Jennifer Lawrence? I am surprised I am referencing a movie since I hardly remember most of the ones I watch, (Maybe I should make an algorithm for that next!) but regardless, in the movie she plays a character who created a new mop and she wanted to sell her product. However, a bunch of people wanted to sell it their way and eventually told her that her idea was not going to be able to be produced. She stayed up day and night reading through all the technical papers and law forms because she believed in her product. She eventually figured out her way through the papers and was able to sell her mop in the way that she wanted. This story is a good example of why it is important to “dream on, dream on, dream until your dreams come true.”

This week I visited the EEG lab at A.S.U. and while my trip to A.S.U was informative, the main thing that was emphasized was that I need to read every research study I can regarding my topic and figure out how they analyzed the data and apply that to what I am doing now. I am ready to sit down and work through these papers because I know that I really want this to work, I really want to be successful, and I really want to understand what is going on and how to do my project. My only concern is that sometimes a feeling of anxiousness comes over me because I worry about how much time I am taking to read each paper or I am worrying about whether or not I am actually going to be able to thoroughly understand what is going on. But I will not let the feeling of anxiety overwhelm me and instead, I am going to let my dedication and interest in this project guide me.

But to close off, some miscellaneous information I got from the lab:

Dr. Brewer, one head of the lab, redesigned years worth of psychology methodologies and theories through working with EEGs

EEGLab is a common, successful platform to looking at data and to visualize it; Most published papers use this plugin – So I think I may switch over to using this for a while instead of using python which just means I would be using MatLab (A different programming language)

My advanced placement courses in Physics One and Two, specifically with circuits,  really helped to understand the fundamental the backend of how the EEGs work

One great thing about dreams is that they are unpredictable and can take on many forms and many directions, much like this project! Until next week, sleep well and “dream on” my friends.

Key:

Our Question: “Can we accurately predict, using AI algorithms, if an individual will remember their dream upon wakefulness?”

Data: We have raw EEG data for 32 individuals who were sleeping and each person was woken up from sleep a various amount of times, each awakening has raw EEG data

Number of EEG Channels: 256

Tasks: Figure out how to filter down and interpret the data

For today’s post I referenced:

Song – Dream On; Artist – Aerosmith

## Sleep Spindles: “Sweet Dreams Are Made Of These, Who Am I To Disagree”

*March 7, 2019 2:15 pm*

\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*

The entrance to this Dreamland is this way! I came across something really cool upon reading up on some research articles this week. I found this new term, “sleep spindles.” Sleep spindles are quick movements within a graph that happen during sleep and they look like this:

![sleep spindle](attachments/sleep-spindle.png)

These spindles are closely intertwined with dreaming. As the number of sleep spindles increase during sleep so does your dreaming frequency. Having more spindles and a higher dreaming frequency means you are in a deeper state of sleep and who doesn’t want to experience a deep sleep more often? Both of these things also signify a higher level of intelligence and memory. (Insert lame joke here: \*Hopefully the pathway to deep sleep is deep learning!\*) Accurately predicting dream recall is in the same category as sleep spindles and dreaming frequency so I am getting more excited as I become more knowledgeable about possible applications and significance of my research as it relates to intelligence, memory, etc. What if we can improve both of these things while also improving the ability to sleep? Can we create a sleep regimen based on our findings? Either way, I’m now realizing that “sweet dreams are made of these and who am I to disagree.”

As I read more I feel like we are on the path to discovering and creating a whole new world that’s shining, shimmering splendid.

Progress:

I explored the EEG lab (a resource recommended by A.S.U) but I realized that 1.) it is too slow and 2.) it uses Matlab which I had to admit was too much for me to try to learn in alignment with everything else. I was reassured by one of my mentors that Python and Anaconda is a good way to go. \*Sigh\* What a relief! I never knew how much I would appreciate snakes! (Python = Programming Language and Anaconda = The place where I run all of my code)

On Friday, I had the opportunity to speak with a guy named Vivek. He has worked directly with EEG filtering techniques and was able to help me navigate my course of action. Bless his heart for spending a little over an hour talking with me and explaining different filtering techniques. He also gave me hope of being able to do deep learning! (Persistence is key my friends) Anyway, the idea is that I aim to build two classifiers, or algorithms, and then compare the accuracies of both. The first being a Machine Learning algorithm and the second being a Deep Learning algorithm.

Path One: Machine Learning Algorithm

Apply the Butterworth Filter to the Data

Apply Fourier Transform

Apply PCA

Create Classifier

Path Two: Deep Learning – Convolutional Neural Network (CNN)

Apply the Butterworth Filter to the Data

Create CNN Classifier

Right now I am doing path one, number one so next post I will explain what the Butterworth filter is and does and the other parts as we go along. Now that I have a plan that I am confident in, I feel better despite still having to start from scratch at each step. I know my knowledge on the topics is growing more and more each day. But I feel like the progress of my actual project is not but now that I have the plan and a dream team, I am sure that will change soon.

My motto to being successful and working hard to achieve what I want or what is worth fighting for is: “It’s simple, but it’s not easy.” Until next time, sweet dreams.

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Data: Raw EEG sleeping brain data with 150,000 data points for 32 individuals

Task: Decrease the raw data by filtering out the noise, a.k.a the number of data points, so we can do analysis on it

We are trying to figure out which filtering techniques and classifying algorithms to use to best analyze and predict from our data. My goal is to not only use machine learning (ML) but deep learning (DL). However, there are required criteria that must be met to use either ML or DL. Currently, we are brainstorming possible techniques to work around the criteria difficulties so we can use both ML and DL.

## Butterworth: “In The Middle Of The Night, I Go Walkin’ In My Sleep”

*March 8, 2019 2:49 pm*

\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*

The dreamland awaits your return! In the last couple of posts, I explained my concern with time and the load of data I have.  I’ve been so focused on the end result and the outcome but then I came across this quote:

“Nature does not hurry and yet everything is accomplished”

Raymond Tang

This quote helped me to take a breath, slow down, and remember to just enjoy what it is I am doing now, and the journey along with it. Everything will happen the way it needs to.

Other news: I was fortunate to be able to add another member to my dream team. Her name is Christin and she is a python guru. I explained to her that I have my plan of action and my first step is to apply the Butterworth filter to my data.

Butterworth

The max frequency possible for any data point in my set to have is 500Hz. The Butterworth filter takes in a set range of frequencies say 0.3-50Hz and makes all the data in this range a flat line. Everything outside of this range is irrelevant and is attenuated. The methodology with how this filter works ensures that we do not lose any significant data outside of our frequency range. This process is similar to when you are listening to sound through a speaker. You just turn the volume up to listen to the low frequencies and thus you can hear the sound. So we chose a low frequency range and now we are just trying to increase the sound. Just like that we automatically shrink down our original 150,000 features, or data points, to  49.7 features! (Just a reminder a decrease in features will help us compare individuals, analyze the better data, and subsequently help with achieving a good, but not overfitting, accuracy.) Also, we don’t start exactly at zero because the EEG headset picks up on muscle movement, sweating, etc. which usually cause these lower frequency values. So pass a frequency range at 0.3 is our initial way of getting rid of most of those factors.

Well, I am just so grateful and excited that I’m able to get the butter method to work and see its worth before tonight because “In the middle of the night, I go walkin’ in my sleep from the mountains of faith to a river so deep.” Thanks for being here 🙂

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Data: Raw EEG sleeping brain data with 150,000 data points

Task: Decrease the number of data points by applying a filtering method

The first filtering method being: Butterworth

Possible Applications of Research: Improving memory and intelligence

For today’s post I referenced:

Song – River of Dreams; Artist – Billy Joel

## CORRECTIONS! *PLEASE READ BEFORE MOVING ON*

*March 18, 2019 8:46 am*

\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*

We interrupt your regularly scheduled program for this important message. Throughout this process, I have had to rapidly learn new concepts and techniques that I have never seen/learned before in a class or a project. Because of this, it has been extremely important in this process to not only learn but constantly unlearn to relearn again. I had some more meetings this week and discovered that the current methods I am using such as the Butterworth filter don’t work how I initially thought. My plans of action are still intact however this post is important for you dreamers and myself to conceptual understand the technical aspects of my project. (Also I am still aiming to build two classifiers and compare the accuracies which is why there are two plans) That said, I am going to go through my plans again as they have updated a bit but also explain what I previously misunderstood. I ask that you please bare with me as I clarify a couple of things.

Quick note: One thing I have not touched on much is that this data is time series data. This simply means that the data was collected in time

Plan One: To Create a Machine Learning Classifier

1.) Apply the Butterworth filter to my data

The Butterworth filter takes the 150,000 samples of data I have for each time a person woke up and it filters it within a frequency range. For instance, my data will be filtered from 0.3Hz – 50Hz (The frequency range I chose). This frequency range was chosen because it will likely tell us the most about dream recall. That means that any data collected outside this frequency range will not be looked at.

However, what I got wrong before was thinking that this means the features/number of data points decreased. Before, I assumed that the features were frequencies and that each data point represented one frequency. If this was the case then the features/number of data points would have decreased. So we’re still looking at 150,000 data points but only inside this frequency range. Actually decreasing the features is left to the following steps.

2.) Apply tsfresh method to the filtered data

Tsfresh is a python command. It is a command specifically used to calculate and extract features on time series data. This method does three things

Calculates over 50 statistical features

Evaluates their power and importance using statistics to determine which features are relevant

Extracts those important features

I already love this method and I see this being very useful compared to other analysis techniques. So moving forward we define our features not as frequencies(which I did with the Butterworth) but as statistical measurements which set us up great for building a machine learning algorithm.

3.) Apply the Fourier Transform to the data

What I understand now is that this transform is specifically used to decrease the number of data points that we have based on feature importance. This method does what I originally thought the Butterworth method was doing, decreasing the features. But this will be further explained in a future post.

4.) Apply PCA: To be further explained

5.) Build a Machine Learning Classifier

Summary: Filter Data -> Determine important features -> Extract important features ->Decrease data points based on unimportant features -> Create algorithm

Plan Two: To Create a Deep Learning Classifier

1.) Apply Butterworth filter to the raw data

2.) Possibly look at the data in windows

For our data, 500 samples were taken per second. This adds up to be 150,000 samples for five minutes. If we have time to create a deep learning algorithm then it might be the case that we look at smaller windows such as a one-second window with only 500 samples instead of looking at the whole five minutes at once.

3.) Build a deep learning algorithm

The deep learning algorithm determines the features, decreases them, and handles all the heavy work on its own

These plans may continue to update and slightly alter but otherwise, they’re good to go. For me, this post was important to clarify the conceptual misunderstandings I had that I talked about in previous posts. I apologize for the confusion. Let me know if this makes sense and if you have any questions. Now your regularly scheduled program will resume next time.

End

KEY – If you are new or need a refresher:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Data: We received raw EEG brain data from the University of Wisconsin Madison

The data is from 32 individuals who were sleeping when the data was recorded

Each person was woken up a random number of times (For instance person 21 was awakened eleven times while person 2 was awakened five times)

For each time a person woke up there are 150,000 data points to analyze.

Task: To take the 150,000 data points from each awakening and decide which features are important. Then decrease the number of data points based on the features that are not important.

## Why: “You May Say, I’m A Dreamer…”

*March 18, 2019 8:52 am*

\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*

Good morning my friends, “You may say I’m dreamer…but I’m not the only one. [And if you are new then] I hope someday you will join us and the world will be as one.” Although a little lengthy, this post is indeed one of my favorites because I begin to explain why this research is important to me so I hope you enjoy it.

Today, I wanted to pivot a little bit and dive into one question, why do we care about dream recall (DR)? You may have forgotten to fully consider this question up until this point so I wanted to provide a little more insight. My analysis has not been conducted but based on my research and understanding of what I am working with more and more each day, here are some possible avenues for significance and why we care about DR research.

Significance:

1.) Having a more clearly defined pathway of Dream recall in literature

Dreaming and specifically, dream recall is still not fully understood or defined. My research of finding the neural correlates of DR will help create a reliable understanding of dream recall which will help future studies that take this concept further. If by chance I discover a new area of the brain that is a strong neural correlate of dream recall than was previously reported, then I will also be adding a new perspective to current dreaming research.

2.) Beginning to understand episodic memory

There is a close relationship between episodic memory and dream recall. It’s known that we forget our dreams when we wake up because our episodic memory is not fully woken up itself. This impairs the memory of a dream being converted into long term memory. Not many studies have yet been done on episodic memory. It is possible that the neural correlates of dream recall are closely related to the correlates of episodic memory and thus can open more conversation on the area of study.

Based on my end results the significance of this research may change and/or just be more clearly defined with what I discover. However, I reached out to a professor at the University of Berkeley who has a Ph.D. in neuroscience and cross-checked with him these ideas of significance, he confirmed that the ideas above are consistent and make sense with my current research.

One area of significance I am still exploring is how this research is related to the studies about consciousness. There are studies and theories that try to find which brain regions contribute to having an experience and thus being conscious. From the University of Wisconsin’s original study, it seems that the posterior cortical hot zone (temporoparietal junction) is an area that heavily influences the creation of the dream experience. While consciousness is carefully defined it is safe to say that precepts such as memory and thought are indications of having an experience. Since dream recall seems to have a close relationship with memory, I imagine that finding the neural correlates of recall will indeed be significant to the study of consciousness in some way. But my confirmations of this are pending!

This my friends and fellow dreamers is the biggest reason why I chose this research topic. I saw the major possibilities of connecting dream research to the understanding of consciousness. The idea of consciousness fascinates me because it’s what drives each of our individual human experiences to be unique but it also opens the door to understanding current disorders that have come about due to a loss of or impairment of consciousness such as dementia or amnesia. I like this area of study because I am able to objectively look at consciousness without having its definition of implications interfere with mine or others’ personal beliefs of what consciousness is. I can just look at experience from the point of view of the brain. The idea of it and how it works in our brains really excites me because of all the possible applications that can be created from it to help us as individuals under our experience or recover from one of these disorders and that, in my opinion….is incredible.

Well, that concludes this post for today. I hope you all enjoyed this little bit of insight. 🙂 See you dreamers next time!

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Data: Received from the University of Wisconsin Madison, EEG sleeping brain data with 150,000 data points

Task: Decrease the number of data points by applying a filtering method

Plan of action to decrease the number of data points and make the predictions to answer our question

Plan One:

Apply Butterworth Filter

Apply Fourier Transform Filter

Apply PCA Filter

Create Machine Learning Classifier

Plane Two:

Apply Butterworth Filter

Create a Deep Learning Classifier

For Today’s post I referenced:

Song – Imagine; Artist – John Lennon

## Progress: “Only In My Dreams”

*March 20, 2019 1:38 pm*

\*\*If you are really interested/following the technical parts of this project really closely then please go back and read my corrections blog\*\*

\*\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*\*

We are at the midway point which means that this dream will soon come to an end. By the end, I just hope I don’t wake up and say that all of this “as real as it may seem, it was only in my dreams!”

My advisor Claire stepped out of the office this week. Anikeme, who I met a little while back, watched over me the first day she was gone. Around lunchtime, him, two other Intel employees, and I went out to lunch. During lunch, we had a debate about having a profession in hardware versus having a profession in software. I was on the side of software but at the end of the lunch I said, “Well at the end of the day, don’t we need both because we all work together!” I can hear my mom joking with me and saying “nerd alert!”  On the second day Kenny, a new member of the dream team, watched over me and we went out to lunch with one of his Intel coworkers. We talked about the software company Kenny tried to start once and his journey with it. It was nice because I felt comfortable to be myself and it was a great way to get some new perspective and hear about their experiences. But at the end of the day, all I could think was, “What a blessing….this is what I call first class networking!”

As for progress on my project, I am very happy to say that the gears finally received some needed oil and everything is finally moving. I finally got Butterworth to work and confirmed my results with Vivek. The only important thing here is that now the data is filtered between 0.3 – 50Hz instead of 0 – 500Hz. So now we have less noise in the data.

![butterworth before after](attachments/butterworth-before-after.png)

As an interior designer would say, “Here is the before…and here is the after:”

Part one done and check! Dream on my friends 🙂

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Data: We received raw EEG brain data from the University of Wisconsin Madison

Each observation of data has 150,000 data points

Task: To decrease the 150,000 data points by deciding which features are important and which ones are not

My current plan of action -> Apply Butterworth filter, Apply Fourier Transform, Build Machine Learning Classifier

To learn more about the technical aspects and what the Butterworth filter, Fourier transform, etc. is then visit my blog about “CORRECTIONS!” first

For Today’s Post I Referenced:

Song – Only In My Dreams; Artist – Debbie Gibson

## Taking Steps: “Dream If You Can A Courtyard”

*March 25, 2019 1:08 pm*

\*\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*\*

I painted this picture before, “dream if you can a courtyard, an ocean of violets in bloom.” Actually, no but thank you, Prince. I mean the picture where engineers are known for sitting down most of the day. Well when I was with Anikeme this week, I learned that he frequently takes walks around the building. But the funny thing was is that he is not the only one who does this. We actually ended up seeing the same set of people also walking around at that time and by the third time of our paths crossing they said to us, “The next time you are going to go for a walk, let us know and we will join you.” It’s almost like they are your neighbors from down the street and they are asking to join you for a walk around the neighborhood. Which I mean, it works because Intel is so big and is like a labyrinth so there are so many different paths to explore! But as Anikeme always says, “We gotta get our 10,000 steps in.”

As for my project, you know the joke that goes:

I’ve always had an interest in my subjects especially Math but I do recall Physics being extra challenging and wondering how it’s counterintuitive nature would be helpful to me personally. Well, I just began the part of my project where I will be doing most of my analysis which is with the Fourier Transform. Essentially, this transform will take my filtered data and instead of looking at my data on a graph of voltage versus time, I will be looking at my data on a graph of frequency versus amplitude. The resulting output will be a sum of power values. So my Physics 2 lessons on waveforms and frequency and my Calculus lessons on integrals are really becoming handy! I just think it’s very fulfilling to apply and understand these concepts outside of the classroom. Until next time my fellow dreamers. 🙂

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Data: We received raw EEG brain data from the University of Wisconsin Madison

Each observation of data has 150,000 data points

Task: To decrease the 150,000 data points by deciding which features are important and which ones are not

My current plan of action -> Apply Butterworth filter, Apply Fourier Transform, Build Machine Learning Classifier

To learn more about the technical aspects and what the Butterworth filter, Fourier transform, etc. is then visit my blog about “CORRECTIONS!” (March 18th blog, 8:46 am)

For Today’s Post I Referenced:

Song – When Doves Cry; Artist – Prince

## EGGS: “A Dream Needs Believin'”

*March 28, 2019 9:57 am*

\*\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*\*

Welcome back dream team. I think we all should petition to get the acronym for electroencephalogram changed from EEG to EGG, who is with me?

I am just always having to check to make sure I don’t write “eggs” in my emails! Anyways, on another note, I was just thinking how I wish I could explain all the little jokes and delightful interactions I have had throughout this process but I know I couldn’t recreate those moments and do them justice. These moments are what make this whole process feel so special and unreal. But like an old friend of mine once shared with me, “A dream needs believin’ to [feel] like the real thing, like some stranger you recognize.”

This week, I dove into a little topic called feature engineering this week. This type of engineering is…well just that, hand choosing the features you work with instead of having a machine chose them for us. With all this exposure to different types of engineers, I feel like I have been working in multiple different professions all at once!

Feature Engineering

Remember when I used the example that if I wanted to differentiate you from your mom and I had never met either of you before, then I would have to look at your features? I mentioned how some features are unimportant, such as the number of ears you have, because that wouldn’t help tell you apart. While others, such as eye color can be somewhat more significant. Well through the Fourier Transform I discovered and defined that the features of my data are power values. With the Fourier Transform, I took my filtered data of 0.3-50Hz and split it up into four small bins to represent delta(1-4 Hz), theta(4-8 Hz), alpha(8-14 Hz), and high(20-50 Hz) frequency bands. (The values in between those bins I didn’t include because they typically contain artifacts so I excluded them) So then my algorithm will look at average power values across these different frequency bins for the 256 channels and find which power values across all the channels are important for detecting recall. That said, having four bins means that instead of having 150,000 features per channel now we are looking at 4 features per channel…..Let that sink, my friends, because I am pretty happy about it 🙂

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Data: We received raw EEG brain data from the University of Wisconsin Madison

Task: To decrease the 150,000 data points by deciding which features are important and which ones are not

My current plan of action -> Apply Butterworth filter, Apply Fourier Transform, Build Machine Learning Classifier

To learn more about the technical aspects and what the Butterworth filter, Fourier transform, etc. is then visit my blog about “CORRECTIONS!” (March 18th blog, 8:46 am)

Each observation of data has 150,000 data points for 256 EEG channels

For Today’s Post I Referenced:

Song – A Soft Place To Land; Artist – Sara Bareilles

## Side Effects: “These Dreams Go On…”

*April 1, 2019 10:57 am*

\*\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*\*

Attention to all of you dreamers, I am prescribing all of you with 8 hours of sleep because I know that “These dreams go on when I close my eyes.” We all go through what is called sleep cycles and each sleep cycle has four stages of sleep:

Stage One:  (NREM) Light sleep

Stage Two: (NREM) sleep spindles/k complexes occur

(If you want to know more about these terms, revisit blog “Sleep Spindles” March 7th, 2:15 pm)

Stage Three: (NREM) Deep NREM; Sleepwalking, sleep talking, etc can occur

Stage Four: (REM) dreaming; It’s easier to wake up in this stage

One cycle is 90 minutes. If you sleep eight hours that gives you time to go through 5 cycles plus some extra change so that you can have time to fall asleep. If you ever chose to take a nap, set your alarm for 1hr and 45 minutes to 2 hours because this gives you time to fall asleep and go through one sleep cycle. Either way, if you go through an adequate amount of sleep cycles and don’t interrupt your sleep cycles in between, I assure you with practice it can be life-changing. So in honor of James Corden:

The side effects may include low energy, short temper, and your loved ones labeling you as the “grumpy” dwarf so it is crucial you take this medication every 24 hours. Now I am not a doctor but I am a highly skilled researcher…maybe 🙂

As far as my project goes, there is one thing I wanted to mention. Last post I explained how my features, or data points, are now defined as power values. As I am working on the analysis I realize that another unforeseen feature is the number of channels. I have 256 for each person but not each channel will be telling of dream recall. Before we had 150,000 x 256 features. Now we have 4 x 256 which is a big accomplishment but our next step now is to decrease the number of channels that we have. If the product of those two things is less than 287 then that would be ideal to feed into our algorithm. The reason for this is something I mentioned before about wanting the number of samples to be more than the number of features to create a good, AI classifier. Right now our samples equal 287 so we want the product of our features to be less. We are on our way!

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Data: We received raw EEG brain data with 256 channels from the University of Wisconsin Madison, we filtered it and did some spectral analysis

Task – To create an AI classifier, to do so we need:

Figure out which parts of the data we can decrease and then put everything in our classifier to train and predict

My current plan of action -> Apply Butterworth filter, Apply Fourier Transform, Build Machine Learning Classifier

To learn more about the technical aspects such as Butterworth filter, Fourier transform, etc. then visit my blog about “CORRECTIONS!” (March 18th, 8:46 am)

To read more about the technical aspects on how I decreased my features, visit my blog “EGGS” (March 28th, 9:57 am)

For Today’s Post I Referenced:

Song – These Dreams; Artist – Heart

## Seam A Dream

*April 4, 2019 10:06 am*

\*\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*\*

Coding errors are like pimples. They always pop up, especially in the worst times like when you are about to have picture day. You think, wow my face is really cleared up right now, this is great! But then…bam another pimple shows up! Just your luck.

But one thing is for sure, and that is when you pop a pimple you feel pretty darn accomplished. Now just translate these same feelings to programming errors and you can imagine the whirlwind I am currently facing! But on that note, welcome back fellow dreamers.

So for our classification problem, we have three classes. Either a person did not dream, they did dream but said they do not recall, or they did dream but they said that they do recall. We have filtered all the data and selected the features we needed, now it is time to build the classifier to take this data and the selected features to train it to classify these three classes. I have decided that the classifier I will be using first is a machine learning algorithm called a Support Vector Machine(SVM). (In terms of the last post, what I was reminded of is that for machine learning the number of features can be larger than the number of samples (just not for deep learning) so for now, we will stick with the 256×4 features.) Here is an example of SVM:

![svm](attachments/svm.png)

Let’s say the red dots represent dogs and the blue dots represent cats. For our data, the points are not separated as nicely and they will be more spread out and clumped together. So the hyperplane, or line down the middle, will keep adjusting until it can group and separate the classes as much as possible. Let’s see how this goes…wish me luck! Hopefully, some of the errors take a vacation, they need it because they sure do work a lot.

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Task: To create/train a machine learning algorithm to predict recall

My current plan of action -> Apply Butterworth filter(done), Apply Fourier Transform(done), Build Machine Learning Classifier

To learn more about the technical aspects and what the Butterworth filter, Fourier transform, etc. is then visit my blog about “CORRECTIONS!” (March 18th blog, 8:46 am)

The significance of this research include but are not limited to:

Verifying a more efficient way to look at/analyze brain data

Begin to find the neural correlates of episodic memory as it relates to recall

## A Fear Come True: “Wildest Dreams (Ah Ah)”

*April 9, 2019 10:53 am*

\*\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*\*

This week, I went through the biggest fear for any programmer. The kind of fear that you hope only happens “just in your wildest dreams (ah ah).” But no, this very much happened in real life… The hard drive where I have all my data and code stopped working. My computer couldn’t recognize it and I had enough reason to believe that everything was corrupted.

Although I have everything backed up, the way all the code runs is through a directory on my computer so I was not able to run anything. These problems are frustrating but the key is to be as patient as possible considering that a lot to do with the problem is out of your control. I would say I could definitely improve in this department. But this was a major set back in terms of progress needing to be made. But, I believe it is fixed now but I have to try it a couple more times before I am fully confident. But sheesh, that was not a fun 48 hours.

I always like to take a step back from being inside the bubble of what is going on to look at the big picture and then ask myself, “Why is this happening right now? What is it that I need to learn from this?” I still have to ponder some more but I think it was a test to see how I would handle this situation because God knows with the field I am going into, this probably won’t be the first time I encounter a problem like this.

it’s funny how right when I was about to start building the Support Vector Machine classifier I get the biggest pimple of all! (Refer to the last post to understand the reference) The only concern I have now if my hard drive is able to work again is the speed. Now that I am getting ready to train the classifier I need to combine all 32 Matlab files for the 32 people into one algorithm and each file is approximately 1.2 GB large. Right now my computer is not that powerful and so it may take a good few minutes to run everything which makes it difficult to quickly solve errors and rerun. But these are just concerns, every problem has a solution so it’s nothing we can’t handle. I don’t know of any journey that is completely smooth so I guess we are still right on track! Stay tuned fellow dreamers…

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?” (Recall is an individual’s ability to remember their dream when they wake up)

Background: We are doing original research since AI has never been applied to this classification problem; The branches of AI that we are using are Machine Learning and Deep Learning

Task: To create/train a machine learning algorithm to predict recall

We will be building a Support Vector Machine for the classification

To learn more about the technical aspects then visit my blog, “CORRECTIONS!” (March 18th blog, 8:46 am) and my blog “EGGS” (March 28th blog, 9:57 am)

The significance of this research include but are not limited to:

Verifying a more efficient way to look at/analyze brain data

Begin to find the neural correlates of episodic memory as it relates to recall

For Today’s Post I Referenced:

Song – Wildest Dreams; Artist – Taylor Swift

## Consciousness: “It’s Never Quite As It Seems”

*April 12, 2019 4:17 pm*

\*\*If you are a new reader head down to the bottom and look at the key to help you catch up on what this project is about and where I am at\*\*

Hello dreamers, welcome back to channel 256. I am happy to say that as of the last post, I have recovered from the nightmare and everything has been saved! However, I didn’t think speed would be my biggest issue. I can definitely say that “In my dreams, it is never quite as it seems”

(Me while waiting for my code to finish!)

We will just let everything run in the background for a while as I pivot to talk about a particularly sensitive topic I keep brushing on and that is, consciousness. Keep in mind this post may not be for everyone but I hope you find it insightful.

This term takes on different meanings but in general, this term (as defined by the online dictionary) is defined as, “the state of being awake and aware of one’s surroundings.” I’ve always viewed consciousness as the human experience. There is a heavy debate on whether current Artificial Intelligence and automotive systems can be conscious. Whether or not they can be depends on the definition. But I don’t believe that consciousness can ever be replicated in a system. I don’t think consciousness is meant to. Consciousness is apart of nature, in essence, it is the nature within us, and it is the nature that is us. The reason why I am intrigued and want to pursue the study of consciousness from a computational neuroscience perspective is not because I personally aim to be apart of the projects that want to replicate it with a different definition of consciousness in mind, but because I want to be apart of the projects working to understand it from a more objective point of view. I want to look at how the brain orchestrates the human experience across individuals from an object point of view for the purposes of keeping an open mind and not conflicting with the beliefs of others as well as my own. I have mentioned it before that I believe studying and building applications inspired by conscious can help us understand ourselves and each other as well as help those who have chronic disorders as a result of an impairment of consciousness. I still fully believe that and that is why I want to research, study, and build these applications because I believe it can help improve the human experience BUT not necessarily redefine consciousness in a way that’s different from individuals’ current beliefs.

What I want to convey here is that despite the impressions my rather scientific and technological topic of research may give you, my goal and opinion is not so black and white. I wanted to use this post as an opportunity for clarification and while I could continue talking about this for hours, I have to go pop some more pimples! (see a previous post to understand the reference) Thank you for reading my friends, now back to your regularly scheduled program…

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?”

Background: We are doing original research since AI has never been applied to this classification problem; We are analyzing EEG data taken from a 256 channel headpiece

The significance of this research include but are not limited to:

Verifying a more efficient way to look at/analyze brain data

Begin to find the neural correlates of episodic memory as it relates to recall

To learn more about the technical aspects then visit my blog, “CORRECTIONS!” (March 18th blog, 8:46 am), my blog “EGGS” (March 28th blog, 9:57 am), and my blog “Seam A Dream” (April 4th blog, 10:06 am)

For Today’s Post I Referenced:

Song – Dreams; Artist – The Cranberries

## Awkward: “Dreams You’d Like To Sell?”

*April 17, 2019 2:57 pm*

\*\*If you are a new reader or need a refresher, head down to the bottom and look at the key to help you catch up on what this project is about\*\*

Do you want to know one thing that is still awkward for me even after going through this journey for two months now? It’s that moment when I am going to have a meeting with someone, mind you I am referring to someone that I have already met before, and when they walk into the room you don’t know if you are supposed to shake hands or just say hello. It’s like if you go in for a high five but the other person goes in for a first bump. Then you both quickly switch to what the other person was doing and it’s a whole mess! And then that person finally realizes that your preferred style is to just say hello but then that’s when you just started to get use to making sure to shake hands at the beginning of the meeting! I try to wait for a second to see what they will do first but then they also wait for a second to see what I would do so that strategy does not work. Please you guys if you know the rule of thumb, let me know.

(ME!)

I often find myself laughing internally at how I constantly excel at making these moments awkward. Seriously, if I got a dime for every time this happened, I would have two dollars. With two dollars I can pay for an all-day bus pass. With this bus pass, I can go all the way back to Intel to make some more dimes! Anyways, back to the dream. I am almost done with my project and yet I don’t want to jinx it because there are so many times when it seems like I won’t be able to finish. I am currently working on using a clustering machine learning algorithm called K Means to get rid of the irrelevant channels I have for this particular problem. Then putting it into a Support Vector Machine algorithm shouldn’t be too bad. (Knock on wood) Other than that we sit, wait, pop, sleep, and dream… With only two more blogs left, my presentation coming up on May 4th, and all that’s left to do is pray for results all I have to say is, just like my English teacher always told us, “Have you any dreams you’d like to sell?” I am just joking she didn’t say that Fleetwood Mac did but regardless I don’t have any dreams currently on the market, I think I would like to keep all of them and continue to be the only stockholder for right now!  But she did always say, “See you on the other side.”

End

If you are new or need a refresher here is a key:

Our Question: “Can we accurately predict, with Artificial Intelligence algorithms, if an individual will likely recall their dream when they wake up?” (Recall is an individual’s ability to remember their dream when they wake up)

Background: We are doing an original research topic by applying AI to this Dream Recall problem and comparing the accuracy of an AI algorithm to a signal processing algorithm

Key Terminology: Pimples = Coding errors, 256 = Number of channels that captured all the data, Pop = Refers to solving the coding errors

The significance of this research include but are not limited to:

Verifying a more efficient way to look at/analyze brain data

Begin to find the neural correlates of episodic memory as it relates to recall

To learn more about the technical aspects then visit my blog, “CORRECTIONS!” (March 18th blog, 8:46 am), my blog “EGGS” (March 28th blog, 9:57 am), and my blog “Seam A Dream” (April 4th blog, 10:06 am); To get a better idea of the setup and introduction to this problem, visit “Internship: This is What Dream Are Made Of” (February 16th blog, 9:35 am)

For Today’s Post I Referenced:

Song – Dreams; Artist – Fleetwood Mac

## Control Save: “Dreamers Disease”

*April 24, 2019 12:28 pm*

Sometimes I aggressively press control save (yes, I have windows) on my computer 10 times in a row like if a meteor was going to hit my computer right now, my computer would be destroyed… but at least everything would be saved! That is how I see this moment, wanting to save everything so that when everything is done this is still here…

Well dreamers, right now my code works completely but takes 9 hours, 32 minutes, and 45 seconds to run. My oh my. But as I tweak and finish everything up I keep humming, “where are the kids? We got the dreamers disease” because let me tell you up until the very end I am still dreaming, hoping, and praying for a good outcome for this approach to this classification problem. Doing original research has been challenging, rewarding, eye-opening, and an interesting way to see/apply my class subjects such as physics outside of the classroom. My next post will be my last and should detail the final results. I plan (although subject to change) to include my final report in the last blog if your interested in reviewing more of what I didn’t cover. Thank you for being here through this journey, your comments have made me smile 🙂

End

For Today’s Post I Referenced:

Song – You Get What You Give; Artist – New Radicals

## If You Ever Remember: “It Was All A Dream”

*May 7, 2019 1:48 pm*

Well folks, I couldn’t even begin to convey all that I went through from the last post and this one but it is definitely something for the history books!

Miscellaneous:

Remember when I said that my code takes 9+ hours to run…well turns out that was just for a fraction of my data. Running everything actually takes 17 + hours…

I had to get new memory and manually install it into my computer…

I gave my presentation with Intel, it was my first time with a technical audience but the response was very good ( My presentation @ BASIS is approaching!)

I truly have worked with the best people I could have ever asked for

Anyway, to the results we go! So I ended up running two different models: A support vector machine and a random forest classifier. There are different ways to represent the results but the biggest difference between the two models was the confusion matrix which compares your prediction values with your actual values.

What you are more or less expecting from a confusion matrix is this:

[[V 0 0

0 V 0

0 0 V]]

Confusion Matrix for SVM:

[[104 33 54]

70  40 46

93 49  53]]

Confusion Matrix for Random Forest:

[[4 2 4]

[7 3 1 ]

[9 2 4]]

So just by changing the models, we see that the results changed significantly and although still not quite ideal, the random forest classifier predicted way better than the SVM. With all the advice and support I still have from my amazing new network, I am confident that a little tweaking will give me more of the results I am looking for. As of right now in terms of the final prediction and score, I am not ready to detail those quite yet. I want to improve my current algorithms before I am comfortable with the final result I receive from them.

Sorry if that leaves a little bit of a cliffhanger but maybe there will be a sequel to this project in the future… But for now, just know that “it was all a dream” and I hope you all sleep peacefully. And if you ever remember your dreams…give me a call 🙂 Good Night everyone.

End

For Today’s Post I referenced:

Song – Juicy; Artist – Biggie Smalls
