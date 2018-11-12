Below are some of the conventions and patterns used for developing Employer Recruit and the new QA website for approving/referring new vacancies. Across the Apprenticeship Service, front-end developers are shared across the different teams and so it helps to keep the front-end side of the web projects simple and ideally with as little server side C# code as possible.

## Client side HTML, CSS and Javascript
For the Employer Recruit website we use JS sparingly although we are allowed to use it for progressive enhancements. Any JS functions declared should be placed in the application.js file and initial calls such as an IIFE should be placed near the bottom of the <body> element on the page it is being consumed on wrapped inside a footerJS razor view section. 



There should be no use of style attributes on any HTML elements, instead css classes should be defined and used.



## Views and ViewModels
Each Razor view is tied to a ViewModel and partial views can be tied to it's own ViewModel as well where applicable. We have tried to use partial views only where a certain snippet of generated HTML is to be reused and this is because views are cheap and we do not want them to become too fragmented.

To avoid having excessive if statements in the razor view, it is recommended to make use of the asp-condition tag helper which can inspect a boolean property on the ViewModel to determine if the attributed HTML element should be rendered.

Currently, the most complex looking and decorated ViewModel within Employer Recruit Web is VacancyPreviewViewModel and its parent class DisplayVacancyViewModel, In those classes, quite a few boolean properties have been declared and this might seem redundant if some of those properties are not being used in the view but they help in understanding any logic used to determine deduced properties to use for display in the view. These boolean properties should have a prefix of Is/Has/Can to keep it clear.

Copy should be kept as close to the view, ideally in the view or partial views as much as possible. There will be times where the copy might be formatted and generated within a ViewModel property and that is preferable to setting content from an orchestrator unless it is validation/error messages. This is so that front-end developers do not have to hunt through controllers and orchestrators to change copy.

## Controller and Orchestrators
Writing unit tests around controller actions can become complex if needing to mock the HttpContext, Request or UrlHelper which is why we have kept the controller actions as thin as possible and offloading the bulk of work calling services etc. in the orchestrator classes. Doing this also keeps the dependencies injected into Controller classes low and manageable. Typically each Controller has one Orchestrator associated with it however this is not a hard limit and a Controller should be able to call more than one Orchestrator implementation if necessary.

Logic in the Controller classes should be kept to a minimum. The main reasons why there would exist logic in the Controller that is not deferred to an Orchestrator is if there is a requirement on using UrlHelper (which could be passed as a function to the Orchestrator), performing a redirect based on a condition or dealing with the request object for cookies, query-string etc.

Orchestrators are used for calling services/validating through the Vacancy Client interface and responsible for calling any necessary mapping of data into ViewModels. Anything to do with text sentence content should be kept out of the orchestrator unless it is validation/exception messages.



## Commands & Events
Command handers should be able to throw exceptions as a way to reject an action making changes to the domain. 
Command handlers should behave like a void method with empty return; statements to break execution only when the action doesn't need to complete.
Jobs should send commands through the VacancyClient to initiate changes to be performed on the domain.


### Naming


#### Command handlers
- Command handlers should be suffixed with 'CommandHandler'
- Command names should take the form of verb + noun, eg. SubmitVacancy and reflect the triggering action (usually a user interaction)
- Command handlers should append "CommandHandler" to the command name they are handling, eg. SubmitVacancyCommandHandler



#### Event handlers
- Event handlers should be suffixed with 'EventHandler'
- Where possible event handlers should reside in the application layer (rather than the infrastructure layer)
- Infrastructure event handlers should only be necessary where the handler is directly interacting with an infrastructure component, eg. the query store
- Different event handlers may reside in both layers and subscribe to the same events
- Events that are handled in-proc may then add a message to the event store if the event also needs to be handled out of process
- Separate event handlers should be used to call different actions for the same source event unless there is a linear dependency between those actions - in which case both actions should be called from a single event handler
- Event names should take the form noun + past tense verb, eg. VacancySubmitted and reflect what has changed in the state of the domain
- Event handlers that handle single events should append "EventHandler" to the event name they are handling, eg. VacancyClosedEventHandler
- Event handlers that handle multiple events in the same way should be named to reflect what happens, eg. UpdateQaDashboardOnReview



#### Out of process Event handlers
- Out of process domain event handlers (jobs) should be suffixed with Processor this is to help differentiate between eventhandlers that are executed with the help of MediatR or not. e.g. DraftVacancyUpdatedEventProcessor

### Raising of events
Events should only be raised from CommandHandlers or EventHandlers. This is so command handlers know the effects caused by the command succeeding being handled and becoming traceable.

- Example of a service class raising events unknown to command handler - VacancyService containing a private CloseVacancy method that raises the VacancyClosedEvent
- Example of a command handler handling two different types of command - ApplicationReviewCommandHandler

### Handling events from external systems (candidate user actions performed on FAA)
Should these actions trigger a command in V2? – Example is the candidate withdrawing an application which raises an ApplicationWithdrawnEvent that V2 picks up from a queue to perform a WithdrawApplicationCommand which itself raises an ApplicationReviewWithdrawnEvent for the purpose of updating the employer dashboard.
