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
      // BONUS FEATURES
      Attendees: [attendeeData],
    },
  },
};
```