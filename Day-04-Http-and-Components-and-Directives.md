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
