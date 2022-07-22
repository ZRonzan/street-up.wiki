# Redux frontend state shape

Below is the redux state shape for this application:

```js
store = {
    session: {
        user: {}
    },
    events: {
        eventId: {
            eventData,
            groupId: "groupType string", //this is groupId in the db schema image
            venue: {
                venueData
            }
        optionalOrderedList: []
        },
    attendees: {
        attendeeId: {
            attendeeData,
            user: {userData},
            event: {eventData}
        },
        optionalOrderedList: []
        },
    groups: {
        normalizedGroupData,
        users: {normalizedUserData},
        events: {normalizedEventData},
        optionalOrderedList: []
        },
    members: {
        memberId: {
            memberData,
            user: {userData},
            group: {groupData}
        },
        optionalOrderedList: []
        },
}
```