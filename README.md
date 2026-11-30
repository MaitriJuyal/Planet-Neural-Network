Here is the question which I tried to find - Can a neutral network tell a planet from a flare? 
I am an year 13 student right now and I created my first, very own small python project using real data from NASA's Tess telescope
I downloaded the brightness data for the star HD 1581 (which like our but very quiet and does not have any planet dips or flares). Then I cleaned the data to remove missing values or any telescope glitches before flattening the slow changes. I cut the data into 161 pieces (about 100 measurements each).
After that I added a fake planet dip to around half of the pieces and labled each piece "planet" or "no planet". 
I used scikit learn MLPClassifier as my neutral network and let it practice with about 75% of the pieces and the on 25% i tested the neutral network. 
The test was on the real flares from the star AU Mic. 

What I learned from my program is that when a neutral network is trained on the raw brightness values, it was only able to score 50%, which is basically just guessing it.then I understood that the differences was way too tiny for it to learn from. So i rescaled the data and it scored 100% on training pieces and 95% on test pieces it never saw. And for the real test (AU Mic) it was able to call 0 out of 15 flares  with 100% confidence. 
I think it probably got the flares right because it only learned "planet = points go down", and flares go up, not because it understands what a planet is. It was also 100% confident about something completely new to it, which shows that confidence is not the same as understanding.
