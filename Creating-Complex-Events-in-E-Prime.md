The experiment I am using for this tutorial is a simple Oddball task. A fixation appears for 2000ms. Afterwards, a colored square appears for 1000ms. In 20% of trials, a red square appears (the “oddball”), whereas a blue square appears for the remaining 80% of trials. Participants are instructed to press the SPACE key when a red square (the “oddball”) appears. Each square is followed by a blank screen for 1000ms. The oddball task is a traditional experiment to record the P300, a positive event-related potential that occurs approximately 300ms after stimulus (the colored square) onset. In the 20% of trials the oddball appears, a higher P300 amplitude is observed (see [P300 (neuroscience) - Wikipedia](https://en.wikipedia.org/wiki/P300_(neuroscience)))

The Oddball task presents either a standard or target stimulus. In this experiment, the target stimulus is a red square, whereas the standard stimulus is a blue square. We want to create an event when the oddball is displayed, but we want the event name to convey exactly which stimulus (target or standard) was displayed. To do this, we’ll have to create a custom script. Begin by dragging an InLine script just before the Oddball object. In the example below, the script is named BallType.


![image](https://github.com/Colton127/eprime_event_recorder/assets/20976940/9d318192-7ec1-4abf-b54d-4b91fc4288fd)

 
 
Now, open the script and input the code below. 

![image](https://github.com/Colton127/eprime_event_recorder/assets/20976940/665866a8-7fd6-4f75-bcb0-88bd0d82ddea)

 

To understand what’s happening, have a look at the Oddball List located here:

![image](https://github.com/Colton127/eprime_event_recorder/assets/20976940/48779f68-5826-4987-b518-2074b06c5704)

 
 
Look at the list below. The attribute “ColorName” specifies which stimulus to present (blue or red). During the experiment, E-Prime randomizes the order of list. What our code specified in “BallType” does is reference “Oddball”, the currently selected item from the list. It retrieves the attribute “ColorName” and checks if it is equal to “Red”. If so, it sends the event “targetBallOnSet2”, which is the event for the onset of the target stimulus. Otherwise, the script sends the event “standardBallOnSet3”. 

![image](https://github.com/Colton127/eprime_event_recorder/assets/20976940/00383dca-a3ee-44fc-955e-dfaf52bb9891)


Now we want to record an event when a participant correctly responds to the target stimulus. This event will only occur when the participant hits the SPACE key when a red stimulus (the target) is displayed. Notice the “CorrectResponse” column above in the Oddball list pictured above. In this list, “SPACE” is the CorrectResponse to the oddball. While “X” is specified as the CorrectResponse for the other colors, this is just a placeholder. Participants aren’t expected to hit anything when blue appears. 

![image](https://github.com/Colton127/eprime_event_recorder/assets/20976940/61ff6163-ed55-485b-9014-9cee19235090)

 

Look under the “Duration/Input” property of the Ball object to understand why this is formatted in such a way. Both the allowable key and the correct key are the “CorrectResponse” column under the currently selected list item. 
As you can see, the only key participants are allowed to press is “[CorrectResponse]”, which is the value of the CorrectResponse of the currently selected list item.
 
Now, head over to the Task Events tab and add an event for “Ball.Keyboard(1).Press”.

![image](https://github.com/Colton127/eprime_event_recorder/assets/20976940/bcfa14b3-4e93-4556-ba83-7793ae3312ea)

 
Here’s what’s happening: we specified that the only key E-Prime will respond to is [CorrectResponse]. We then added an event for Keyboard pressed. This event is only triggered if an allowed key (in this case, the SPACEBAR) is pressed. 
For example, with this setting, if a participant presses the SPACE bar while a blue square appears, no event is added, because the “CorrectResponse” for blue squares is “X”. (Hint: If a participant accidentally hits “X” when a blue square is displayed, this event will also be triggered. As a result, “X” may not be the best placeholder.) 
View more on conditional triggers here: https://support.pstnet.com/hc/en-us/articles/115001552828-Conditional-Trigger-Task-Events-29972-


There’s another way to accomplish the above using a script, with the addition of logging an event if the participant failed to respond to the oddball. To do this, we’ll want to add an InLine script just after the Ball object. In this example, the script is named “BallResponse”.

![image](https://github.com/Colton127/eprime_event_recorder/assets/20976940/d9fecfa2-9734-416f-9014-8af5e47297fd)

 
Within BallResponse is the following:

![image](https://github.com/Colton127/eprime_event_recorder/assets/20976940/5a947af3-c9e2-493c-99fe-c565f45d2c91)

 
Let’s dive into what is happening here. First, we only want to log a correct or incorrect response if the target (red) appears. We aren’t having our participant respond to blue, so there’s no correct or incorrect. Thus, the first conditional statement If Oddball.GetCurrentAttrib(“ColorName”) = “Red” checks to ensure current stimulus is the target stimulus (the red square). In this line of code, Oddball corresponds to the current item from the Oddball list, and the attribute for “ColorName” is retrieved.  
Afterwards, we’re checking to see if the Ball object’s accuracy (ACC) is set to 1. This means an accurate response occurred. If the participant responded accurately to the ball object, we log a correctTargetResponse. Otherwise, if the participant failed to respond, we log an incorrectTargetResponse. 
This is just an introduction into how to log complex events within E-Prime. Conditional events can be created for virtually every scenario. The above is a good template to start from, as it retrieves an attribute from the currently selected item from the list and checks the response of the preceding object.