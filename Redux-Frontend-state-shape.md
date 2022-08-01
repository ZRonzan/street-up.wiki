# Redux frontend state shape

Below is the redux state shape for this application:

```js
store = {
    session: {
        user: {
            id:
            firstName:
            lastname:
            email:
        }
    },
    groups: {
        groupsList: {},
        groupDetails: {
            id: ,
            organizerId: ,
            name: ,
            about: ,
            type: ,
            'private': ,
            city: ,
            state: ,
            createdAt: ,
            updatedAt: ,
            images: [],
            Organizer: {
                id: 1,
                firstName: 'Demo',
                lastName: 'User'
            },
            numMembers: 1
         },
         userGroups: {}
    },
    events: {
        eventsList: {},
        eventDetails: {
          id: ,
          venueId: ,
          groupId: ,
          name: '',
          description: '',
          type: ,
          capacity: ,
          price: ,
          startDate: ,
          endDate: ,
          Group: {
            id: ,
            name: ,
            'private': ,
            city: ,
            state: 
          },
          Venue: {
            id: ,
            address: ,
            city: ,
            state: ,
            lat: ,
            lng: 
          },
          previewImage: [
            {
              imageUrl: 
            }
          ],
          numAttending: 1
        },
        userEvents: {}
     }
}
```