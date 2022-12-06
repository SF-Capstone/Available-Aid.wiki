# MVC
***

As per Laravel convention the MVC architecture has been used to develop this application. The application is divided into three interconnected elements: the model, the view, and the controller.

![MVC Model](https://github.com/Sam-sarwary/imagesForCapstone/blob/main/mvcModel.jpeg)

### Model
The model is the central component of the pattern. It is the application's dynamic data structure, independent of the user interface. Model files are located under app/models

![Model](https://github.com/Sam-sarwary/imagesForCapstone/blob/main/Models.png)

### View
View is the interface through which the user interacts with our application View files are located under resources/views folder

![View](https://github.com/Sam-sarwary/imagesForCapstone/blob/main/Views.png)

### Controller
Controller handles the action and updates the model accordingly. Controller files are located under app/Http/Controllers Under controller we have “WelcomeController.php” that act as a controller for main page, and then we have SheetsController.php that handles all the communication with model and loads the view to display the content to user for all other pages.

![Controller](https://github.com/Sam-sarwary/imagesForCapstone/blob/main/Controller.png)

### Routes
Routes accept the request and redirects it to relevant controller function. Route files are located under routes folder. 

![Routes](https://github.com/Sam-sarwary/imagesForCapstone/blob/main/Routes.png)

### Tests
All the test files are located under tests folder.
![Test Cases](https://github.com/Sam-sarwary/imagesForCapstone/blob/main/Testcases.png)