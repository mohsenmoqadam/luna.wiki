Draft
====
On this page, I do all the definitions. These create more clarity in scripts and it will help to bring closer the common mind and language.

* #### ***CID***:
    **C**hat or **C**onversation **ID**entifier. A `BigInt` and a unique number that each chat can retrieve with it from the database.       
* #### ***StarterID***:
    **Starter** **ID**entifier. A `BigInt` number that identifies which user created the chat.
* #### ***FollowerID***:
    **Follower** **ID**entifier. A `BigInt` number that identifies which user is on the other side of the chat.
* #### ***MessageSequence***:
    A `BigInt` number that defines message position in the timeline.
* #### ***EventSequence***:
    A `BigInt` number that counts events that happened on the timeline. When the user edits or deletes one message, the server increases this sequence number by one. Since we do not want to inform the client precisely for each event, with use of this sequence server informs the client that the timeline has one or more events and old messages that the client caches are not valid, and the client must expire all messages and get the required message based on user requirement.
* #### ***PinnedMessages***:
    A JSON array that holds a list of message IDs.
* #### ***StarterStartSequence***:
    A `BigInt` number points to a message-id. When the starter creates a conversation for the first time, this number is 1 (points to action message-id). Since we don't delete a conversation permanently if the starter removes his conversation and creates it again, this number point to the last sequence of the timeline (points to action message-id). With this approach, the starter sees the timeline clean so that no message exists in the timeline.     
* #### ***StarterDeliveredSequence***:
* #### ***StarterSeenSequence***:
* #### ***StarterBadge***:
* #### ***StarterIsMuted***:
* #### ***StarterIsBlocked***:
* #### ***StarterIsDeleted***:
* #### ***FollowerStartSequence***:
* #### ***FollowerDeliveredSequence***:
* #### ***FollowerSeenSequence***:
* #### ***FollowerBadge***:
* #### ***FollowerIsMuted***:
* #### ***FollowerIsBlocked***:
* #### ***FollowerIsDeleted***:


     
