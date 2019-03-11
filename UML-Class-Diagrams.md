The design of the project is based around MVVM (Model-View-Viewmodel) architecture. 

The main components of the Model-View-ViewModel architecture are:

1. Model: Represents the entities needed in our application domain (ex. Users, Books, Notification, etc.) and consists of the database layer where the models are stored. Essentially, our Model classes and our Firebase database make up our models. Data from the Firebase database is exposed to the ViewModel as a stream of observable data.

2. ViewModel: Abstracts interactions between the model and the view. Ensures that the views do not directly interact with the model which ensures that the view can only interact with the model in specific ways. Transforms an observable stream of raw data from Firebase (usually in the form of a DataSnapshot) and returns an observable stream of parsed model classes to the View. For example, a query for a user from the database will transform the instance of DataSnapshot into an instance of the User model class.

3. View: Simply responsible for rendering the data to the UI. We attempt to take the passive view approach as much possible in our app. In this approach, the view does not contain any business logic and only the ViewModel contains the business logic.

Essentially, our MVVM architecture heavily relies on the Observer pattern since the Views and the ViewModels operate on LiveData<T> which is a Lifecycle-aware Observer provided by the Android library.

Additionally, the use of ViewModels also in a sense follow the Singleton pattern since the way that Android instantiates ViewModels restricts only one instance of a particular ViewModel class per activity so it acts like a "mini-singleton". This is to ensure that data survives configuration changes and to prevent views from containing too many instances of LiveData<T>.

Resources on MVVM Architecture:
1. https://proandroiddev.com/mvvm-architecture-viewmodel-and-livedata-part-1-604f50cda1
2. https://android.jlelse.eu/why-to-choose-mvvm-over-mvp-android-architecture-33c0f2de5516
3. https://medium.com/upday-devs/android-architecture-patterns-part-3-model-view-viewmodel-e7eeee76b73b
4. https://developer.android.com/topic/libraries/architecture/livedata
5. https://developer.android.com/topic/libraries/architecture/viewmodel

<<get/set>> is used as a prototype to indicate the inclusion of public getter and setter methods for an attribute. 
## Full UML Class Diagram
Image can be downloaded [here](https://github.com/CMPUT301W19T11/Atheneum/blob/master/doc/Atheneum_Full_UML.png) for better viewing
![](https://github.com/CMPUT301W19T11/Atheneum/blob/master/doc/Atheneum_Full_UML.png)

## Class Diagrams for Model Classes Only
![](https://github.com/CMPUT301W19T11/Atheneum/blob/master/doc/Antheneum%20Class%20UML.png)