# Architecture and Components of SecureTask

> In this document, we can see the structure of the app alog with its principal components, functionalities and assets that need the most attention for security purposes. Furthermore, the app's architecture is well documented, covering everything from the frontend to the logs.

## Architecture

* Frontend: Web Interface
* Backend: API REST
* Authentication: Sessions.
* Admin Panel: Management of users.
* Storage: Fictional database.
* Logs: register of security events.

## Components And Assets

**Components and Functionalities**:

| Components        |  Functionalities                           |
| :---------:       | :---------------:                          |
| User              | Register and log in of session             |
| Session           | Maintained the user authenticated          |
| Admin             | Management of all the users                |
| API               | Process requests                           |
| Database          | Store Users and tasks                      |
| Logging           | Register security events                   |

**Assets that we want to protect:**

* Credentials of the user
* User data
* Financial Data
* Business/Intelectual Data
* Server logic
* API availability
* Identifiers of sessions
