## Day 04 - Http, Components and Directives
### Projects:
|     |     |
| --- | --- |
| [common-server](https://github.com/kobi2294/Course-2107-Public/tree/main/Day%2004/common-server) | Fake local Http restful server |
| [fun-with-http](https://github.com/kobi2294/Course-2107-Public/tree/main/Day%2004/fun-with-http) | Deep Dive into Http module | 
| [fun-with-components](https://github.com/kobi2294/Course-2107-Public/tree/main/Day%2004/fun-with-components) | Advanced Features in Components |

### Advanced HTTP 
* We were introduced to `json-server`, a javascript utiity that serves a json file using restful API and allows us to mock true restful server
    - We saw how to define the data as a json file
    - We saw how to run sophisticated queries against a specific collection, using `_start`, `_limit` and `[x]=value` to limit the query
* We created a service that exposes the data coming from the server using `HttpModule`
* We saw that the observable that we receive is **cold**, so no request was actually sent to the server until we subscribed to the observable
* We also saw that if we display the information twice, using 2 `async pipes`, we actually subscribe twice, therefore we run the network request twice
* We understood that we need to create some sort of caching mechanism and saw several ideas
    - Using `toPromise` we convert the cold observable intro a hot promise. The request is performed immidetly regardless of if we subscribe to it or not. But the result is shared amongst all subscribers
    - We saw that we can "warm" the observable while still keeping it lazy, using the `shareReplay(1)` operator, that places a `ReplaySubject` as proxy to the cold observable, effectively making it hot
    - We saw that we can also use `publishReplay(1), refcount()` together in order to create a subject the is kept connected to the source, but disconnects from it when there are no subscribers. Effectively creating an observable that is hot as long as there are subscribers, but turns cold when all subscribers unsubscribe.
* We understood that the caching mechanisms are only good when the data is **constant**. But when the data can change, we need a way to force refresh.
* We implemented a cachable, refreshable observable by mixing a behavior subject of parameters, with `shareReplay` so that as long as we did not send the `next` value to the behavior subject, the data is cached, but when we send the `next`, the data is refreshed.

### Asking for the full response
* We saw that by default, `http get` returns only the body of the response
* We saw that we can send the option: `observer: 'response'` to get the entire `HttpResponse`, not just the body
* We saw how to extract header values from the response.
* We have modified the service to not only return the current result of the query, but also tell us how many more results are there, using the header

### HTTP Interceptors
* We saw how to create an interceptor - a service that implements the `HttpInterceptor` interface
* We saw how to place in the in the http pipeline, by providing them using dependency injection, with the `HTTP_INTERCEPTORS` injection token
* We saw how to create a side effect **before** the request is executed
* We saw how to manipulate the request and send a modified request to the next handler in the queue
* We saw that the next handler returns an observable of `HttpEvent`
* We saw how to add a side effect **after** the request is done using the `tap` operator on the observable
* We saw how to get data from an asynchronous service and combine it into the request using `swithcMap` operator

### Components in Angular
* We refreshed our memory about how to write a component and use `@Input` and `@Output`
* We also saw that we can use `@Input` with property getters and setters instead of plain fields which allows us to respond to input changes
* We saw another way to respond to input changes, using the `OnChanges` lifecycle hook

### Content Projection
* We saw how to use `<ng-content>` in order to project content into the component template
* We saw that the content is created and initialized even if it is not projected at all
* We saw that even if the content is projected more than once, it will never be duplicated. Instead each <ng-content> may select some parts of the content to project, but each part of the content will mostly be projected once.
* We saw how to use `<ng-content select>` in order to divide different parts of the content between different content projectors
* We saw how to inject the content into the component **typescript** by using the `ContentChild` and `ContentChildren` decorators

### Directives
* We saw how to create element directives
* We saw how to modify the host element using the `ElementRef` and understood why it is not recommended
* We saw how to use the `Renderer2` object instead, and understoof that it is a better way, but not the best
* We saw how to use `@HostBinding` and `@HostListener` to create binding between the host properties and events, and the directive
* We saw that directives can have `@Input` and `@Output` just like components do
* We saw that we can create an input with the same name as the directive to simplify the syntax of the input
* We saw that directives and components can be injected into each other to create compond components
    - Parent can have access to its child components and directives using `@ContentChildren` and `@ContentChild`
    - Children may have access to their parent component using simple dependency injection
* We saw that components and directive selectors may select almost any CSS rule, not just elements and attributes

### Containers and Templates
* We saw how to use `<ng-container>` in order to create a container element that will not appear in the final DOM
* We saw that we can still place directives on the container
* We saw how to define a reusable piece of `html` using `<ng-template>`
* We saw how to define local varibles that can be bound to inside the template using the let-* attributes
* We saw how to use the template inside an `<ng-container>` using the `*ngTemplateOutlet` directive
* We saw how to supply the data to be bound to using the `context` and `$implicit` keywords, although we did not quite understand the syntax fully (to be concluded)
* Finally, we saw how comnponents may receive templates as input, and use them in their own templates. This allows us to create much more customizable components.