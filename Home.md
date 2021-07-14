Welcome to the mimo-challenge-android wiki!

The purpose of this app is to showcase how we can implement a feature of the 'Mimo' app. This involves displaying a list of lessons to the user; the user is required to complete the lessons. Once a lesson is solved, it is saved to a local storage with it's start date and end date.
There are 2 types of lessons: 

1. read-only: this type of lesson can only be read by the user. It is considered 'solved' once the user clicks on the 'Run' button in the app
2. read-write: this type of lesson requires the user to input some text to complete the lesson. The input to be entered by the user is known before-hand

## Technology Stack

We worked under the assumption that the app needed to be shipped as soon as possible:

* Programming language: Kotlin -> null-safety option provided (very useful for widgets who need to display data provided), a single kotlin file can contain interfaces, Objects, classes and so more

* Presentation layer: MVVM -> fast to set up, no need to reference the view in another class; google already provides the necessary components (libraries) to interact with the view. Moreover, we tried to decouple as much as possible our app to ease our tests and take into consideration any feature improvement

* Dependency injection: Hilt -> very easy to integrate, and prevents us from having to manually inject dependencies throughout our code, therefore making easy to set up up our tests

* Network/API calls: Retrofit 2, OkHttp3

* Asynchronous operations and reactive streams: RxJava2 -> well-known library, we use the full power provided by it's Kotlin extension to 
 write a compact code with no need for callbacks; an asynchronous code that may also run partially sequentially


## The code itself

* As described above, we use google's mvvm architecture components at the presentation layer; moreover we tried as much as possible to decouple our app based on a clean architecture: presentation, domain, data and device layer. We tried as much as possible to limit the view's job i.e rendering

* We identified 2 types of lesson contents: editable and non-editable. The main difference being that the user has to input some specific text in other to complete solving the latter 

* We identified 3 use-cases performed by the user: Get lessons, Solve/Complete a lesson, Restart the challenge. Irrespective of the operation, we have at most 2 outcomes: success and/or failure

* The only remote operation we are required to perform is to fetch the lessons. So assuming the user has fetched the lessons, we work under the assumption that he can complete the challenge without the need to be connected to the internet. To perform this, we use an offline-first approach with Room serving as our local storage. When the user is offline however, we often prompt him to activate his internet access to have an up to date version of the lessons

* To have the display as described by the project requirement, we needed to parse the data provided; this was also necessary to limit the view's responsability 

* We used Hilt to provide our dependencies across the app: this library is pretty new and comes with it's perks so it was the opportunity for us to give it a try
 