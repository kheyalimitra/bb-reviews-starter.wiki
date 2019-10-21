### 1. Overview
This feature is implemented by Team 2 Endurance and is based on this [Cloud Native Bootcamp challenge](https://github.wdf.sap.corp/cloud-native-bootcamp/info/blob/master/challenges/decouple-services.md):

> When services are tightly coupled, one service cannot complete most of its work without calling other services, mostly through synchronous calls. There are several issues with this:

> * the services cannot scale individually: at some point, the "reviews" service becomes a bottleneck when we scale up the "ads" service
> * you cannot deploy individually: when the "reviews" service is not available, the "ads" service won't work
> * downstream calls are expensive: when the "reviews" service is slow, or when the "ads" service needs to do multiple calls to other services synchronously, it will impact the response time of the "ads" service

### 2. Solution
Decouple the ["ads"](https://github.wdf.sap.corp/cloud-native-bootcamp/bulletinboard-ads) and ["reviews"](https://github.wdf.sap.corp/cloud-native-bootcamp/bulletinboard-reviews) services using asynchronous messaging via [AMQP](https://www.amqp.org/).

### 3. Implementation Details
* The "ads" service has access to a new table called "avgRating", which stores the average rating for each reviewee.

* Whenever reviews are created/updated/deleted, the "reviews" service publishes messages to a message queue. 

* The "ads" service listens to messages from that queue and updates the "avgRating" table accordingly.

* A [RabbitMQ](https://www.rabbitmq.com/) server acts as a message broker between the two services, which enables the message exchange.

* The "ads" service always tries to retrieve the average rating for a given user from the "avgRating" table. If that fails, the "reviews" REST API is still called (`/api/v1/averageRatings/{reviewee e-mail}`) and the "avgRating" table is updated accordingly.

### 4. Next Steps
* Deploy the "ads" and "reviews" services to Cloud Foundry and bind them to a RabbitMQ service instance (we only developed locally so far).

* Replace the REST API call fallback with another AMQP message exchange, making the relationship between the services bi-directional.

* Cache the average rating in "ads" instead of storing it into a database table, which would improve performance.







