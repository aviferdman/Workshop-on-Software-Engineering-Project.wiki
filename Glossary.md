## Table of contents:
* [Users](#Users)
   * [State between user and system](#State-between-user-and-system)
   * [State between user and store](#State-between-user-and-store)
* [Market](#Market)
* [Transactions](#Transactions)
* [Purchase Types](#Purchase-Types)
* [Purchase Policy](#Purchase-Policy)
* [Discount Types](#Discount-Types)
* [Discount Policy](#Discount-Policy)
* [Bids](#Bids)
* [External Systems](#External-Systems)


## Users
   ## State between user and system
   ### User
       Guest or member.
   ### Guest
       A user who didn't sign up to the system, or didn't log in to the system.
   ### Member
       A user who sign up to the system, and logged in to the system.
   ### System manager
       The person in charge of the whole market system.
   ## State between user and store
   ### Store founder
       A member that opened the Store.
   ### Store owner
       A member that is either a store founder or has been assigned as an owner by another owner.
   ### Store manager
       A member that was assigned by a store owner or another store manager with the appropriate
       authority as the store manager.
   ### Permission
       A collection of activities which the user is allowed to do.

## Market
   ### Product
       An object for consumer use. ןt is anything that can be offered to a market to satisfy the desire or need of a customer.
   ### Store
       Offers a collection of products.
   ### Policy
       A collection of rules which the stores enables.
   ### Shopping basket
       A collection of product which a user chose from a specific store.
   ### Shopping cart
       A collection of all the shoping baskets of a specific user. A user can purchase only the whole shopping cart.
 
## Transactions
   ### Purchase
       The marked cart's price is calculated. If all the products are still available the user transfer money to the stores and deliveries are set.
   ### History
       Saves the purchases made in the system. Let users see their past purchases. Let store managers with suitable permissions see past purchases made 
       from the store.

## Purchase Types
   ### Immediate Purchase
       the user pays the product's tag price and immediately buys it.
   ### Purchase Offer
       the user offers a price for the product, the seller may accept or refuse the offer. The user buys the product only after the seller accept the 
       offer.
   ### Auction sale
       A product has an initial price, users may offer a greater price as long as the auction is still running. At the end of the auction, the user that 
       offered the greatest price buys the product. If no valid offer has been made by any user, the product is not sold.
   ### Lottery Purchase
       A product has a price and purchase period in which it can be bought. Users can buy winning chances for the product. Users may buy chances in any 
       price as long as the total payments from all the participants does not exceed the product's price. When the total payment reach the product's 
       price, a lottery for the product is conducted where each user's chance to win is in proportion to the price they payed. The winner of the lottery    
       buys the product. If the total payment does not reach the product's price in time, the product is not sold and the participants are refunded.

## Purchase Policy
   ### Defines who is allowed to purchase products in the store, the possible purchase types and their principles.

## Discount Types
   ### Visible Discount
       Composed of discount percentage and duration. During the discount's duration, users will be able to see the product's discounted price, original 
       price and the discount's end date.
   ### Conditional Discount
       Composed of discount percentage, duration and discount's conditions. Similarly to a visible discount, the users will be able to see the discount 
       of the product, but the users must answer the discount's conditions in order to receive it.
   ### Hidden Discount
       Composed of discount percentage, duration and discount code. This discount is not visible to users. At payment, a user can add a discount code 
       and if the discount's duration didn't pass, they receive the discount.

## Discount Policy
   ### Defines who is allowed to get the discount and in which way, while purchasing products in the store, the discount types, and their principles. 

## Bids
   ### Definition
   Defines a special price for product in store.
   ### Accept
   Once the bid is accepted by all owners and founder, the user would buy the product with the bid suggested price.
   ### Disinclined
   Once the bid is disinclined by any of the owners or the founer, it wouldn't be rellevant anymore.

## External Systems
   ### External Delivery System
       An external system responsible for supplying the products to the costumers.
   ### External Payment System
       An external system responsible for money transfer.