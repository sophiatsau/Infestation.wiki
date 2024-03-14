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
      Members: [membersData],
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
    // In this slice we have much more info about the event than in the allEvents slice.
    singleEvent: {
      eventData,
      Group: {
        groupData,
      },
      //Venue here has more information than venue did in the all events slice.
      Venue: {
        venueData,
      },
      EventImages: [imagesData],
      // BONUS FEATURES
      Attendees: [attendeeData],
    },
  },
};
```