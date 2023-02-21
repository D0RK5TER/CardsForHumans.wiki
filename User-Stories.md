# User Stories


### Sign Up
+ As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form and access to material will be unavailable unless logged in.
### Login/Sign-Up
+ I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
+ Form should be a modal so it is visually appealling
+ I would like the website to log me in upon successful completion of the sign-up form and navigate me to the profile page
+ Invalid Data:
+ I would like the website to inform me of the anything going wrong and display the relevant info to fix the submission
+ I want the good data to persist so the whole form will not need to be filled out again
### Log in
+ As a registered and unauthorized user, I want a clear and easy way to login
+ I would like to be able to use my email or username in order to log in.
+ I would like the website to log me and redirect me to the profile page upon sucess.
+ Invalid Data:
+ I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
+ So that I can try again without needing to refill forms I entered valid data into.
+ I want to know which field is incorrect so I can adjust my submission

### Cards
+ As a logged in user, I want to be able Create a new card.
+ When looking at the modal:
+ I can write and submit a new card.
+ I can add the card to any deck that currently exists for my profile.
+ As a logged in user, I want to be able to view a list of all created cards specific to my account.

#### When I'm on the /cards page:
+ I can view the ten most recently posted Cards.
+ I can add cards to my decks or like a card to reference later
+ Info will only be available to logged in users

#### When I'm on the /mycards page:
+ I can edit the card so that the written text is updated
+ I can delete the card so that its availability is removed going forward
+ Only cards that I own should be able to be edited

### Decks
+ I want a logged in user to be able to make decks from scratch or use a template starting with the basic cards.
+ I want to be able to see all of my decks I have created and add or edit the cards used in each deck
#### Creating deck
+ I want to be able to start a deck with 0 cards or a basic card set to start
+ Iwant to be able to add or remove cards to the deck from the /deck/:id page
+ I want to be able to delete the deck so that I can keep /mydecks clean and orderly
### Editing Deck
+ I want a list of all cards displayed when visiting a specific deck.
+ I want to be able to add/remove cards from the deck (Edit)
+ I want to be able to delete decks so that they are removed from my profile 