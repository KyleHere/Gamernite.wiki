### `/`

This page displays a feed of existing events

> - GET /

***

### `/login`
This page displays a login form with a login option, a demo login option, and access to sign-up for an account.

> - GET /login
> - POST /login

***

### `/signup`
This page displays a signup form.

> - GET /signup
> - POST /signup

***

### `/event/:id`

This page displays a specific event and all of it's details. The owner of the event has the ability to delete or update the event from this page. This page also allows users to bookmark the event and to buy tickets for the event.

> - GET /event/:id
> - POST/event/:id
> - PUT/event/:id
> - DELETE /event/:id

***

### `/event/new`

This page allows logged-in users to create a new event. Upon creation, the user is redirected to the homepage - post displayed chronologically. 

> - POST /event/new

***

### `/tickets`

This page will display all of a current user's tickets. The user will be able to view the event from the ticket and be able to request a refund for the ticket from this page.

> - GET /tickets
> - DELETE /tickets


### `/bookmarks`

This page will display all of the current user's bookmarked events. From this page the user can navigate to each bookmarked event, or choose to remove the bookmarked event.

> - GET /bookmarks
> - DELETE /bookmarks