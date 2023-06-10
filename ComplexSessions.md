Although you can store very complex objects and large objects in Sessions (depending on the capacity of your session storage mechanism), whether or not you should is a different matter.

## Single Source of Truth

I typically think that you should minimise this as much as you can. The idea is that, as much as possible, you should strive to simplify how you manage data and maintain a "single source of truth" in your application. If your sessions grow large and basically replicate the data that you have in your database tables, my experience is that this is asking for trouble. 

Below is a list of some of the things that you need to do if you have sessions that replicate persisted data.

1. Update or delete data in one location or both locations. Whether or not you handle both locations or only one may depend on the current context. Maybe you want to update one while keeping the other the same. Maybe you need to update both. Maybe you want to update one and delete the other. The simple action of **Updating** suddenly becomes a mix of possible actions.
2. Merging the data. In some cases, you might need to merge the data. Which source needs to be merged to which? Which is the source of truth? What happens to the data that was merged? Is it still relevant or should it be deleted? What happens to the data that received the merge? Should the current UI be updated to reflect the newly merged data?

With smartphone interfaces, the idea of saving to local has all but been eliminated. The only data that exists it the data that which is on the server, or which is waiting to be uploaded. This makes the mental model much simpler for the end user.

I do think that Sessions have their place. However, as much as possible, they should serve as IDs and simply point to the single source of truth for content. Managing two sources of data is generally a huge pain and should be avoided.

If the requirements state that you need to store the data in multiple locations, one local and one on the server, one temporary and one persisted, ask yourself whether the customer can make sense of this? In most cases they can't. By rethinking the UI and applying "single source or truth", you will generally also make the UI much more pleasant to use.

