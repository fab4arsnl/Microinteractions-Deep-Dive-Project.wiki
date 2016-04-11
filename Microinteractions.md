## Welcome to the Microinteractions Wiki!
In this Wiki you will find extensive documentation regarding best practices for using Microinteractions. Adopting these practices in your next website or app design will help to provide a better user experience and can help drive more user engagement. 

## What is a Microinteraction?
A microinteraction is a contained product moment that revolves around a single use case. Microinteractions enable even the simplest interactions to be more pleasing and technology to be better able to connect with us on a human level.

Microinteractions are made of of four components:   
1. Trigger  
2. Rules   
3. Feedback   
4. Loops & Modes   

In the following sections we will examine each in detail and discuss best practices for you as the designer in order to more fully integrate microinteractions into your next design. 

## Triggers
The first component of a successful microinteraction is the trigger. The trigger is a visual cue or impetus that initiates the microinteraction. For example, in an email interface if you want a user to be able to compose a new message, a trigger might be a compose button prominently displayed. This would indicate to the user that if they want to start an email, they should click the button. The act of the user clicking the button then initiates the microinteraction._ (2) _ 

In practice, the trigger for a Microinteraction should be obvious to the user. If not, it’s less likely the interaction will occur at all. For example, a big, blue call-to-action button would be a far superior trigger than a simple text link. _(1)_  

It’s important to ensure the visual cue for the user to trigger the microinteraction fits the theme of the site or app and doesn’t stand out in an awkward way. The entire microinteraction should feel natural, as if native to the page and something that should obviously occur. This starts with ensuring the trigger, while obvious, also fits in nicely in the context of the site or app.  _(1)_  

There should be a fast response time for launching the microinteraction; ideally within 0.1 seconds. This lets the user maintain a sense of control and not feel as though they need to constantly re-click in order to make the interaction happen. This same principle applies when a user is clicking on the same thing to cancel an action. That cancellation should be almost immediate or else the user will begin to feel less control over the interface. _(1)_   

If possible, set some system triggers. These are triggers which do not require the user to do anything in order to launch a microinteraction. In the physical space, for example, the Next thermostat can turn itself on when someone gets near it. Most phones have this same type of feature where the screen turns itself off when the user is talking on the phone and hold the screen close to their face (this is done to prevent the user from accidentally interacting with the screen while they’re talking). 3 Websites can use the same type of triggers if done cleverly. For example, certain job posting websites are setup to detect if the same user is visiting the page again. If one user visits the page a few times, a message appears saying something like “Hey there! We couldn’t help but notice that you’ve visited this page a few times. It looks like you’re really thinking about working here, huh? Give it a shot and apply already!”  _(4)_  

## Rules
Rules are the parameters the microinteraction follows — basically, what it does. Whether blatant or subtle, microinteractions can guide users in how to work the system._(1)_

* Stay consistent with users’ mental models, and make them easy to understand and aligned with how most users work. The user’s mental model should match up with the conceptual model that the rules create. If this is broken, users will feel confused and frustrated. _(2)_
* Rules govern how the microinteraction can be used (“played”). It is a simplified, nontechnical model of how the microinteraction operates. _(2)_
* The most important part of the rules is the goal. Before designing the rules, you need to determine in the simplest, clearest terms what the goal of the microinteraction is. _(2)_
* The best goals are: Understandable (I know why I’m doing this) and achievable (I know I can do this). _(2)_
* The goal is not just a step in the process. The more the microinteraction is focused on the goal rather than the steps, the more successful the microinteraction is likely to be. _(2)_  
* The goal is the engine of the rules; everything must be in service toward it. _(2)_  
* Purpose of rules is to limit the user actions and make the microinteraction feel intuitive. Users shouldn’t feel like they have to follow or memorize a strict set of instructions to achieve the goal. _(2)_  
* Rules should gently guide users through the “interaction” of the microinteraction. _(2)_  

Rules determine: _(2)_  
* _How the microinteraction responds to the trigger being activated._ What happens when the icon is clicked?  
* _What control the user has (if any) over a microinteraction in a process._ Can the user cancel a download, change the volume, or manually initiate what is usually an automatic process like checking for email?  
* _The sequence in which actions take place and the timing thereof._ For example, before the Search button becomes active, users have to enter text into the search field.  
* _What data is being used and from where._ Does the microinteraction rely on geolocation? The weather? The time of day? A stock price? And if so, where is this information coming from?   
* _The configuration and parameters of any algorithms._ While the rules in their entirety can be thought of algorithmically, often certain parts of a microinteraction are driven by algorithms.  
* _What feedback is delivered and when._ The rules could indicate which “steps” should get feedback and which operate behind the scenes.   
* _What mode the microinteraction is in._ A mode is a fork in the rules that, when possible, should be avoided. But sometimes it’s necessary. For example, in many weather apps, entering the cities you want to know the weather for is a separate entry mode from the default mode of viewing the weather.  
* _If the microinteraction repeats and how often._ Is the microinteraction a one-time activity, or does it loop?  
* _What happens when the microinteraction ends._ Does the microinteraction switch to another microinteraction? Does it vanish? Or does it never end?   

Rules affect user experience by determining what happens and in what order. To design good rules, consider the following guidelines: _(2)_   
* To start, first write down all the general rules you already know. These are usually the main actions the microinteraction has to perform, in order.   
* As you continue designing, nuance gets added to the rules.   
* Creating a visualized diagram of how rules work through a logic diagram can be beneficial. [Example](http://bubblyfish.com/HaeyoungKim/wp-content/uploads/2012/05/ToDoList_rev-400x509.png)   
A rules diagram can help you see rules in a visual way, which can allow you to notice where actions get (overly) complex. It can also show errors in logic that might be hidden by text alone.   
* It can be helpful to think of your entire microinteraction as a sentence—verbs are the actions that user can engage in, while the nouns are the objects that enable those actions. Every piece of UI chrome, every form element, every control, every LED—is a noun with characteristics and states. Rules define what those characteristics and states are. For example, a simple drop-down menu has two states: open and closed. When opened, it reveals its options. Verbs also have characteristics, like how fast something is accomplished and how long an action takes.  
* Every noun in the microinteraction should be unique. If you have two of the same nouns, consider combining them.  
-Make sure that any two (or more) nouns that look the same also behave the same.   
-Objects that behave differently should look differently.   
-The best, most elegant microinteractions are often those that allow users a variety of verbs with the fewest possible nouns.   
* Define the states of the microinteraction.   
* Consider: does your microinteraction have any business, environmental, or technical constraints?   
* Consider what you know about the user already. Don’t start from zero. What do you know about the user and the context?  
Consider: how will your microinteraction help you collect the information about user behavior? (Designers should be cognizant of privacy.)   
* Consider how designers can then use this information (context and behavioral patterns) to enhance the microinteraction.  * Keep in mind Tesler’s Law of the Conservation of Complexity when designing rules. Figure out where the complexity lies, then decide which parts of that the user might like to have, and when in the overall process. Then if control is absolutely necessary, provide it at that time.  
* Know the likely next step a user is about to take so that you can emphasize it, and perform or present that step automatically. This helps link microinteractions together.  
* Set default decisions, which should be the action that most people do most of the time. But when giving users options, make sure those options are meaningful. Ask yourself: Is giving this choice to a user going to make the experience more interesting, valuable, or pleasurable? If not, leave options out.  
* Avoid Edge cases (keep reading to learn more about these).
* If your microinteraction has a place for manual user input, consider what the controls are and where they will be manifest.  
* Consider: Does your design have redundant controls? If so, create shortcuts.   
* Make sure your rules have error prevention.  
* Provide microcopy.  
* Consider whether your microinteraction needs to use algorithms.   

Microinteractions with defined, discrete steps and that are not done often (or only once) should have a screen for each step of the rules. _(2)_ Otherwise, keep the rules and steps within a single page. Failure to do this may make the microinteraction disruptive and it might unnecessarily break up the flow of the activity. It’s much better to make use of state changes instead, using progressive disclosure to reveal only what is necessary at that moment to make a decision or manipulate a control without loading an entirely new screen.  

Any object the user can interact with can have (at least) 3 states: _(2)_  

1. An invitation/default state. This is when the user first finds the object. This is also where pre populated data can be deployed.  
2. Activated State. What is the object doing while the user is interacting with it?  
3. Updated State. What happens when the user stops interacting with the object?  

The states give feedback and conveys information to the user about what is happening—even if what is happening is nothing. _(2)_  

Rules have business, environmental, and technical constraints, including the following: _(2)_  
* _The available input and output methods._ Is there a keyboard? Speaker?  
* _The type or range of any input._ For example, the number of characters allowed in a password, or a maximum volume a user can turn the sound up to.  
* _What is expensive._ Not just what costs money (such as access to certain data services), but also what is expensive from a resource standpoint. Perhaps doing a call to the server every 10 seconds would be a massive hit to the server load and drain the device battery too quickly.  
* _The kind of data that is available._ What can be collected from sensors? What services/APIs can we access to get information about location, news, weather, time, etc.  
* _The kind of data that can be collected._ What personal (behavioral) data can be collected and used?  

Don’t start from zero. What do you know about the user and the context? (What time of day are they using the microinteraction? What platform/device is being used? Etc.)  _(2)_  

Collecting information about user behavior should be an issue from a system resources POV. _(2)_ Even low-powered appliances have enough memory and processing power to do this. It’s just about whether or not HR (developers) can be convinced it’s worthwhile. Designers should be cognizant of privacy; if the microinteraction deals with sensitive subject matter, reconsider collecting personal info. Does the info the microinteraction collect can be used to embarrass, shame, or endanger the user? If not, these data can be valuable. _The user does X at 10:00 everyday, so when the microinteraction is triggered at that time, offer her X._  

Use the context and previous behavior (if any) to predict and enhance the microinteraction _(2)_ For example, by collecting behavioral data, you might discover that power users could employ an invisible trigger to get them to a certain point in the rules.  

Consider Tesler’s Law of the Conservation of Complexity - All activities have an inherent complexity; there is a point beyond which you cannot simplify a process any further. _(2)_  
* The only question then becomes what to do with that complexity.  
*Either the system handles it and thus removes control from the user, or else the user handles it, pushing more decisions—yet more control—onto the user.  
* It’s better to have the microinteractions handle most of the decision making.  

If any of these are in your microinteractions, have the system handle it: _(2)_  
* Rapidly performing computation and calculations  
* Doing multiple tasks simultaneously   
* Unfailingly remembering things   
* Detecting complicated patterns   
* Searching through large data sets for particular item(s)   

The more options you give a user, the more rules a microinteraction has to have _(2)_ Fewer rules make for better, more understandable microinteractions. Limit user options. Microinteractions do one thing well, so ideally the user would have no options, just smart defaults throughout the entire microinteraction.   

Emphasize (or perform automatically) the next action the user is most likely to take. _(2)_   

Have one major option. If you have many, it’s likely that the change puts the microinteraction into a different mode. _(2)_ The most prominent default should be the action that most people do most of the time. When you have a default decision for the user, there should be some indication of what that decision is. Make it visually prominent.  

When giving users options, be smart with how you present choices as they can affect what is chosen. Consider:  
* [Serial Position Effect](http://www.doctordisruption.com/design/principles-of-design-24-serial-position-effects/)  
* [Highlighting](http://www.doctordisruption.com/design/principles-of-design-54-highlighting/)  
* [Progressive Disclosure](https://www.interaction-design.org/literature/book/the-glossary-of-human-computer-interaction/progressive-disclosure)  
* [Modularity](https://www.interaction-design.org/literature/article/modular-design-for-rapid-advances)   
* [Readability](http://www.designyourway.net/drb/legibility-and-readability-principles-that-shouldnt-be-ignored-when-designing/)   

Meaningful choices affect how the user achieves the goal of the microinteraction—or even what the goal is. _(2)_ An example might be signing in via Facebook or to enter a username/password. Non Meaningful choices are those that don’t affect the outcome no matter what is chosen.   

Edge cases are those challenging-to-resolve problems that occur only occasionally. _(2)_ These can be moved by the elimination of choices. They can cause your microinteraction to warp so that you’re designing to accommodate unusual use cases, not the most common. Revise your rules so that it becomes impossible for these things to occur.   

With controls, the choice is between operational simplicity & perceived simplicity. _(2)_  
* Operational simplicity gives every command its own control, _such as adjusting the volume in three states: louder, quieter, and muted—with a single button for each state._  
* Perceived simplicity is when a single control does multiple actions, _such as adjusting volume through a slider or scroll-wheel._  
* Microinteractions that will be done repeatedly should be perceived simplicity, unless it’s an action that needs to be done quickly and with no chance of error.  

Text fields should be forgiving of what is placed in them and assume that the text could be coming from any number of places. _(2)_ Text fields need requisite variety—the ability to survive under varied conditions. This usually means “fixing” input behind the scenes in code so that all the varied inputs conform to the format that the code/database needs. _(123) 456-7890 or 123-456-7890._   

If your microinteraction has redundant controls, offer shortcuts to those that use your system most frequently. _(2)_   
Remember the Poka-Yoke Principle (“mistake proofing”), which states that products and processes should be designed so that it’s impossible for users to commit an error because the product process simply won’t allow one. _(2)_  
* Design your microinteractions so that the rules don’t allow for mistakes to be made.  
* Reduce user control and input, but for microinteractions, reducing choice is seldom a bad practice   

Microcopy—labels, instructions, and other tiny pieces of text—is part of understanding the rules. _(2)_  
* Microcopy is a kind of feedback or "feedforward".  
* Example: _Facebook’s Like “button” is based entirely on the world Like in blue text._  
* A system trigger could cause an essential piece of microcopy to appear when it would be most helpful. For example, _on a store’s contact page, a “Sorry, we’re closed” message could appear beside the phone number during off hours._   
* Avoid labels that could be misinterpreted.   
* The best place for most labels is above what’s going to be manipulated. The second best place is on or in the object to be manipulated.  
* It's not good practice to put a text form label inside of the text form. When it disappears (such as when a user clicks on it), the user can forget what the field is for.  
* Instructional copy for microinteraction is unnecessary. _(2)_ Keep it short and simple. Never use instructional copy when a label will suffice. Make sure instructional copy matches the control exactly. Don’t have the instructions read, _“Add items to your shopping cart,”_ then have the button say, _Purchase objects instead of Add Items._   

Remember Boolean Logic, which features three basic operations: AND, OR, and NOT. _(2)_   
* Algorithms help make your microinteractions seem more fluid.  
* It can be helpful to know what data/variables are being acted upon in an algorithm, so that they can manually adjust them if possible.   

There are four main parts to any algorithm: _(2)_  
* Sequence. What are the steps in the process? What item comes before what? Are there any conditionals, where an action is dependent on a particular condition?  
* Decisions. These are usually in the form of if … then statements.   
* Repetitions. How does the algorithm loop?   
* Variables. Containers for the data that powers algorithms. Defining these will allow you to tweak the algorithm without having to rewrite it entirely.


## Feedback
Feedback is the step where the user gets verification that the microinteraction has engaged. Since rules are invisible to the user, the feedback is what lets them know that things are happening and they’ve successfully engaged with the interface. Good feedback should feel natural and should flow in a very human way. _(2)_  

Good feedback keeps the user informed of what’s happening. This is to help the user maintain a sense of control, which is vital to successful microinteractions. An example of a microinteraction giving good feedback is the loading bar that shows up in the browser when a website is being loaded, or one that shows up when a file is being uploaded to a website. This lets the user know that they have successfully used the trigger to begin an action and will cut down on needless re-clicks of the trigger. _(1)_  

Use a single, unified theme for the microinteraction that fits the theme of the page. As with triggers, when microinteractions fit page or app’s visual theme they will feel more natural and enable the user to become more connected with the page. For example, feedback where an item jumps around in a comical fashion after being clicked on a website covering a somber topic would feel out of place and perhaps even irritate the user. The mood, tone, and visual theme of the page must be considered when designing feedback for microinteractions.  

The best feedback uses what’s already available on the page rather than inventing new visuals. Using existing elements not only helps the microinteraction feel more natural, but also ties it more effectively into the established visual theme. For example, the website for the movie _Amy_ ([http://www.amy-movie.com/](http://www.amy-movie.com/)) features microinteractions when the user moves between different sections of the site. These microinteractions are build from existing page elements. For example, when viewing the site’s menu to move between different pages, a pink underline follows the user’s mouse and moves from page title to page title as the user hovers. When the user clicks on a page title, the line shrinks to nothingness before the menu literally falls away and the new page appears. This moving pink line fits the theme of the site and also gives the user great feedback by letting them know that their actions are having the desired effect.  

It’s important for the microinteraction to have a human quality to it rather than a mechanical one. Feedback, after all, is provided exclusively for a user’s benefit, and so it should appeal to them in some way. A great way to accomplish this is to deliver feedback that is visually interesting and even pleasing to the user. 

* One example of this is from an app interface. (This same effect can also be found online on several websites.) 
![Arrow Navigation Gif](https://lh6.googleusercontent.com/-E5GBArS81o4/VNc9w3AvU9I/AAAAAAAABMU/GlW4bFs0abg/s668/arrow_navigation.gif)  
In this example, a hamburger menu is tapped and the menu icon twirls around and  literally morphs into a back arrow. The feedback effect does the job of letting the user know they have successfully interacted with the menu, but does so in an unexpectedly pleasing manner. It’s a microinteraction, like the previous example, that the user will want to engage in over and over just to enjoy the animation.  

The feedback should hold up well with repeated use. If the user grows annoyed or otherwise bothered by the microinteraction then it will have failed. Microinteractions, and in particular feedback, should either be invisible or pleasing to the user. If it is neither then the user may become frustrated and go elsewhere.  

One of the best ways to ensure a feedback holds up well through repeated use is by keeping it simple. All microinteractions should be simple occurrences that don’t distract from the overall user experience. Feedback that is overly elaborate can quickly become a macrointeraction, which users can find annoying and time consuming. Keeping the feedback simple will help users stay on task and feel connected by the interface with which they’re interacting.   

Feedback should follow the basic rules of interactions. Disney’s 12 basic principles of animation _(6)_ are a great place to start. These principles were designed to give “the illusion of life”, and when used as part of microinteractions can help give the feedback animation a more human touch. 
* One of the most important of these principles for transition animations is using natural transition timing. In nature, objects take a bit of time to speed up to maximum velocity, and then also take a bit of time to slow down and stop. Feedback animations should follow this rule in order to appear more natural and add more of a human touch. _(5)_   

The best feedback will always show a transition between state changes. It’s best to show the user that something is happening by letting them watch it occur. Simple animations can go a long way: no need to be overly complicated. Just be sure the feedback shows something in the process of occurring so the user knows that what they attempted to accomplish actually worked. _(5)_   

Finally, good feedback in a microinteraction will always let the user know when the desired action has been completed. A simple checkmark after a progress bar, or a message that appears and lets the user know an action has been completed adds to a user’s sense that they have successfully engaged with the interface in the manner which they intended. _(5)_ 

## Loops & Modes   
Loops and modes are considerations about how the microinteraction is reused, including how long it lasts and how it changes for subsequent uses, as well as if the user can change aspects of it in the settings/preferences. Because microinteractions are brief in nature, they must be designed for repeated use. For example, with an elevator, the loop is that the button is recognizable enough that the user will understand the function immediately for different elevators, and that the pushing process is not very difficult. _(1)_  

Modes might be the color of the feedback light, or the typography of the number, all subject to variation. _(1)_ A mode is a fork in the rules, and for microinteractions, should be used very, very sparingly. _(2)_  
* Most microinteractions should be mode-free, but sometimes they are necessary.  
* The best reason to have a mode is when there is an infrequent action that would otherwise clutter the microinteractions main purpose.   
* Modes should only be used when there is a critical but infrequent action that would otherwise disrupt the flow of the microinteraction, such as picking your city to get weather data. _(3)_   
* _The settings mode is a common example of a mode, where the user specifies something about the microinteraction. You’re not performing the major task, just modifying it._   
* Modes are separate from the rest of the interaction.  
* One major reason to avoid modes is because they can cause errors, especially if the mode is just an invisible state the screen is in.   
* _Turning on the edit mode makes a once-familiar screen into something the user has to relearn. So when an action, such as clicking an item, could do drastically different tasks._   

If your microinteraction has modes, there should be no more than one. Zero if possible. _(2)_ This will help reduce errors and frustration, because it will make it clearer to the user they are in a different mode, not just an unfamiliar state. Use transitions when toggling between mode and the previous (default) mode. This will help indicate to the user that they are going somewhere else to do something specific.   

There are two common variations of modes: _(2)_  

1. _Spring-loaded Modes (Quasimodes)._ These are only active when a physical action, such as pressing a key or holding down a mouse button, is occurring. As soon as the action stops, so does the mode. The value of this mode is that the user seldom forgets that they’re in a different mode, because they’re doing something physical to make the mode possible, and it doesn’t require switching to a different screen. The drawback is that it doesn’t work well for actions that take some time to execute or require complex input. It's best used sparingly for microinteractions, and probably mostly on devices and appliances. Spring-loaded modes can also be an invisible trigger that brings users to a microinteraction. Such as autofill. Use these for rapid actions.   

2. _One-off Modes._ These are when a user initiates a mode that lasts for the duration of a single action and then the mode turns off. An example might be double-tapping on text in iOS, which brings up its cut-and-paste features. They disappear after one command has been selected. These modes can be helpful for gestural and voice microinteractions. For example, _“TV! OFF!” “Lights! Dim!” Or one gesture (such as a wave) could trigger the microinteraction, putting it into one-off mode in which another gestural command could be issued._ One-off modes also prevent accidental triggering.   

A loop is a cycle that repeats, usually for a set duration. _(2)_ A successful loop is all about timing, determining the pace and the overall lifespan of the microinteraction. It is something indicated (directly or indirectly) via the rules. _“Get data every 30 seconds” “Run for 3 minutes, then stop.”_   

Styles of Loops include:  
* _Count-Controlled (For) Loop._ This repeats for a set number of conditions is met. For example, check if there is a network connectivity 10 times before giving an error message.  
* _Condition-Controlled (While) Loop._ This repeats while a certain set of conditions is met. If the conditions change or end, so does the loop.  
* _Collection-Controlled Loop._ This loop runs through everything in a set, then stops. For example, for each unread email, add one to the unread counter.  
* _Infinite Loop._ A loop that begins and never ends until there’s an error or someone shuts it down. These are generally to be avoided, but a microinteraction like turning on a light basically starts an infinite loop: the light doesn’t turn off again until the whole microinteraction is turned off or the light bulb burns out.  

In addition to these styles, there are two overarching varieties of loops: _(2)_  
* _Open._ These do not respond to feedback; they execute and end. Everyday at 10pm, turn on a light.   
* _Closed._ These have a feedback mechanism built in and are thus self-adjusting. While the car is running, check the engine noise level and adjust the car stereo volume accordingly.   

Too few cycles in a loop can make the user experience feel rushed or intrusive. Too long a loop can make the experience sluggish and unresponsive _(2)_   

Loops can be used to make sure an action doesn’t go on too long or end a process or even the entire microinteraction. This can be done for security reasons, for instance when a banking site automatically logs you out after a few minutes of inactivity. Use this with care! _(2)_   

Loops can also be used to recognize behavior. _(2)_ If a user has paused at one part of the microinteraction too long, the microinteraction could prompt them with help.  

The most powerful loops are those that take place over long durations and/or are closed loops that adapt over time to behavioral feedback. These are known, unsurprisingly, as Long Loops. _(2)_   
* They have data, they have memory, and can loop sometimes endlessly.   
* They allow you to focus on doing an individual task on a longer timescale.  
* They allow you to extend the microinteraction far beyond a single instance of use.  
* When a user returns to the microinteraction, ideally there’s some memory of previous use.   

Loops can deliver [The Long Wow](http://adaptivepath.org/ideas/the-long-wow/) — delivering new experiences or features over time instead of all at once, and by doing so, building customer loyalty. _(2)_  
* It’s about adapting the microinteraction over time so that it feels customized, or even brand-new.  
* This requires a long loop, perhaps one that lasts the duration of the device the microinteraction is contained in or even beyond, if behavioral data can be stored remotely or transferred to a new device.  

Loops can use progressive disclosure over long periods of time. _(2)_ As users become used to a product, they don’t can be treated as a more skilled user. 

Loops using [progressive reduction](http://layervault.tumblr.com/post/42361566927/progressive-reduction) are where the microinteraction becomes simpler over time, as the user becomes skilled and doesn’t need items such as labels for guidance. _(2)_ Use these with caution: if the user doesn’t engage with the product for a while, the microinteraction might have to become more robust and obvious again. The benefit to users is a cleaner interface, one that rewards and makes use of a user’s familiarity with a product.

## Examples
### Example 1
![](http://netdna.webdesignerdepot.com/uploads7/7-secrets-for-enhancing-ux-with-micro-interactions/004b.gif)   
**Trigger** — The triggers in this app example are varied. There is a hamburger menu, button icons to move between different sections, day selectors to see previous days’ activities, and the user can also grab the interface itself and move it down to see more information. This microinteraction shows a good example of a trigger that fits in well with the rest of the design scheme. None of the triggers seem out of place and they are not intrusive or otherwise annoying to the user. The microinteractions also begin immediately when the trigger begins, another solid example of good design in this microinteraction.  

**Rule** — When the user drags the Dashboard screen up:  
* The watch icon in the navigation bar slides right
* The hamburger menu icon fades and transitions into a back arrow
* The set of icons underneath the navigation bar scrunches up while fading away
* The circular progress bar for the number of step data scrunches up while fading away. 
* The heart rate and BPM information moves downward and fades away
* The Step bar graph slides up
* A grey element with a number in it on the right side of the screen fades in and moves up along with the Step bar graph
* The Walking and Running data moves up
* The timing in this transition happens at the same time
* The number and chart data that is being displayed is for the day that is in blue in the Day timeline.   

When the user drags the Day timeline to the right:
* The highlighted blue state of the original day changes to the day the user has landed on from swiping right. The designer gave the user the choice to view data from other dates, and is implementing the highlighting design principle.
* When the user slowly swipes the Day timeline, the numerical data fades in and out. But the charts and graphs move right as the user swipes right (and moves left as the user swipes left)
* When the user taps the right-pointing arrow in the timeline, the numerical data quickly changes its number, and the charts and graphics quickly move right.
* When tapping the right arrow in the Day timeline, it brings the user to its current day.

**Feedback** — This app does a great job of offering feedback to the user. Each microinteraction rule is shown to the user through the use of a simple animation, leaving the user with no doubt that the action they attempted to perform was actually carried out successfully by the app. The animations are also all very simple and natural. They follow basic interaction design guidelines and are not obtrusive.  

The feedback is likely to withstand the test of time because none of the animations are annoying or cumbersome. It’s important that the feedback in this example doesn’t last so long that the user feels as though they’re waiting for the app to respond to their interactions. Perhaps, though, the element of feedback that is best implemented here is that of using existing visual elements for animations rather than inventing new ones. Swiping down on the screen, for example, shows more information about the steps that were taken, but it does this by expanding and supplementing the existing display of the steps counter. The microinteraction doesn’t replace everything on the screen, but rather takes what is already present and morphs it into something new. These types of microinteractions are those that will feel the most natural and pleasing to the user, as they give the users a sense that their expectations are being satisfied and they are in total control of the app.   

**Loops and Modes** — This has a closed long loop. Most likely the app is using a built-in pedometer in the phone to track the user’s steps. It has a feedback mechanism (displaying the number of steps you’ve taken), and is self-adjusting (the numerical data will update as you walk more). This is also a conditioned-controlled loop where certain data is displayed once you tap scroll up in the Dashboard page. This condition changes once you scroll down in the Steps page.   

### Example 2
![](http://www.youngerous.com/uploads/2/5/2/1/25213133/5215246_orig.gif)  
**Trigger** — This microinteraction shows an excellent example of a trigger being obvious and immediately launching into the animation. The trigger in this case is either the x or the checkmark button. Both buttons serve as a call to action in relation to the text that is being displayed on the screen. They invite the user to interact with the app and launch a microinteraction, and both are self-explanatory to those who frequently interact with electronic devices. Besides being a great example of an obvious trigger, this is also a good example of a trigger that doesn’t make the user wait around. The microinteraction begins nearly instantaneously when the button is tapped, and this lets the user know that they have successfully performed the intended action.   

**Rules** — The invite screen first displays the invitation. Location, time and more information fades down a few milliseconds after the user comes to the invite screen. The Default State of the Saved button is a button that is the same color as the background color with a white outline, and a white check icon. The Activated State of this button is a little white round element that is animated to slide within the shape of the button (circle), which the button then fades to all white and the white check icon fades into the same color as the background. The button’s Updated State is a faded in all-white screen that fades in “saved” in purple.  

**Feedback** — In this case the feedback does an excellent job of letting the user know that their interaction with the app has been successful. Once a button is tapped and the small white element begins to animate, it does so in a sort of “loading” motion, showing the user that the tap of the button was successful and the application is processing their request. In just a moment the button turns white and the screen fades to white, letting the user know that the action was successful. The feedback in this case is simple, matches the existing visual language of the page, is not likely to become annoying or cumbersome with repeated use, and shows the user exactly what’s happening so they can feel in control of the app. Also, this microinteraction does a fantastic job of letting the user know that their intended action was successfully completed. In short, this is a great example of user feedback.   

**Loops and Modes** — This has an open conditioned-controlled loop. If the condition (tapping the save button) is met, the conditions (the information on the screen) changes.  

### Example 3
![](http://www.androidpolice.com/wp-content/uploads/2015/07/nexus2cee_5710.gif)   
**Trigger** — In this example, the microinteraction is triggered by the user choosing one of the available popular character bubbles. Because the images are in a grid and the user is moving through a menu, it becomes evident to the user that the images can be touched in order to enter the category. This is a good example of a trigger that is obvious, begins the microinteraction immediately, and is consistent with the overall design scheme of the rest of the application. The trigger doesn’t feel out of place, and when the microinteraction begins, it seems only natural that it should be happening as it is.   

**Rules** — This example uses progressive disclosure as the user is given options (popular characters). Once the user has selected their character by tapping on the character’s image, the user is presented with further information on that specific character. Alongside, once the user taps on a character, that specific character’s image icon eases a transition that moves it from its location in the Popular Characters page to the top center of the page. The navigation bar also expands and fades into a larger header image where an image will slowly fade in. The rest of the popular characters’ image and text will fade away before the more detailed information appears. Once on the Character page, tapping the back left arrow will take the user back to the Popular Characters page.  

**Feedback** — The feedback in this example is a great example of a pleasing interaction. When the user taps one of the popular character bubbles, the image moves out of its place and up the page, the rest of the page fades away, and once the character image has nearly settled into its new location a burst of color extends outward from the image, seems to fill the background, and the new page fades into view. This feedback lets the user know their tap had the desired effect, but more importantly it is pleasing and visually interesting. The interaction is one that the user may engage in simply to see the microinteraction occur again. 

**Loops and Modes** — This example has a count-controlled loop. Whenever the user taps on a specific character (condition) they will consistently be presented a page that has more information on that specific character (repeat). This open loop just executes and end, and is not self-adjusting. When the user taps on a specific character (execute), it brings them to the page for further detail on that specific character (ends).  

## References  
1. [https://studio.uxpin.com/blog/ux-design-best-practices-refined-microinteractions/](https://studio.uxpin.com/blog/ux-design-best-practices-refined-microinteractions/)   
2. Saffer, D. (2013). _Microinteractions: Designing with Details._ Sebastopol: O'Reilly Media.  
3. [http://www.lukew.com/ff/entry.asp?1726](http://www.lukew.com/ff/entry.asp?1726)   
4. [https://econsultancy.com/blog/66008-15-deeply-pleasing-examples-of-mobile-micro-ux/](https://econsultancy.com/blog/66008-15-deeply-pleasing-examples-of-mobile-micro-ux/)  
5. [http://www.sitepoint.com/7-rules-creating-elegant-ui-interactions/](http://www.sitepoint.com/7-rules-creating-elegant-ui-interactions/)   
6. [http://www.howdesign.com/web-design-resources-technology/12-basic-principles-animation-motion-design/](http://www.howdesign.com/web-design-resources-technology/12-basic-principles-animation-motion-design/) 