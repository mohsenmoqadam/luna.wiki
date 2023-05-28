Manifest
========
Today we have millions of mobile or web applications that provide service for their user and one of the main feature of these apps are Chat!
With this feature, users can do chat with each other. We can use different solutions to provide this feature for any app, from using cloud services to hiring a team to develop this feature for us. But each method has its pros and cons and if we want to hire a team to develop this feature, the free-source solutions have some limitations and aren't completely reliable for any load tolerance. 

I think the better solution is to separate the components and tools that we require for developing the chat feature and use each of them in its well-behaved domain. then if required we try to scalable each component or tool, if it is converted to a bottleneck in our architecture.

We start with a data warehouse! Where all data about any chat persist in it. We have many tools to hold chat data with them, like Cassandra, CouchDB, MySQL, MariaDB and so on. and one question is which of them is better for our target. To respond to this question we must familiar with our data context and our experiences and our architecture/requirement!

**1. Data Context**:
In a chat system data has a relational structure so `RDBMS` can be proper for dealing with this type of data.

**2. Our Experiences**:
`NoSQL` databases like Cassandra require a bigger team and more technical knowledge if we want to use them in large-scale environments! For many usages, if we hire a three-node Cassandra cluster, it represents a good performance and concerns increase when we want to scale our cluster to a number more than 3 noded! Here is where we require more technical knowledge and a bigger team and finally we dive into a marsh if we can't access more money of our product!

**3. Our Architecture/Requirement**:
Absolutely I can't design architecture that has the most fitness for any infrastructure that any organization previously developed, but I can design architecture that has good fitness to other infrastructures and provide solutions for an organization that haven't a clear vision about this feature and only they want to try this feature with minimal cost and if they get good feedback then scale this feature with minimal concerns.

So based on the above comment I propose a solution that represents RDBMS like a specific chat database and I use MariaDB for this purpose.
