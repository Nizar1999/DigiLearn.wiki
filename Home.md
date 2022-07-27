The course class is supposed to represent the courses, it has a composition relationship with the Chapter class as each course has its own chapters. Each chapter has one question, and each question has an array of possible answers.  
The question class is a super class of the ImageMCQ and TextMCQ classes, as both are types of questions.  
The Reader class contains methods used for Reading files while the Writer class contains methods used for writing to files.  
  
The Account class represents the data each account is supposed to hold, and the Password class contains the methods for the encryption algorithm.   
  
The GUI class contains methods so that each method is a frame, this allows easy transitions between frames as all that is needed is to call a method to get its frame and GUI components. This class is arguably the most important one, as it interacts with all other classes according to each frame’s needs.   
  
The Driver class not mentioned in this UML holds the main method, and it also contains a method that loads all the data from files to the corresponding classes on program start up.   
  
![Courses]("https://github.com/Nizar1999/DigiLearn/tree/master/screenshots/Courses.png")
Upon looking at the above screenshot, one can notice that all the courses are presented as folders by their names and that there exists a Metadata text file containing the names of all courses. Each course folder also contains the corresponding chapters as folders themselves.  
  
![](./screenshots/Meta.png) 
Upon closer inspection of the Metadata text file in the course folder, we can see that it contains the chapter names by order.   
  
Inside the chapter folders, each chapter contains a bunch of text files holding data that is read by DigiLearn to present the course.  
  
  
![](./screenshots/Resources.png) 
The resources folder contains the images of the courses, and a folder by the name of Accounts which contains all the accounts created and their corresponding data inside them.  
  
![](./screenshots/Encrypted.png) 
Inside each user folder there exists two text files, the first (one named the same as the username) contains the encrypted password of the user. The other contains the progress of the user in each course, course1/course2/course3 where courses 1 and 2  have 0 chapters completed, but course 3 has 4 chapters completed. 