## CRC Cards

| User  |  |
| ------------- | ------------- |
| Responsibility(s)      |  <p> Represents a user </p> <p> Is extended by other classes </p> |
| Collaborator(s) |  <p> Attendee </p> <p> Organizer </p> <p> Administrator </p> <p> Event </p> |

| Organizer |  |
| ------------- | ------------- |
| Responsibility(s)      |  Hosts/shares events |
| Collaborator(s) |  <p> Attendee </p> <p> User </p> <p> Administrator </p> <p> Event </p> |

| Administrator |  |
| ------------- | ------------- |
| Responsibility(s)      |  <p> ability to view and delete events, profiles, and images </p> |
| Collaborator(s) |  <p> Attendee </p> <p> User </p> <p> Organizer </p> <p> Event </p> |

| Attendee |  |
| ------------- | ------------- |
| Responsibility(s)      |  <p> check in to/register for upcoming events </p> |
| Collaborator(s) |  <p> Administrator </p> <p> User </p> <p> Organizer </p> <p> Event </p> |

| Event |  |
| ------------- | ------------- |
| Responsibility(s)      | <p> Contains associated QR Code, details and photos of an event </p> |
| Collaborator(s) |  <p> MainActivity </p> |

| MainActivity |  |
| ------------- | ------------- |
| Responsibility(s)      | <p> Performs the various functions of the app </p> |
| Collaborator(s) |  <p> MainActivity </p> |

| QR Code |  |
| ------------- | ------------- |
| Responsibility(s)      | <p> Contains and handles information and processes regarding a QR Code </p> |
| Collaborator(s) |  <p> MainActivity </p> <p> Event </p> |

| Notifications |  |
| ------------- | ------------- |
| Responsibility(s)      | <p> Handles different types of notifications, and the actions surrounding them </p> |
| Collaborator(s) |  <p> MainActivity </p> <p> User </p> |

| Geolocation / Map |  |
| ------------- | ------------- |
| Responsibility(s)      | <p> Handles information and processes regarding the geolocation map </p> |
| Collaborator(s) |  <p> MainActivity </p> <p> Event </p> |