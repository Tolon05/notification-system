1. Scalable Notification System

    * This system is designed to send notifications to users when events happen, 
      similar to Facebook, Uber, or Slack. It supports in-app, push, and email notifications, and is built for high scalability, reliability, and low latency.

    * The system handles:

        * Event-triggered notifications (new message, order shipped, new comment)
        * Multiple delivery channels: in-app, push, and email
        * User preferences: users can enable/disable channels
        * Rate limiting: prevents spamming users
        * Duplicate prevention: avoids sending the same notification twice
        * Retry on failure: ensures delivery even if a service is temporarily unavailable

      The system is designed for millions of daily users and can handle hundreds of millions of notifications per day.

    * Key Features
        * High Availability: Stateless services and horizontal scaling.
        * Scalability: Queue and workers allow processing millions of notifications per day.
        * Fault Tolerance: Durable queues, retries, and queues ensure 
          no notifications are lost.
        * Low Latency: Push notifications are delivered instantly when possible, 
          in-app notifications are fast.
        * Eventual Consistency: Notifications may arrive slightly delayed during spikes, 
          but the system remains available.



2. Architecture Diagram

    ![Architecture Diagram](assets/architecture.png)

    * Event Producers -> When an event occurs (new comment, order sent, etc.), 
                         they send an event to the Notification Service.

    * Notification Service -> Checks user preferences, rate limiting (do not spam), 
                              avoiding duplicates, prepares a message, decides which channels to send through, puts a task into the message queue 

    * Message Queue -> Stores notification tasks for workers, аllows you to withstand 
                       load burst.

    * Workers -> They take notifications from the queue and send them through channels: 
                    1. In-app - this is a "bell" on a website or in an app. They appear 
                       only when the user opens the service.
                    2. Push - these are pop-up messages on the smartphone screen.
                    3. Email - send email letters

    * Cache -> Stores the user's latest notifications for quick display.

    * Database -> Stores all in-app notifications. Scalable via sharding by userId.



3. API Design
    
    * Create Notification (calls another service)
        API -> POST /notifications
        Request -> {
                        "userId": "123",
                        "type": "new_comment",
                        "targetId": "post_456", # for Avoid sending duplicate
                        "content": "Your post got a new comment"
                    }
        Response -> {
                        "status": "accepted",
                        "notificationId": "abc123"
                    }

    * Get Notifications (calls client)
        API -> GET /notifications/{userId}
        Response -> {
                        "userId": "123",
                        "notifications": [
                            {
                                "id": "abc123",
                                "type": "new_comment",
                                "content": "Your post got a new comment",
                                "read": false,
                                "createdAt": "2026-04-03T12:00:00Z"
                            }
                        ]
                    }

    * Mark as Read
        API -> POST /notifications/{notificationId}/read
        Response -> {
                        "status": "success"
                    }

    * Everything works asynchronously



4. Data Model

    * Notifications

        * The system stores in-app notifications in a NoSQL database (e.g., MongoDB 
          or Cassandra) to support high scalability and large volumes of data.
        
        * Fields
          Field	           Type	      Description
          notificationId   string	  Unique identifier for the notification
          userId	       string	  ID of the user receiving the notification
          type	           string	  Type of notification (e.g., new_comment, order_shipped)
          targetId	       string	  ID of the related entity (e.g., post ID, order ID)
          content	       string	  Notification message
          channels	       array	  Delivery channels (in-app, push, email)
          read	           boolean	  Indicates if the notification has been read
          createdAt	       datetime	  Timestamp of creation

        * Indexes
          userId, createdAt DESC → used to efficiently fetch the latest notifications 
                                     for a user
          notificationId → used for fast lookup and updates (e.g., mark as read)
    
    * User Preferences

        * Stores user-specific notification settings.

        * Fields
          Field	        Type	   Description
          userId	    string	   Unique user ID
          inAppEnabled	boolean	   Whether in-app notifications are enabled
          pushEnabled	boolean	   Whether push notifications are enabled
          emailEnabled	boolean	   Whether email notifications are enabled



5. Scaling Strategy

    * The notification system is designed to handle millions of users and notifications 
      per day. The key idea is to make each component stateless and horizontally 
      scalable, and to use sharding and queues to handle spikes in traffic.

    * Event Producers -> When an event occurs (new comment, order sent, etc.), 
                         they send an event to the Notification Service.
    
    * Notification Service -> Stateless service that: 
                                Checks user preferences, rate limiting (do not spam), 
                                avoiding duplicates, prepares a message, decides which channels to send through, puts a task into the message queue.
                                Can scale horizontally.

    * Queue (Kafka / RabbitMQ) -> Decouples Notification Service from Workers
                                  Buffers notifications during traffic spikes
                                  Handles high throughput, ensuring notifications are not lost

    * Workers -> Process messages from the queue asynchronously
                 Can scale independently based on load for each type of notification
                 Delays in the email channel do not affect the delivery speed of push notifications.

    * Database -> NoSQL database(Cassandra, MongoDB) for storing notifications
                  Sharded by userId to distribute data evenly across nodes
                  Index on (userId, createdAt DESC) for fast retrieval
                  Horizontal scaling allows the system to handle millions of notifications

    * Cache (Redis) -> Stores:
                        Recent notifications for faster reads
                        Rate limiting counters
                        Deduplication keys
                        Helps reduce load on the database

    * Sharding Approach -> Sharding key: "userId"
                           Notifications of the same user are stored together → fast retrieval
                           Load is distributed evenly across nodes
                           Can be extended to multiple clusters as the system grows

    * Summary -> The system scales horizontally at every layer (Event Produsers, 
                 Notification Service, Workers, Database). Sharding by "userId" ensures even distribution of data. Queues decouple services and handle traffic spikes, while caching improves performance and reduces database load.



6. Reliability & Failures

    * The notification system is built to be reliable and fault-tolerant. It 
      ensures notifications are delivered even if something goes wrong.

    * Durable Queue: Notifications go into Kafka/RabbitMQ first, so nothing is lost 
      if the service crashes.

    * Retries: Failed deliveries (push/email) are retried with exponential 
      backoff. Persistent failures go to a dead-letter queue.

    * Debuplication: Same notification won’t be sent twice. Checked using (userId, 
      type, targetId) keys.

    * Rate Limiting: Limits the number of notifications per user to prevent spam. 
      Stored in Redis for fast checks.

    * Eventual Consistency: Notifications may arrive slightly delayed, but system 
      stays available.

    * Monitoring: Track queue length, delivery errors, and worker failures to fix 
      issues quickly.

    * Summary: Notifications are safe, retries happen automatically, duplicates 
               are avoided, and the system keeps running even under failures.



7. Tradeoffs

    * Push vs Pull

        Push (FCM/APNS) - instant notifications, but the device may be offline so notification may be lost or delayed.

        Pull (in-app) - reliable, the user will receive notifications even when offline, but only when they open the app

        Tradeoff: Push - low latency, Pull - high reliability.

    * Consistency vs Latency

        Delivering notifications synchronously ensures strong consistency (the user sees the notification immediately), but slows down the service.

        Eventual consistency (via queue and asynchronous processing) → high performance and scalability, but notifications may arrive with a slight delay.

        Tradeoff: Accept a small delay for better scalability and fault tolerance.

    * Synchronous vs Asynchronous

        Synchronous: the service waits for delivery, blocks the process and scales poorly.

        Asynchronous: the service puts the task into a queue → fast, scalable, and allows retries on failure.

        Tradeoff: Asynchronous processing is better for millions of notifications per day, even if delivery is slightly delayed.