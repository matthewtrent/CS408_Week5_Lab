# Week 5 Lab: 

This project is to take a provided website and update it so that it is more accessible.

## Accessibility Lab Answers
### Color:
When entering the text color and the background color into https://webaim.org/resources/contrastchecker/, the header got a contrast ratio of 1.34:1, the nav after the CSS was fixed got 6.68:1, and the body got 2.79:1. So to fix the ratios for the navigation and the body I lightened the background color. While leaving the header the same for to match the example.

### Semantic HTML
1. When I try to navigate the website via the keyboard when using the arrow keys it would work as expected scrolling through the page. Though when I tried to tab through the webpage it would tab through the navigation then jump to the media and then finally jumped back to the Related section.

2. You update the article text by wrapping all the plain text in paragraph tags.

3. The navigation menu should be wrapped in the ```<nav></nav>```.

### Images
1. The images should have alternate text.

### The Audio Player
1. You can add a transcription for the audio file for accessibility.

2. For browsers that can't play the file, you can add the ability to download the audio file.

### The Forms
1. To add a label that is only accessible to a screen reader is by creating a custom class that causes the text to be rendered off the webpage.

2. For the two ```<input>``` in the comment section I placed the labels in the a ```<label for="id"></label>``` where "id" is what the id for the respective tag is.  

### The Show/Hide Comment Control
1. To add the ability to make it keyboard-accessible I followed the provided tutorial from source 2. I added a tabindex and a role of a button to the div, but I had to add to the javascript to make it able to be interacted with the enter key.

### Table

1. To make is easier for a screen reader to associate data rows and columns, I changed the ```<td></td>``` tags into ```<th scope="col"></th>``` for ```<thead>```. While also adding a caption of the table.

### Suggestions
1. My first suggestion would be to make sure that the language is defined with the HTML tag.

2. My second suggestion would be to either darken the header text or darken the main html background so that the header is easier to read.

3. My third suggestion would be to make sure to use all the correct semantic elements and correct the ones that aren't being used.


## How to Run
To run this project you have two options <br>
1. Clone the Repository
2. Navigate to the main directory and launch index.html in the browser of your choice

Or <br>

1. Clone the Repository
2. Open the project in VSCode
3. Launch the website using the VS Live Preview extension

## Sources
1. https://stackoverflow.com/questions/13551899 how-to-show-a-label-only-to-screen-readers-web-accessiblity

2. https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML

3. https://webaim.org/resources/contrastchecker/
