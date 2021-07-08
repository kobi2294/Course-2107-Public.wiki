## Day 03 - Services, Dependency Injection and RxJS
### Projects:
|     |     |
| --- | --- |
| [fun-with-di](https://github.com/kobi2294/Course-2107-Public/tree/main/Day%2001/fun-with-di) | Angular Dependency Injection in depth | 
| [fun-with-routing](https://github.com/kobi2294/Course-2107-Public/tree/main/Day%2001/fun-with-routing) | Advanceed routing scenraios |

### Introduction to Dependency Injection 
* We talked about the motivation to use a dependency injection infrastructure
* We saw how to create a service - an object encapsulating a bit of logic and perhaps data
* We defined the terms:
    * **Consumer** - The object that requires the injection
    * **Injection request/Token** - A token identifying what the consumer requests
    * **Injector** - An object responsible for resolving (providing, injecting) the injection request
    * **Provider** - The algorithm, or logic, used to create the injected object or value
* We saw how to define injecter and provider using the `providers` property of a Module, or Component
* We understood the effect of defining a component as injector, and how to use the DOM hierarchy as injector hierarchy
* We saw how to define a service as Injectable so it can also consume dependencies
* We understood the difference between using the `providedIn` property in the `@Injectable` decorator and using the `providers` property in the `@NgModule` decorator. Specifically we saw that the first method allows **Tree shaking**
* We saw how to use the various possible providers:
    * **Class provider**: by specifying the class of object that needs to be created
    * **Existing provider**: by specifying an alternative token to use instead of the requested one
    * **Value provider**: by specifying the final value to be provided - especially useful with custom injection tokens
    * **Factory provider**: by specifying a factory method, possibly with additional dependencies
* We saw the effect of the `multi` attribute, that specifies that a token has many providers, and the consumer actually receives a collection of values
* We saw how to define our own `InjectionToken` and inject a value
* We saw how Angular uses the `Dependency Injection` mechanism to support additional scenarios: 
    * Passing configuration constants to subtrees
    * Asynchronous initialization of services
    

### Modules in Angular
* We understood that angular provides us with 2 main features:
    * Extensions of the `HTML` language, using components, directives and pipes (A.K.A UI extensions)
    * A distributed Dependency Injection mechanism
* We understood that there are 2 types of modules that we encounter when we work in angular
    * Typescript (NodeJS) modules - basically any typescript file that contains the keyword `export` at least once
    * Angular modules - any class that carries the `@NgModule` decorator

