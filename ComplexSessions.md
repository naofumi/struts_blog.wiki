Although you can store very complex objects and large objects in Sessions (depending on the capacity of your session storage mechanism), whether or not you should is a different matter.

##  Keeping sessions simple

A typical example of using a session is for a shopping cart in an e-commerce application. As a customer is adding items to the cart, they can add the ID of that item to the session. When the customer checks-out, then the application can read the session and add the items to the order.

The advantage of this is that the shopping cart data will not be saved in the database and will be automatically discarded when the user closes their browser (the session is discarded). However, it is also possible to save the shopping cart in the database and delete old carts periodically. Both approaches are equally valid.

Typically, the session will be kept simple. Often it will only contain the item IDs and quantities. Information like the unit price of the item will be stored in the database anyway so it does not make sense to store this in the session. In fact, if we do store it, we will need to think what we should do if the data in the session is different from that in the database (maybe due to a price update that happened during the shopping session).

Whenever you store the same data in more that two difference locations, synchronisation will become a concern. Unless there is a good reason to do this, you should generally avoid it. 

## Single Source of Truth

As much as possible, you should strive to simplify how you manage data and maintain a "single source of truth" in your application. Below is a list of some of the headaches that you may experience if you fail to do this.

1. When reading data, you have to consider which data source you will trust. If data exists in both the session and the database, which will you trust and display to the user? If data only exists in the database, do you need to replicate that into the session? If it's only in the session, when will you update the database?
2. When the data in the session and the database are different, you need to decide how to reconcile them? Do you completely replace the session data with the database or vice versa? Do you merge them, and when doing this, will you overwrite with the session or the database?
3. When do you read the data from the database and when do you write? When do you just display data from the session without accessing the database?

More importantly, storing the data in two locations is not only confusing for the application developer, it is also complicated for users. In fact, with smartphones after the iPhone, the idea of having a state in RAM (non-persisted) and having a separate saved state has all but been eliminated. Every form that you submit in your mobile app will automatically be saved, both on your device and in the cloud.

If the requirements state that you need to store the data in multiple locations, one local and one on the server, one temporary and one persisted, ask yourself whether the customer can make sense of this? In most cases they can't. By rethinking the UI and applying "single source or truth", you will generally also make the UI much more pleasant to use.

This is the reason that I discourage storing complex data in the session. Instead, you should strive to minimise the data and keep it simple. The more data you have, the more trouble it will be to keep it synchronised. Just store the bare minimum that will enable the user experience that you are aiming for, no more.

## Too much flexibility

Sessions in Java allow you to store objects as is. Unlike relational databases, you are not expected to draw ERDs and contemplate how the data should be stored and normalised. You just store the data. This general lack of discipline when storing data in the session will lead to a lot of headaches down the road.

If you are storing data into a long lived database, developers will tend to feel some responsibility towards making the data well structured. However, when it comes to sessions, the quick and dirty path will often be chosen.

To prevent this from happening, just try to be cautious when sessions are being overused. It's rarely a good idea.