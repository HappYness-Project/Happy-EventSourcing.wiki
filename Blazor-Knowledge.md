# Blazor elements

Picture from microsoft(https://learn.microsoft.com/en-us/aspnet/core/blazor/components/lifecycle?view=aspnetcore-7.0)
![image](https://user-images.githubusercontent.com/22693265/201564644-2a667381-06cf-4b06-91b5-31dba721c4e8.png)



## Components
- Balzor allows user to pass context from a parent component to a child using Parameter attributes.
- A component in blazor can use as either a standalone component, or an entire page with its own route.
### How to update parent component from the child component?
A component can only change its own state, so if a child wants to update a parent, the parent passes a delegate to the child that the child calls to update the parents state. For this case, using `Action` or `Func` could be used or you can choose to use `Eventcallback`.
`EventCallback` are suitable in which we have nested components and we need a child component to trigger a parent components method upon a certain event. 

2. Cascading values
Use `CascadingParameter` when you want to pass the value to all children.
Parent can sen messages to all descends with `CascadingParameter`


3. State Container




## RenderFragment


## OnParametersSet
The way of setting the parameter when the component gets the parameter from its parent component.

https://www.youtube.com/watch?v=HVPVgy8QaFg


## Blazor - render tree construction.
Blazor render trees manually with [RenderTreeBuilder]


## State Management
- The ability to access the same data in different components
- Let our components know the state has been changed. 

### Cascading State Parameter.



## Good ref
* https://github.com/patrickgod/BlazorEcommerce
* http://www.binaryintellect.net/articles/c5feae9d-0dcc-419a-a4c8-1cd93379ab8a.aspx
* https://www.daveabrock.com/2021/04/08/blazor-dynamic-component/
* https://blazor-university.com/templating-components-with-renderfragements/
* https://www.c-sharpcorner.com/article/renderfragment-in-blazor/
* https://github.com/Blazored
* 


### Study this please!


* https://www.youtube.com/watch?v=kg6JBEFu_kc
* https://www.hwca.com/opinion/how-can-startup-founders-build-their-network-and-get-support/
* https://stackoverflow.com/questions/69558006/how-can-i-trigger-refresh-my-main-razor-page-from-all-of-its-sub-components-wit

