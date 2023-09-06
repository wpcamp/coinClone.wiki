# User Stories 

## Users
_Sign Up_

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the /signup page:
I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
I would like the website to log me in upon successful completion of the sign-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the sign-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

_Log in_

As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the /login page:
I would like to be able to enter my email and password on a clearly laid out form.
I would like the website to log me in upon successful completion of the log-in form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the log-in form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

_Demo User_

As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
When I'm on either the /signup or /login pages:
I can click on a Demo User button to log me in and allow me access as a normal user.
So that I can test the site's features and functionality without needing to stop and enter credentials.

_Log Out_

As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
While on any page of the site:
I can log out of my account and be redirected to a page displaying recent FauxTweets.
So that I can easily log out to keep my information secure.

## 1. Watchlist

_Create a watchlist_ 

As a logged-in user, I want to be able to add more projects to my watchlist.
When I'm on the /home or /asset/:id  pages:
I can add a coin to my watchlist so that I can stay up to date with projects that I’m interested in

_Read Watchlist_

As a logged-in user, I want to be able to view the coins in my watchlist.
When I'm on the /watchlist page:
I can view all the coins in my watchlist so that I can stay up to date with projects that I’m interested in

_Update Watchlist_

As a logged-in user, I want to be able to edit my watchlist name to keep it in theme with the coins it holds
When I'm on the /watchlist page:
I can click "Edit name" button to change watchlist name

_Delete Watchlist_

As a logged-in user, I want to be able to delete coins from my watchlist by clicking a Delete button associated with the specific coin.
When I'm on the /watchlist page:
I can click "Remove" to permanently remove a coin from my watchlist
This will allow me to keep my watchlist as up to date and topical for me as possible 


## 2. Comments

_Create Comments_

As a logged-in user, I want to be able to post a comment for a specific crypto project.
When I'm on /assets/:id : 
I should be able to write text, indicate whether I’m Bullish/Bearish, and click on the "submit" button.
I can write and submit a new comment for a project.
So that I can share my thoughts and opinions with other users about this project

_Read Comments_

As a logged-in user, I want to be able to view a selection of the most recent comments from other users on a crypto project.
When I'm on the /assets/:id :
I can view all comments about this project.
I can read the thoughts and opinions of other expert traders on this platform.

_Update Comments_

As a logged-in user, I want to be able to edit my comments by clicking an Update button associated with the comment.
When I'm on the /assets/:id :
I can click "Update" to make permanent changes to comments that I have posted.
So that I can fix any errors I make in my comments.

_Delete Comments_

As a logged-in user, I want to be able to delete my comments by clicking a Delete button associated with a comment.
When I'm on the /assets/:id :
If I have already left a comment I can click "Delete" to permanently delete a Comment I have posted.
Crypto markets are so fluid that I may not always agree with what I’ve said in the past



## 3. Portfolio

_Create Portfolio (buy crypto)_

As a logged-in user, I want to be able to purchase crypto.
When I'm on /assets/:id : 
I should be able to purchase a specific amount of crypto in USD by inputting the amount and clicking ‘Buy’ and then ‘Confirm’ on the popped up modal

_Read Portfolio_

As a logged-in user, I want to be able to view my portfolio and all of my holdings
When I'm on the /home or /account pages:
I can view my total balance as a dollar amount but not the specific coins in my portfolio
When I’m on the  /my-assets page: 
I can view an in-depth overview of what coins I own and their current value, as well as the USD amount in my account (purchasing power)

_Update Portfolio_

As a logged-in user, I want to be able to deposit more USD into my account to allow me to transact
When I'm on the /my-assets page:
I can click "Add Cash" to increase the amount of USD that I have in my account, allowing me to buy more crypto

_Delete Portfolio_

As a logged-in user, I want to be able to sell my crypto holdings.
When I'm on the /assets/:id :
I should be able to sell a specific amount of crypto by inputting the amount in USD and clicking ‘Sell’ and then ‘Confirm’ on the popped up modal


## 4. Crypto Data

_Read Crypto API data_

As a logged-in user, I want to be able to view the real-time dollar value of crypto projects, as well as other associated financial data
When I'm on the /home or /my-assets page:
I can view the value of coins as a dollar amount 
When I’m on the /asset/:id page: 
I can view the value of coins as a dollar amount as well as other key financial data

_Update Portfolio_

As a logged-in user, I want to be able to view the most up-to-date value of a coin
This is achieved by interacting with CoinMarketCap API and data will be visible on both the /my-assets, /asset/:id, and /home pages. 


## Future Implementations

# 5. Transactions
Logged-in users should be able to view their transaction history. 
Logged-in users should be able to "order" crypto at a certain time/frequency. 
Logged-in users should be able to cancel transactions

# 6. Search
Logged-in users should be able to search for a crypto by name or ticker. 
Logged-in users should be able to view the results of their search. 



