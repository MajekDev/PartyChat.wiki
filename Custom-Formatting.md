**Coloring and formatting:**

As many of you are already familiar with, our chat supports color and format codes represented by an ampersand followed by a letter or number. For example, &6 is gold, &c is red, and &o is italic. This is somewhat tedious and unintuitive, as in someone cannot look at one of the color codes and know it's effect immediately. The custom system does away with this, rather having the full name of the color in parentheses followed by an ampersand such as &(gold), &(red), &(italic), etc. The formats (italicizing, bolding, underlining, etc.) can be added alongside the colors as well by separating them with a comma. Take for instance a bit of text that is italicized and gold, here is the standard color code system versus the custom system:

`Standard: &6&oItalic gold`

`Custom: &(gold,italic)Italic gold`

Adding a second color statement (ampersand with colors/formats in parentheses) is placed in the text, then the new color is adopted however the formats (non-color changes) are additive. 

For example in `&(red,italic)This is &(blue)a test &(bold)message.`, "This is" will be red, and "a test message" will be blue, however the whole message will be italicized with only "message" being bolded as shown in the image below.
(https://imgur.com/a/vpif8Mu)


If you wish to remove a format from the message part-way through, you should prefix it with a !. We'll use the previous example again except un-italicizing the word "message:" `&(red,italic)This is &(blue)a test &(!italic)message.` This produces the output below:
(https://imgur.com/a/N4pPJtX)

Any combination of formats and colors can be used, the only combinations not allowed are duplicates of the same color or format or multiple colors in a single format statement.


**Expressions and scope:**

An expression is any text which may or may not contain format statements or function statements (as detailed below). The parser for the formatting system parses expressions individually, and are the second-smallest unit within the format (with statements being the smallest unit). A given expression has a scope, which is basically an imaginary space that contains the set of colors and formats currently being used in the expression.  The colors and formats in an expression's scope can change if format statements are used to modify them mid-way through the text.
Why is this useful? Well, expressions can contain expressions within themselves, and the outer expression's scope is inherited into the inner expression, while the inner expression's scope does not leak out into the outer expression. An inner expression is placed inside {}'s. (Side note, if you wish to escape one of the special characters in this format system, use a \. 

For example, \{\} will not create an inner expression, rather it will show up in the output as {}). Let's look at a basic example, `&(gold)This is {&(green)a test} message.` yields the following output:
(https://imgur.com/a/5b1tvsw)

As you can see, the color only changes to green within the text inside the curly brackets, and goes back to gold after the inner expression is terminated with a closing curly bracket. This design feature was meant to prevent the constant changing of the color of a single line of text. As mentioned earlier, it is important to note that the outer expression's scope (colors and formatting) is inherited into the inner expression. 

For example, `&(gold,italic)This is {&(underline)a test} message.` yields the following output:
(https://imgur.com/a/MqhaUPn)

Now for an example including everything covered so far: `&(gold,italic)This {&(underline)is a &(green,!italic)test} message.`
(https://imgur.com/a/pqcW8c6)


**Functions:**

Functions are used to add interactivity to text in the form of hover text that shows up when one's cursor is places over some text, or in the form of clickable text that opens links or runs commands. Functions take the form of $(<command>,<args>...), so essentially $ tells you it's a function, and the first word in the parentheses tells you which function it is, and the rest of the comma-separated parameters in the parentheses are arguments for the given function. One simple example is the link function, which is used to attach a link to some text. Its usage is as follows: $(link,<link>,<text>). 

For example, $(link,https://www.google.com,link to google) will produce text that says "link to google" and upon clicking will prompt the player to follow a link that takes them to https://www.google.com. Note: whenever a function accepts some form of text, what it's really looking for is an expression, so you can input full-on formatted text with color codes and more commands if you wish. That text is already treated as an inner expression. Another example is the hover function. 

For example, `$(hover,&(green)Hover text,&(gold)Base text)` will yield the following if the player's cursor is placed over the base text (which is always shown):
(https://imgur.com/a/uOcKXBX)

Here's a list of functions and the parameters they require in the given order:
- link: link, text
- hover: hover text, base text
- command (upon clicking the text, the given command is run): command (must be preceded by a / to work), text
- hoverlink (a combination of hover and link): link, hover text, base text
- hovercmd  (a combination of hover and command): command (must be preceded by a / to work), hover text, base text


Note: If you wish to see the code for this formatting it is located in the TextUtils class within the util package. The code was written by Cassy343. https://github.com/Cassy343
