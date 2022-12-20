The goals of the Minimally Viable Product will be simple and contain the basic functionality needed for the site to operate.  See the Roadmap for specific future project goals.  The primary objective of this site is to provide a way to aggregate useful posts from the Discord server in a way that allows students to easily see helpful posts that relate to their current classes.  Posts should be submitted to the site initially and should be grouped by class.  The information in the posts ideally will expand on topics learned in class, provide clarification to topics discussed in class, or give useful insight.

# Requirements:
## Architecture  
* Site should contain a frontend, backend, and at least one database to store data
  * Frontend should be made with React
  * Backend should be .NET 6.0 API
  * Database tables should be able to store posts with relevant properties and perform authentication
## Authentication
* Users should have the ability to login with a username and password
  * Users should be required to provide a valid SNHU email address before being able to create an account
  * Users should be assigned a role of either Admin, Moderator, or User based on predefined criteria
  * Passwords should be stored in a secure and encrypted manner and users should be prompted to use a password they do not use elsewhere
## Posting
* Users should be able to make posts under specific classes in a forum like environment
  * Posts should be text based
  * Posts should be able to contain URLs
  * Posts should have a reasonable character limit
  * Posts will need to be approved by a moderator or admin before being able to be viewed by other users
## Searching
* Users should be able to search or identify useful posts quickly
  * There should be a voting system to allow users to rate how useful a post is for a specific class
  * There should be a search system to review posts in a specific class
    * There should be tags on each post that identify the type of post it is (related topic, specific assignment help, etc)
  * Posts should be able to be sorted by date created or rating


