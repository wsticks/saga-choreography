# saga-choreography

Saga Choreography — Simple, Sharp Explanation

Saga Choreography is a distributed transaction pattern where each microservice performs its own local transaction and then publishes an event to trigger the next step. There is no central coordinator; instead, services “dance” together by reacting to each other’s events. If a failure happens at any step, compensating events are triggered to undo previous successful actions.
