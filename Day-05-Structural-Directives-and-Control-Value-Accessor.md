## Day 05 - Services, Structural Directives and Control Value Accessor
### Projects:
|     |     |
| --- | --- |
| [fun-with-directives](https://github.com/kobi2294/Course-2107-Public/tree/main/Day%2005/fun-with-directives) | DOM manipulation in angular inside directives | 
| [fun-with-templates](https://github.com/kobi2294/Course-2107-Public/tree/main/Day%2005/fun-with-templates) | Advanced angular templates and structural directives |
| [fun-with-form-controls](https://github.com/kobi2294/Course-2107-Public/tree/main/Day%2005/fun-with-form-controls) | Custom control value accessor |

### DOM Manipulation in Angular
* We reminded that direct DOM manipulation in angular is discouraged. Instead we should use the following tools to perform low level manipulations:
    - `Renderer` - In order to perform element manipulations such as setting attributes, properties, styles and classes
    - `ViewContainerRef` - In order to perform structural modifications to the DOM
* We understood that angular works with 2 versions of the visual tree
    - The "View Hierarchy" where angular maintains a tree of views (We will define what a view is, in a minute)
    - The actual DOM (which we should not assume anything about becuase it depends on specific platform)
* We understood the definition of a view: 
    - A minimal set of elements created and destroyed together. 
* We saw that there are 2 types of views:
    - **Embedded View** - Created from a template
    - **Host View** - Created from a component
* Angular uses a set of objects in the "view world":
    - `ElementRef` a wrapper around a single DOM node.
    - `TemplateRef` a wrapper around an angular template
    - `ViewRef` a base class that represents a complete view: an atomic set of elements that are created and destroyed together.
    - `EmbeddedViewRef` a subclass of `ViewRef` that represents a view that was created out of a template
    - `ComponentRef` represents an instance of component and contains a `ViewRef` for the hosted view
* We learned about the `ViewContainerRef`
    - There is one per element
    - Knows how to inject views after that element
    - Maintains a collection of `ViewRef` objects and allows to add, remove, move them.
* We saw how to create the two types of views programatically
    - `TemplateRef.createEmbeddedView` creates an embedded view from a template, receives an object that will be used as data context inside the template
    - `ComponentFactory.create` creates a `ComponentRef` with a `HostViewRef`. Receives an injector and passes it on to the component.
* We also saw that the `ViewContainerRef` provides shortcuts that both create a view and insert it into the collection.
* We saw how to use `*ngTemplateOutlet` directive in order to create an `EmbeddedView` declaratively.
* We saw how to use `*ngComponentOutlet` directive in order to create an `Host View` declaratively.


### Templates and Structural Directives
* We understood a little more about the context that is used in templates
    - The context may include any properties
    - Templates may define local variables that will store a single context property value
    - The tempaltes may define local variable without explicitly directing it to a property, in which case it will hold the value of a property called `$inplicit`
* We understood that the `*` syntax is just a syntactic sugar for using templates
    - Angular places the element and its content inside `<ng-template>` wrapper and places the directive on the template.
    - Angular uses the **Microsyntax** rules in order to define template variables, and inject values into directive inputs
* We have created our own implementation of `ngIf`
* We then created a more sophisticated structural directive that repeats the template several times, and sends different context objects to each embedded view
    - We held a list of created views with their contexts
    - We responded to changes in input by incrementaly adding or removing embedded views and modifying the context of exiting ones
* Finally we used structural diretives and the microsyntax to allow for easier creation of templates as parameters for compound components.
    - Specifically, we injected a template from the component content, using `@ContentChild`

### Custom Control Value Accessors
* We creates 2 components that edit a value
    - **Number Spinner** that allows to modify a numeric value by pressing + and -
    - **Color Picker** that allows to modify a color value by setting its RGB components using sub form
* We implemented the `ControlValueAccessor` interface 
    - `writeValue` method in order to allow the form control to set the value of the component
    - `registerOnChange` method in order to allow the form control to set a callback which we use to report that the value has changed
    - `registerOnTouched` method in order to allow the form control to set a callback to be called when the control first becomes **touched**
    - `setDisableState` optional method in order to allow the form control the enable and disable the component
* We set a provider for the `NG_VALUE_ACCESSOR` injection token in order to register the component as a value accessor
* We implemented the `Validator` interface 
    - `validate` method in order to perform fixed validation on the component - validation that is always performed regardless of the definition of the FormControl
* We set the provider for the `NG_VALIDATORS` injection token in order to register the component as a self validating form control
* We saw how to take advantage of the `FormGroup` object in order to easily implement the component as a sub control. 
    - Specifically we used the reactive nature of the FormGroup in order to push changes and touch modifications to the FormControl


