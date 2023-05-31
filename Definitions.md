On this page, I do all the definitions. These create more clarity in scripts and it will help to bring closer the common mind and language.
* #### ***UID***
    A `BigInt` that identifies Starter or Follower.
* #### ***CRA***
    The creation time of a conversation or timeline.
* #### ***MDA***
    The modification time of a conversation or timeline.
* #### ***Timeline***
    A timeline is an abstract concept representing a sorted key-value set of messages. In this concept, the key is a number that we named message-sequence and the value is the message metadata and message body. 
* #### ***MessageID***
    Each message in the timeline has an ID named message-id or message-sequence that is a `BigInt` number and represents the precise position of a message in the timeline. 
* #### ***Starter***
    Numeric identifier of person that creates conversation. This ID is a `BigInt`.
* #### ***Follower***
    Numeric identifier of the person that a conversation has been created with her or his.
* #### ***CID***:
    **C**hat or **C**onversation **ID**entifier. A `BigInt` and a unique number that each chat can retrieve with it from the database.       
* #### ***StarterID***:
    **Starter** **ID**entifier. A `BigInt` number that identifies which user created the chat.
* #### ***FollowerID***:
    **Follower** **ID**entifier. A `BigInt` number that identifies which user is on the other side of the chat.
* #### ***LastMessageSequence***:
    A `BigInt` number defines the last message position in the timeline.
* #### ***LastEventSequence***:
    A `BigInt` number counts events that happened on the timeline. When the user edits or deletes one message, the server increases this sequence number by one. Since we do not want to inform the client precisely for each event, with use of this sequence server informs the client that the timeline has one or more events and old messages that the client caches are not valid, and the client must expire all messages and get the required message based on user requirement.
* #### ***PinnedMessages***:
    A JSON array holds a list of message IDs.
* #### ***StarterStartSequence***:
    A `BigInt` number points to a message-id. When the starter creates a conversation for the first time, this number is 1 (points to action message-id). Since we don't delete a conversation permanently if the starter removes his conversation and creates it again, this number point to the last sequence of the timeline (points to action message-id). With this approach, the starter sees the timeline clean so that no message exists in the timeline.     
* #### ***StarterDeliveredSequence***:
    A `BigInt` number points to the last message-id delivered to the starter's client application.
* #### ***StarterSeenSequence***:
    A `BigInt` number points to the last message-id that the starter has seen it.
* #### ***StarterBadge***:
    A `BigInt` number counts the number of messages the starter has not seen.
* #### ***StarterIsMuted***:
    A `Boolean` represents a starter that has been muted by the follower.
* #### ***StarterIsBlocked***:
    A `Boolean` represents a starter that has been blocked by the follower.
* #### ***StarterIsDeleted***:
    A `Boolean` represents that a starter has deleted her | his conversation.
* #### ***FollowerStartSequence***:
    A `BigInt` number points to a message-id. When the follower creates a conversation for the first time, this number is 1 (points to action message-id). Since we don't delete a conversation permanently if the follower removes his conversation and creates it again, this number point to the last sequence of the timeline (points to action message-id). With this approach, the follower sees the timeline clean so that no message exists in the timeline.
* #### ***FollowerDeliveredSequence***:
    A `BigInt` number points to the last message-id delivered to the follower's client application.
* #### ***FollowerSeenSequence***:
    A `BigInt` number points to the last message-id that the follower has seen it.
* #### ***FollowerBadge***:
    A `BigInt` number counts the number of messages the follower has not seen.
* #### ***FollowerIsMuted***:
    A `Boolean` represents a follower that has been muted by the starter.
* #### ***FollowerIsBlocked***:
    A `Boolean` represents a follower that has been blocked by the starter.
* #### ***FollowerIsDeleted***:
    A `Boolean` represents that a follower has deleted her | his conversation.
* #### ***KiVi***:
    A JSON object that provides key-value storage per conversation or each message.
* #### ***Objects***:
    A JSON object that provides key-value storage per each message for all types of non-txt media that are attached to a message. 
* #### ***Actions***:
    A JSON object that provides key-value storage per each message for all types of actions or emojis that are attached to a message. 
    


     
