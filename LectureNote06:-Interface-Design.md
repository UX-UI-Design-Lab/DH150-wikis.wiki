# Agenda:
1. Activity: Good & Bad Interface Design, why?
2. GUI(Graphical User Interface) design principles 
3. Understanding Colors & Color Scheme
4. Color-Accessibility, Activity: Accessibility audits in Development Tool
5. Impression test

Assignment06: Low-fidelity Prototype (Cognitive walkthrough) 

----

Activity: To start with, I want you to pick one good and one bad web/app graphical interface design.
(it may be different from the usability - this time, please focus on the visual design.
- Why do you think it is a good graphic user interface design?
- Why do you think it is a bad graphic user interface design?

Oftentimes, it can be a matter of personal taste, like "I don't like color Pink" -- but beyond that personal taste or style, there are the some rules we can communicate with. Which kind of visual design principle can be used to improve the graphical user interface design? How can we make the information design easier to understand, friendlier, and more accessible to everyone?

## GUI(Graphical User Interface) design principles 

Here are some principles of Design, especially GUI relevant. 
* Direct manipulation (Provide one-single interaction point)
* Affordance (make it suggest what it would do, clickable button)
* Good impression + Easy to remember (ex. picture-superiority effect)
* Clear Figure-Background contrast (no figures in background)
* Make it simple, use the law of grouping (gestalt theory) - by Similarity, Proximity, Closure, Good continuation, Law of Pragnanz, Uniform connectedness
* Fitt's Law (place the relevant one as big and close)
* Legibility vs. Readability (Choose the font that can be recognizable and understandable)   

My thoughts in good interface design is first intuitive design - if you can make the interface for the users to understand at the first site, that is the best. But if not, make the interface at least consistent, then it will be easy to learn and easy to remember.

#### Review - from scenario to wireframe, From wireframes to interface design
I *may* show you how you can convert the wireframe to interface design (maybe by coding). 
1. Be ready with the finalized the contents/text/information
2. decide the interaction points, apply shapes to the buttons
3. set the priority of the information - divide the space and allocate info, set margin/gutter
4. Typographic variation
5. Color variation

## Understanding Colors 
On screen, colors are the foundational element. The contrast of two colors can create a line, a shape, and texture, and meaning. It is highly contextual and cultural, therefore providing the absolute guideline how to use colors is not possible. In this course, we will cover the colors only by contrast not by hue. 

Basic color theory can be found here:
Color has three attributes: hue + saturation + lightness. You will try to use the limited number of hues (less than three, desirably with only one hue). 

https://www.w3schools.com/colors/colors_picker.asp?colorhex=ff0000

Hue is what we usually call as a color, for example what is your favorite color? There are three primary hues - on screen (computer), the hue is a mixture of tiny LED lights Red-Green-Blue. 

In web-coding, hue can be represented by a wheel (360 circle) evenly divide into three (= 120 per each). Starting with Red(0), Green(120), and Blue(240) is coded by degree of rotation. It would be easier for you to remember that Red is 0 because in every culture Red is the first color people can name commonly(other than white-black). Then, the saturation will be amount of intensity you want to show that hue, saturation=0 means no hue (so gray) while saturation=100 means that the hue is fully shown as the original "color". Lightness is how bright the light-LED is on, so lightness=0 means turn-off (black), lightness=50 (the original color's brightness), lightness=100 is full light on (white). 

There are different way to represent colors in computing system (coding) -- RGB (is based ont the LEDs), HSL (hue-saturation-lightness), and CMYK (cyan-magenta-yellow-black is for printing). Lab color system is for physical-scientific way to represent color (standard). 

This color wheel will help you to see what hue-saturation-lightness means. 
https://color.adobe.com/create

In this adobe color tool, try HSV to test how hue(0-360) and saturation(0-100) works. The Value is another way to call the lightness, but it remaps 0 as black, 100 is the original color (value=100 means lightness=50 in HSL). 

Colors are very useful to communicate the different level of information. It is always better to use less colors -- even effective with just one hue (and variation in lightness). If you use only one hue and make variations, it is called mono-chromatic color scheme. If you use several neighboring colors (within the range that you can see they are closely related, or for example within 60deg in the wheel), it is called analogous color scheme. If you use very different colors (opposite on the color wheel = complementary, 180 rotation from the color wheel), it is called complementary color scheme. You can create your on color scheme, but unless you are very confident about the color choices, I want you to keep the color scheme as simple as possible. 

1. pick one theme color  
2. test by monochromatic/ analogous/ complementary color scheme [color.adobe.com/create](https://color.adobe.com/create)
3. test by the keywords [put the search keywords](https://color.adobe.com/explore)
4. copy the colors (or css code)

### Demo: Color Scheme
I *may* show how to apply the colors in css background-color and color.

## Color-Accessibility
The contrast between colors can influence the web-accessibility -- whether the visual information can be perceived successfully by the broader population of the users. The color-contrast ratio is the important to website is accessible. 

I will explain the terms you may want to get familiar with in terms of web-accessibility, principles, audit process (guideline check, tab-index, screen reader). Some tools you can check the color-contrast. 

[![Accessibility Audits by Rob Dodson](http://img.youtube.com/vi/cOmehxAU_4s/0.jpg)](https://youtu.be/cOmehxAU_4s "Accessibility Audits")

### Activity: Accessibility audits in Development Tool
1) pick one website (either your UT website or today's bad-design website)
2) right click > inspect (developer tools will be open)
3) goto the last tab, "audits" 
4) leave only the check "accessibility" categories and "mobile", click "generate report"
5) check if there were any violation of color-contrast (background-text contrast).
6) write up a short description what you found or how you want to improve.

## Impression test
When you have the first screen with GUI design - you may want to check with other people how the interface would be perceived by the impression test. 

[![Impression Test](http://img.youtube.com/vi/X0FG0jCqLYQ/0.jpg)](https://www.youtube.com/watch?v=X0FG0jCqLYQ "Impression Test")

https://www.nngroup.com/articles/first-impressions-human-automaticity/

https://www.nngroup.com/articles/peak-end-rule/

## Prototyping
Adobe XD, Sketch, FramerX, Figma, [Invision Studio](https://docs.google.com/document/d/1kKhGO03T2K3dtdqIlQcBQGabVLqFQR_UXNyezE3apRk/edit?usp=sharing)

* How to start, create one screen (ex. artboard, contents, ...)
* How to draw UI components (head, menu, text, button, and other UI components)
* How to duplicate the screen
* How to link from the first screen button to the second screen
* How to save/publish and share (by url and/or the embed code)

! Don't forget the purpose of prototyping -- you want to show your ideas for the presentation or the user testing as a part of an iterative design process, NOT to develop the actual web/app/product. You can test your ideas with concrete scenarios and later you will filter out the ideas that don't work (in order to test another idea that would better work).

----
## Cognitive walk-through
* Review the wireflow from the beginning to the end, following just ONE sequence, step by step.
* Closely inspect if there were any dead-end -- always make sure to return to the home or provide exit to the top. 
* Repeat the review till all the possible paths are examined -- double check whether all the features and options are clearly demonstrated in the flow (ex. Where is the next screen to show when the cancel button is pressed?)
* From the top view, check if there were any missing features/options
* From the top view, check if there were any pattern that can be optimized for the consistency of the interaction


### References
#### Meaning of Color & Hue-saturation-lightness

https://www.smashingmagazine.com/2010/01/color-theory-for-designers-part-1-the-meaning-of-color/

https://www.smashingmagazine.com/2010/02/color-theory-for-designers-part-2-understanding-concepts-and-terminology/

#### Create color scheme

https://www.smashingmagazine.com/2016/04/web-developer-guide-color/

https://www.smashingmagazine.com/2010/02/color-theory-for-designer-part-3-creating-your-own-color-palettes/

