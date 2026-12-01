# Architecture and Components of SecureTask

> In this document, we can see the structure of the app along with its principal components, functionalities and assets that need the most attention for security purposes. Furthermore, the app's architecture is well documented, covering everything from the frontend to the logs.

## Architecture

* Frontend: Web Interface
* Backend: API REST
* Authentication: Sessions.
* Admin Panel: Management of users.
* Storage: Fictional database.
* Logs: register of security events.

## Components and Assets

**Components and Functionalities:**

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

## Trust Boundaries and Environments

### Trust Boundary 1: Public Environment

The point where untrusted external traffic, users, or data from a public network or open space cross into a system or internal environment with higher trust and privileges.

For this case it separates the users and administratos account from the **Frontend**.

Users access SecureTask through a public-facing web interface. The requests originates outside the application's trusted environment, so incoming data must be treated as untrusted and validated.

### Trust Boundary 2: Application Environment

Is the dividing point where data, identity, or execution privilege changes trust levels between components or zones.

**SecureTask** separates the **Frontend** from the **Backend REST API** and represents the application's internal processing environment.

The **Backend** is the one in charge of handling the authentication, session validation, application logic, and security events. The requests received from the **Frontend** must undergo server-side validation and authorization checks. The frontend is the one that cannot be trusted to enforce security controls.

### Trust Boundary 3: Data Environment

This environment is where data, identities, or execution contexts cross between components or zone with different trust levels or security requirements.

The application **database** stores data and session-related information. Access is restricted to authorized backend operations, with appropiate authentication and access control. The users cannot access the **database** directly.

### External Environment

Also, **SecureTask** communicates with an external notification service, outside the application's trust boundaries.

The information crossing this integration boundary requires additional and appropiate protection, authentication and validation.
