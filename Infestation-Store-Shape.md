```JavaScript
store = {
  session: {},
  groups: {
    allGroups: {
      [groupId]: {
        groupData,
      },
    },
    singleGroup: {
      groupData,
      GroupImages: [imagesData],
      Organizer: {
        organizerData,
      },
      Venues: [venuesData],
      Members: {membersData}, // Only appears after clicking "View Members" on the '/groups/:groupId' page
    },
  },
  events: {
    allEvents: {
      [eventId]: {
        eventData,
        Group: {
          groupData,
        },
        Venue: {
          venueData,
        },
      },
    },
    // This slice has more details than allEvents
    singleEvent: {
      eventData,
      Group: {
        groupData,
      },
      //This slice is more detailed than in allEvents
      Venue: {
        venueData,
      },
      EventImages: [imagesData],
      Attendees: {attendeeData}, // Appears after clicking "View Attendees" on the '/events/:eventId' page
    },
  },
};
```