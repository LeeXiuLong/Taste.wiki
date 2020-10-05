# Technologies and Technical Challenges

Taste is a website, utilizing MongoDB to save user auth credentials and user input data. The site will utilize Google's Place's API to generate establishment locations that the user will reference for their reviews/ratings. 

## Google's Places API 

There are five types of requests available within the API: 

* **Place Search**: Returns a list of places based on a user's location or search string 
* **Place Details**: Gives detailed information about a specific place, with reviews included (will we have the user able to see google reviews of a specific place?) 
* **Place Photos**: Grants access to the millions of place related photos kept in Google's Place DB. 
* **Query Autocomplete**: Gives a prediction service for text based searches, returning suggested queries as users type. 

### Technical Challenges 

1. Syntax, Steps for incorporating the API into our project (reference: developers.google.com/maps/documentation/places)
   * Sign up for an API key (developers.google.com/console) 

2. Determining which of the 5 requests mentioned above will be used, and when they will be used

3. Connecting our backend database with the API.

## Backend: MongoDB/Express

   * All user data will be stored inside our mongo database. A user will have: 
     * username, email, name, password (hashed), profile photo
     * connections to: 
      * friends, reviews, ratings, places, favorite menu items 
 
### Technical Challenges: 
   1. Associations connecting users to corresponding data (friends, reviews, ratings, etc.) 

   2. Favorite menu items: Deciding whether users will choose from a list or will manually input item name (pros/cons of either) 

   3. Users' reviews/ratings:
      * Linking each review/ratings to a Google Places API location
      * Generating friends' reviewed places based on user's location input
      * Providing the average of all reviews for the restaurant's show page

 ## Frontend: React/Node.js
   * The site will incorporate frontend routes to navigate users through functionalities and user inputs 

   * Actions and reducers will handle events related to user data (input, signup, login, logout, search, etc.) 

   * Frontend react will work in tandem with the backend MongoDB database to retrieve data in a useable format 
   
   * Uses Google Places API to generate autocomplete suggestions for user's search fields, and link user's input data to a unique place ID provided by the API. The place ID can be used to retrieve information as well, providing that the place ID is saved 

### Technical Challenges: 
   * Inserting Google API functionality into users' input fields and in various show pages throughout the site
   
   * Styling each page, animations if needed  
 
   * Keeping track of states at different parts of the site and synchronization with the backend for efficiency 
