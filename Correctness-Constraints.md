# Correctness Constraint #1: 
Every user has unique name identified by the system – no two users with the same name.
## Enforced By:
User management enforces this constraint in the register process.

# Correctness Constraint #2: 
System has at least one administrator – an administrator has to be a registered member.
## Enforced By:
User management manages all registered users including the admins, as the system loads a default admin Is registered and added to the admins collection, the user management will ensure that there is at least one administrator any time.

# Correctness Constraint #3: 
Store manager and store owner must be members.
## Enforced By:
To create a manager or an owner a member state of the user must be provided to the factory – in every other case exception is thrown and the action is prohibited.

# Correctness Constraint #4: 
Active store must have at least one owner. 
## Enforced By:
Founder class – every store has at least one founder who is  also an owner of the store.
Class diagram cardinality enforce this.

# Correctness Constraint #5: 
Store has to have: 
* Purchase and discount types. Default type is acceptable.
* Policy of purchase and discount. Default of neither of them is possible. 
## Enforced By:
* Discount and policy enforced by class diagram.
* Purchase types not enforced currently.

# Correctness Constraint #6: 
Buyer has single shopping cart that includes all shopping baskets of the buyer.
Every buyer has at most one shopping basket for each store. 
## Enforced By:
Enforced by association class "ShoppingBasket" and cardinality in class model.

# Correctness Constraint #7: 
User's shopping cart owned exclusively by him and must not be altered by a different user. 
## Enforced By:
Cardinality between user and shopping cart.

# Correctness Constraint #8: 
Rules of integrity
1) It is not possible to charge buyers money for transactions they have not made or in amounts different from the amounts presented.
2) It is not possible to successfully complete a purchase process without paying the required amount for the product
3) A seller cannot receive payment other than as a result of a successful buying process.
4) Management permission of an administrator, store owner, store manager can not contradict the rules Integrity.
## Enforced By:
1) Enforced by the Store. It charges the users just as the price of the shopping basket.
2) Enforced by the Payment adapter and the Store. If the required sum hasn't been payed, return fail status. Then the Store cancel the transaction.
3) Enforced by the Store and the Transaction. If the payment failed, the Transaction returns this status for the Store, then the store refunds the user. 
4) Enforced by the Administrator, Owner, Manager. The admin has only read-only permissions (such as viewing histories). The Owner and Manager manages a set of well-defined permissions which enables those roles to do just what they allowed to do. 

# Correctness Constraint #9: 
Connection to external systems: 
* A connection to external payment systems.
* A connection to external delivery system. 
## Enforced By:
Enforced by the Delivery adapter and Payment adapter.

# Correctness Constraint #10: 
At any given moment there is a non-negative amount of products in each inventory defined in the system. 
## Enforced By:
Enforced by the Store. Before every single purchase make sure the existing quantity of a specific product is not less than the required quantity.












 

