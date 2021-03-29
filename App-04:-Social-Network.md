# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to FaceBook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)  Please read the BlueJ book for a deeper understanding of the concepts covered.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram
![](https://github.com/MohammedAhmed1-cell/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshot%202021-03-29%20at%2011.26.37.png)
### UML: Class Diagram
![](https://github.com/MohammedAhmed1-cell/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshot%202021-03-29%20at%2011.56.40.png)
## Testing
### Screen Shots of Each Feature
![](https://github.com/MohammedAhmed1-cell/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshot%202021-03-29%20at%2012.11.41.png)
![](https://github.com/MohammedAhmed1-cell/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshot%202021-03-29%20at%2012.14.43.png)
![](https://github.com/MohammedAhmed1-cell/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshot%202021-03-29%20at%2012.15.47.png)
![](https://github.com/MohammedAhmed1-cell/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshot%202021-03-29%20at%2012.18.03.png)
![](https://github.com/MohammedAhmed1-cell/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshot%202021-03-29%20at%2012.18.37.png)
![](https://github.com/MohammedAhmed1-cell/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshot%202021-03-29%20at%2012.21.47.png)
### Black Box Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | 
|:---:|-----|------|------|------|
| 1 | Post Message | "I love Visual Studio 2019" | Display all | Displayed "I love Visual Studio 2019" |
| 2 | Post image | Filename: Mauritius.jpg, Caption: "Best island in the world" | Display all | Filename: Mauritius.jpg, Caption: "Best island in the world" | 
| 3 | DisplayMenu All Posts | 3 | All post should be displayed | Posts were all displayed | 
| 4 | Delete message | id: 1 | Should delete post number 1 | Post number 1 is deleted | 
| 5 | Like post | id: 1 | Display all | 1 person liked this | 
| 6 | Unlike post | id: 1 | Display all | 0 people have liked this |
| 7 | Add comment | id: 1, Enter your comment: Love this post!!! | Display all | 1 comment(s). Love this post!!! |
| 8 | Quit | enter number 7 | The terminal should stop | terminal has stopped |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation
