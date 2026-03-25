# About This Midterm Project
Hello. This is my midterm project submission for the Spring 2026 NYU digital humanities course, Intro to Web Development, taught by profesor Jo Suk. 

## Assignment Instructions

The following is the assignment instructions from our class page:

Make a static website using HTML and CSS that presents research on a topic related to your academic work. The website should incorporate design principles learned in class up until the due date. An exceptional website will:

Have a layout reflective of its wireframe
Meet web content accessibility guidelines (WCAG) covered in class (i.e. alt text, color contrast, text size)
Be responsive, adapting to at least 2 screen sizes fluidly
Make use of color, typography, and composition to create a visual style
Include semantic HTML and CSS classes/ids
Feature relevant content
Feature functional internal/external links
Documentation of your process will factor into the assessment of this project, in addition to the resulting website. Documentation will comprise a wireframe, a brief write-up, and a 10-minute presentation. The write-up should be no less than 500 words and cover 1) your goals for the website, 2) 1-2 design choices you made and the reasoning behind them, and 3) 1-2 technical challenges you solved in the process. The presentation should walk the class through your final website and development process. You may rely on your write-up to guide the presentation.

Source code and documentation should be uploaded to its own GitHub repository. The write-up can go in the README.md file. You can link your wireframe as a link online or as an image file in the README.md.

Keep in mind you will be asked to update your midterm project with basic functionality using JavaScript a few weeks following the deadline, so save any ideas that come up during the process about how to make your site more interactive."

## My Project Proposal

For my static site, I will be focusing on my hobby interest in researching controversies related to food. The website will be a personal collection of foods I have learned lore about that I find personally interesting. The website will be called "Food Scandals" and will link to resources about the food conundrums I'm keeping tabs on.

## Wireframe
! [wireframe showing 5 different types of pages possible for Sidikha's Food Scandals website with two different options for the collection search page] (midterm wireframe.png)

## Goals
+ become more comfortable with HTML and CSS
+ master creating a responsive site
+ the site has multiple pages
+ make this a fun to peruse digital collection of food stories I would want to investigate further in a comedic docuseries 
+ The main goal is for this website to be so fun to go through that it makes users want a comedic docuseries about the contents covered within
+ Elicit joy, laughs, and outrage, a.k.a. evoke emotion through storytelling

## Design Choices
+ A wooden recipe box infront of a cream legal pad paper background. Clicking on the box opens it to a collection of index cards.  Each card has the name of a different food (I didn't get to add images yet). I wanted to flip the card over to read about the scandals related to each food. 
+ A page called "Spill" allows visitors to submit leads to other food scandals they've heard of that they would like featured on this site. It also acts as my contact page
+ Originally I was thinking The header and footer has an old textured paper background. The title in the header looks like a white-label sticker with a red border, and the font on the label is reminiscent of black pen ink, but then I scrapped that because red gave a sense of urgency I didn't want. 
+ Color pallete: I was thinking of a food color scheme like ketchup, mustard, sriracha mayo, but then it wasn't giving mysterious and felt distracting and overtly clown like so went with investigative color scheme instead (rust, cream, gold for ironic seriousness)

## Technical Challenges
+ To make the box look like a 3D box and not a flat rectangle i used gradient coloring in the CSS and I rounded the corners of the box with more rounding at the bottom for added weight
+ to make the contact form I'm going to have to connect to Netlify or something (I need to look into that more) but each part of the contact form is different class and it's styled to look like one of the index cards from the recipe box. Each class is a field with a different label and I gave them placeholder text