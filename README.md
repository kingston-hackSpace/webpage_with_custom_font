<h1>adding a custom font to a webpage</h1>

The style can be applied to elements in a web page using css. A style rule can use any font name and if it’s on the recipients system that font will be displayed in the browser. If the recipient doesn’t have that font then a substitute is used. Generally, there are some web safe system fonts that all browsers have. If you have a custom font you may have to send this with the web page as part of the request.

STEP1:
Set up a webpage with a css link. See the tutorial on how to do this here.

STEP2:
choose a div that you want to style. apply the font family rule giving the name of the custom font you want to use.

<code>#text {font-family:'New_Font';}</code>

STEP3:
upload your font files to the same folder as the webpage. Add the following code to the css page:

<code>
@font-face {
  font-family: New_Font; 
  src: url(new_font.woff); 
}
</code>

This will link the font file to the style sheet.

<hr>

TASK1:
Add a font that you have made to a webpage showcasing your new font like a specimin page. 

for more on web typography, this guide is uselful…
[https://webtypography.net/](https://webtypography.net/)
