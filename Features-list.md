#Features List

Below is a list of features included within this application:

## User Authentication

- New users can create an account with a first name, last name, email and password. Any invalid forms of data will be communicated to the user as validation errors.
- A demo user button on the main splash page is provided, which logs in with a preloaded demo user.
- Existing users can log in with their account and start creating and editing their own groups and events, as well as view all groups and events within the app.
- only logged in users can create their own groups, edit groups and events that they have created, and delete groups/events that they have created.
- Users can logout using the dropdown on their profile icon, or using the link in the footer when logged in. this will redirect them to the home splash page.

## Groups

- street-Up is intended for the creation of groups mainly focused around the organization of urban centric activities and allowing people with the same interests to gather and celebrate what they love.
- On the splash page, a user is able to browse all groups through the find groups link. This redirects to the groups page, showing all groups currently created on the platform.
- The user can click each card to view more details about the group. This includes the ability to edit the group details if the current user is logged in and is the group organizer.
- Editing the group will also provide feedback on any validation errors in the edited data.
- Organizers of the groups can also delete their groups on the group details page. this button will only be visible to owners of the group. Deleting a group will also delete all associated events for that group.
- The group details page will also allow users to view the events created for the group. clicking the events tab will show event cards for this group. clicking these cards will redirect users to the events details page for the event. the event tab will also provide an event creation button that the owner of a group can use to create events.

## Events

- On the splash page, a user is able to browse all events through the find events link. This redirects to the events page, showing all events currently created on the platform.
- Users can also create events through the group detail page of any group that the logged in user has created. This button will be visible on the events tab on the group details page.
- The user can click each card to view more details about the event. This includes the ability to edit the event details if the current user is logged in and is the organizer of the group that this event belongs to.
- Editing the event will also provide feedback on any validation errors in the edited data.
- Organizers of the group can also delete the event on the event details page. this button will only be visible to owners of the group.
- the event details page will also provide a group card, displaying the group that the event belongs to. clicking the group card will redirect the user to the group details page for this event.

## Future Focus: Join Groups and Events

- Future features will include the ability for logged in users to join groups and have their membership status displayed when viewing the group details page.
- the above feature will tie into the ability to join events as an attendee if the user is a member of the associated group. The user membership status will also be displayed on the event details page.

