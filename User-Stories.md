## Users
### Sign Up 
('/signup')
* I can create a new account for the site as an un-registered user. 
* When on the sign up page, I can enter my name, username, email, and password to create an account. 
* * The form informs me if the username or email I've entered is already in use.
* * The website directs me to my profile page upon successful account creation

### Login 
('/login')
* I am presented with a login option in the top right corner of the NavBar for all pages when not logged in. 
* I can use their email address and password to log into my account
* When on the login form modal
* * The website informs me of invalid credentials


## Websites (Feature 1)
### Create new website entry ('/site/create')
* if I am logged in, I am able to create a new website details page for a cool new website. 
* I will be able to add the following: 
* * Images of the website features;
* * Description of the website and its utility
* * Tags related to the use of the website

### View details page ('/site/:id')
* I am able to view a cool website's details, features, and ratings. 
* If I am logged in but not the website is not mine, I can leave a review and/or save it in a collection of mine.

### Update details page ('/site/:id/edit')
* If I am the user who uploaded the site, I am able to edit details or delete the page.

### Delete details page ('/site/:id/delete')
* If I am the user who uploaded the site, I am able to delete this site entry


## Reviews (Feature 2)
### Create review for a website ('/site/:id/review')
* I am able to create a review for a website, and provide a rating based on a 5-point system.

### View reviews ('/site/:id/reviews')
* I am able to view all reviews and ratings for a website.

### Update review ('/site/:id/review/:id')
* I am able to edit my review of a website.

### Delete review ('/site/:id/review/:id/delete')
* I am able to delete my review of a website.



# Bonus
## Collections
### Create new collection and add to collection.
* As a signed in user, I am able to create a new collection with a custom name, and add websites that I want into said collection

### View collections of others
* I am able to view the collection of others

### Edit collection
* I can edit my collection entries, and the name/description.

### Delete collection
* I can delete my collection.


## Tags
### Create new tag
* As a signed in user, I am able to create a new tag. 
* * However, the tag must be unique, and will not let me create a duplicate tag. 

### View websites by tag
* I am able to view a list of websites based on their tag. 