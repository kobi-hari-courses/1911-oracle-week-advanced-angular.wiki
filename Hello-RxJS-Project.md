# Hello RxJS App
In this project we will demonstrate the following:
- Observables
    - Creating Observers by implementing the interface
    - Creating observables using `RxJS` operator: `interval` for example
    - Subscribing an observer to an observable
    - Creating an obserable using the constructor
    - Demonstrating the 'lazy' - ness of Observables
    - Unsubscribing from an observable
- Subjects
    - Creating a Subject
    - Creating a Behavior Subject
    - Using behavior subject to implement statefull services
    - The difference between using `Subject` and `BehaviorSubject`
- Operators
    - Using the `map` operator
    - Using the `switchMap` operator
    - Other operators

## Commits
### Application Setup
| # | Link | Description |
|---|---|---|
| 1 | [Initial App](https://github.com/kobi2294/OracleWeek2019/commit/78607a9f161c21e1943b7589915ab4b2216f22e9) | Created the app using `ng new hello-rxjs` |
| 2 | [Prepare Playground](https://github.com/kobi2294/OracleWeek2019/commit/bca350e8028de3efe53bc0f7e307daeee50d5f8c) | Empty the app component, and prepare it to run an algorithm on the console |

### Fun with Observables
| # | Link | Description |
|---|---|---|
| 3 | [Creating Observers](https://github.com/kobi2294/OracleWeek2019/commit/3511e9e78360ea03bf5b661f37be707b0e3c1048) | Created a helper function that instantiates an observer with specific id |
| 4 | [Creating Observable](https://github.com/kobi2294/OracleWeek2019/commit/63692ef2171f711cb1dd068aad5da88e29c8659b) | Created observable and subscribed observer |
| 5 | [Offset Observers](https://github.com/kobi2294/OracleWeek2019/commit/750877d70fb1c6eb3ef251f5ddf8430b0aa48d36) | Created additional observer that subscribes later, showing they have different streams |



