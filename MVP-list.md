Bazaar is a eCommerce application that allows users to sign up for a seller and or buyer account and publicly purchase or sell Magic the Gathering cards. Bazaar supports cart optimization, live pricing data, huerisitcs and, en-mass product entry.

## 1. Hosting on Heroku (tbd)

## 2. Accounts && user auth (buyers && sellers) login/logout and guest/demo login (tbd)

  * Users can sign up, sign in, log out
  * Users can use a demo login to try the site
  * Users can't use certain features without logging in
  * Users can sign in to both a Seller account and a user account through separate portals

## 3. Cards // products
  * users can visit a cards show page and see all of the available data on said card

## 4. Card // product search
  * users can search for cards via any the attributes of said card
  * user can sort their search result via attributes like price, relevence, ect.
  

## 5. Buyers portal (tbd)

  * Users can search for products via any heuristic of said card
  * implements cart CRUD
  * Users can check out and choose from available shipping options
  * Displays the cart optimization Ui
  * Allows for Mass product entry and parsing

## 6. Sellers portal (tbd)
  
  * implements CRUD for listings
  * Users can list products via a listing
  * Listings are displayed via a products show page
  * Sellers with a high rating will have their listing shown as a "featured listing" on said products show page


## 7. Production README (tbd)

## BONUS: Cart optimization (tbd)
  * Properly allows user to toggle optimization options
     1. match Sellers
     2. match Printing
     3. match condition
     4. match Set
     5. match rarity
  * Properly returns the items that have the lowest price according to the optimization options the user toggled
  * Displays the amount saved by using the cart optimizer


## BONUS: Mass Product entry (tbd)
  * allow users to input a arbitrarily large string and have it be parsed to items in there cart
  * returns the correct items in the correct amounts directly into the users shopping cart




