# Welcome to the Web_Lesson4 wiki!

## In this assignment, we covered some basic JQuery principles and how we can manipulate the DOM with it. We also played around a bit with the Github API, learning how to make requests and receive responses before translating those responses into something we can manipulate. In our case, we looked up Github users by name and then retrieved information and displayed it on the page; info such as their name, user name, Github url, profile picture, and so on.

### Starting with the first part of the assignment: we were given a blank canvas like so:
 ![unhovered](https://github.com/JimmyBlundell/Web_Lesson4/blob/master/ICP/Hover/screenshots/unhovered.png)
We then needed to edit the javascript (I used jquery in mine) to update the background image of the main box with the image that you hover over, while also replacing the text. The functionality can be seen in these three screenshots:
![hover1](https://github.com/JimmyBlundell/Web_Lesson4/blob/master/ICP/Hover/screenshots/hover1.png)

![hover2](https://github.com/JimmyBlundell/Web_Lesson4/blob/master/ICP/Hover/screenshots/hover2.png)

![hover3](https://github.com/JimmyBlundell/Web_Lesson4/blob/master/ICP/Hover/screenshots/hover3.png)

This was a relatively straightforward example, and using jquery made it very easy to manipulate the DOM. The link to my JQuery code can be found here: [Javascript (JQuery)](https://github.com/JimmyBlundell/Web_Lesson4/blob/master/ICP/Hover/hover.js)
As you can see, it is only a few lines each to achieve the desired functionality.

Moving on, in the next task, we used Github's API to grab user profile details and display them on the page. Again, we were given starter code for html and css, and were required to write the javascript using jquery. Here are some screenshots detailing functionality, the first starting with me successfully finding a user (myself!):
![userfound](https://github.com/JimmyBlundell/Web_Lesson4/blob/master/ICP/GitHubUserFinder/screenshots/userfound.png)

Here, you see my username, my profile picture, my user ID, as well as a working link to my actual github page. In the other case, I typed in a random github username that didn't exist. This is the output:

![usernotfound](https://github.com/JimmyBlundell/Web_Lesson4/blob/master/ICP/GitHubUserFinder/screenshots/usernotfound.png)

And, as usual, the link to my javascript code, where most of the work was done:
[javascript/jquery code](https://github.com/JimmyBlundell/Web_Lesson4/blob/master/ICP/GitHubUserFinder/script.js)

This lesson did a great deal to show me how JQuery can easily be used to manipulate the DOM in an efficient manager, as well as hot to use some APIs!