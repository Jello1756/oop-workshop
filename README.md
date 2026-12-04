[README (1).md](https://github.com/user-attachments/files/35871087/README.1.md)
# oop-workshop

Console application for Sønderborg's library: a digital platform to manage and share a collection of digital media (e-books, movies, songs, video games, apps, podcasts and images).

**Team:** Martin Kolář (solo project)

**Course:** Object-Oriented Programming Workshop, SDU, November 2026

## 2 Requirements Addressing the Problem Statement

| ID | Requirement | Priority |
| :---- | :---- | :---- |
| **FR1** | The system shall manage seven media types: e-book, movie, song, video game, app, podcast and image. | Must have |
| **FR2** | The system shall store the specific information of each media type (for example author and ISBN for an e-book, or resolution and date taken for an image). | Must have |
| **FR3** | The system shall provide the actions specific to each media type: read, watch, play, listen, execute, display, complete and download. | Must have |
| **FR4** | The system shall allow users to borrow any media item. | Must have |
| **FR5** | The system shall allow only users who have borrowed an item to rate it. | Must have |
| **FR6** | The system shall support three user categories (Admin, Employee and Borrower), each with a name, age and social security number. | Must have |
| **FR7** | The system shall ask the user to identify their role on startup. | Must have |
| **FR8** | The system shall allow a Borrower to list items by type, select an item, preview its details and rate it. | Must have |
| **FR9** | The system shall allow an Employee to add and remove media items. | Must have |
| **FR10** | The system shall allow an Admin to do everything an Employee can, and additionally to view, create, update and delete Borrowers and Employees. | Must have |
| **FR11** | The system shall present the supported actions to every user category in a clear and structured way. | Must have |
| **FR12** | The system shall validate all user inputs and handle errors and invalid actions without crashing. | Must have |
| **FR13** | The system should allow a Borrower to sort a media list by title, genre, rating or duration. | Should have |
| **FR14** | The system should save and load media and user data from external files, so the state is reconstructed on startup. | Should have |
| **FR15** | The system could allow borrowers to return borrowed items, mark borrowed items as unavailable to others and show the return date. | Could have |
| **FR16** | The system could require users to log in with stored credentials. | Could have |
| **FR17** | The system could provide additional abilities for media items and users. | Could have |
| **FR18** | The system does not play, display or download real media files (actions are simulated by console messages). | Will not have |
| **FR19** | The system does not provide a graphical user interface. | Will not have |
| **NFR1** | The system shall be developed in C\#. | Must have |
| **NFR2** | The system shall operate in a console environment. | Must have |
| **NFR3** | The system shall follow a three-layer architecture: Presentation, Domain and Persistence. | Must have |
| **NFR4** | The system shall be extensible: new media types or user roles can be added without changing existing functionality. | Must have |
| **NFR5** | The system shall compile without warnings. | Must have |
| **NFR6** | The system shall guide the user with clear instructions in the console. | Must have |
| **NFR7** | The system should be covered by unit tests for its key classes. | Should have |
| **NFR8** | The system does not support multiple languages or multiple simultaneous users. | Will not have |

## 2.2 Noun & Verb selection

The **system** must **manage** and **share** a digital **collection** of **media**.

The **system** must **support** seven media types: **e-books**, **movies**, **songs**, **video games**, **apps**, **podcasts** and **images**.

Each **media item** must **have** its own **information**, such as **title**, **author**, **genre**, **publisher**, **duration** and **file size**.

**Users** must be able to **view**, **download**, **read**, **watch**, **play**, **listen to**, **execute**, **display** and **complete** media, depending on the media type.

**Users** must be able to **borrow** all media items, and only **users** who have **borrowed** an item may **rate** it.

The **system** must **support** three **user** categories: **Admin**, **Employee** and **Borrower**, each with a **name**, **age** and **social security number**.

On startup, the **program** must **ask** the **user** to **identify** their **role**.

A **Borrower** must be able to **list** items by type, **select** an item, **preview** its **details**, **rate** it and **perform** media-specific **actions**.

An **Employee** must be able to **add** and **remove** media items.

An **Admin** must **have** all the rights of an **Employee** and additionally **manage** **Borrowers** and **Employees**: **view**, **create**, **delete** and **update** their personal **information**.

The **console interface** must **guide** the user with clear **instructions** and **validate** all **inputs**.

The **design** must **allow** new media types or user roles to be **added** without disrupting existing functionality.

| Nouns | Verbs |
| :---- | :---- |
| System | Manage |
| Library | Share |
| Collection | Support |
| Media | Have |
| E-book | View |
| Movie | Download |
| Song | Read |
| Video game | Watch |
| App | Play |
| Podcast | Listen |
| Image | Execute |
| User | Display |
| Admin | Complete |
| Employee | Borrow |
| Borrower | Rate |
| Rating | Identify |
| Role | List |
| Name, age, social security number | Select |
| Console interface | Preview |
| Input | Add |
| Action | Remove |
| Details | Create |
|  | Update |
|  | Delete |
|  | Validate |
|  | Guide |

## 2.3 Noun & Verb analysis

Considering the highlighted verbs and nouns, we arrive at the following classes, which are defined in the CRC cards below and may be refined as the project develops.

The main class is **ConsoleUI**, started from `Program.cs`. It asks the user for their role, shows the menu of that role, forwards the chosen actions to the rest of the program and handles propagated errors. Together with **InputValidator** it forms the Presentation layer.

**Library** is the central class of the Domain layer. It stores all media items and all users, and it is the only way for the UI to add, remove, list and update them. This is the noun that appears in the system description and the verbs *add*, *remove*, *list*, *create*, *update* and *delete* belong to it.

**Media** is an abstract class, because all seven media types share the same core: an id, a title, a list of borrowers and a list of ratings. The seven concrete classes **EBook**, **Movie**, **Song**, **VideoGame**, **App**, **Podcast** and **Image** extend it and add only their own attributes.

The verbs *read*, *watch*, *play*, *listen*, *execute*, *display*, *complete*, *download* and *rate* describe abilities, not kinds of objects. They are therefore modelled as the interfaces **IReadable**, **IWatchable**, **IPlayable**, **IExecutable**, **IDisplayable**, **ICompletable**, **IDownloadable** and **IRatable**. A media class implements exactly the interfaces that fit it (a video game is playable, downloadable and completable), and a new ability can be added without changing existing media classes.

**User** is an abstract class holding the name, age and social security number shared by all roles. **Borrower** and **Employee** extend it, and **Admin** extends **Employee**, because an Admin has all the rights of an Employee and adds the management of users.

**Rating** is a small class that stores a score and the Borrower who gave it. It is created only when the Borrower has borrowed the item.

The non-functional requirements about C\# and the console environment decide the technology, and the requirement about extensibility is the reason why capabilities are interfaces and shared logic lives in abstract base classes instead of deep inheritance chains.

## 2.4 CRC Cards

| ConsoleUI |  |
| :---: | :---: |
| **Responsibilities** | **Collaborators** |
| Top-level console class. Asks for the user's role, shows the menu for that role, calls the Library and the media actions, prints results and handles propagated errors. | Library InputValidator User |

| InputValidator |  |
| :---: | :---: |
| **Responsibilities** | **Collaborators** |
| Reads input from the console and validates it (numbers in a range, non-empty text, menu choices). Rejects invalid input with a clear message. | ConsoleUI |

| Library |  |
| :---: | :---: |
| **Responsibilities** | **Collaborators** |
| Stores all media items and users. Adds, removes, updates, lists and filters them (for example by media type). | Media User |

| Media (abstract) |  |
| :---: | :---: |
| **Responsibilities** | **Collaborators** |
| Holds id and title. Keeps track of who borrowed the item, stores ratings, calculates the average rating and returns the details as text. | Rating Borrower |

| EBook |  |
| :---: | :---: |
| **Responsibilities** | **Collaborators** |
| Stores author, language, number of pages, year and ISBN. Can be read and downloaded. | Media IReadable IDownloadable |

| Movie |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Stores director, genres, release year, language and duration. Can be watched and downloaded. | Media IWatchable IDownloadable  |

| Song |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Stores composer, singer, genre, file type, duration and language. Can be played and downloaded. | Media IPlayable IDownloadable  |

| VideoGame |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Stores genre, publisher, release year and supported platforms. Can be played, downloaded and completed. | Media IPlayable IDownloadable ICompletable  |

| App |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Stores version, publisher, supported platforms and file size. Can be executed and downloaded. | Media IExecutable IDownloadable  |

| Podcast |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Stores release year, hosts, guests, episode number and language. Can be listened to, downloaded and completed. | Media IPlayable IDownloadable ICompletable  |

| Image |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Stores resolution, file format, file size and date taken. Can be displayed and downloaded. | Media IDisplayable IDownloadable  |

| Capability interfaces (IRatable, IDownloadable, IReadable, IWatchable, IPlayable, IExecutable, IDisplayable, ICompletable) |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Each interface promises exactly one ability, so the UI can offer an action only when the selected media item implements the matching interface. | Media classes ConsoleUI  |

| Rating |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Stores a score (1 to 5\) and the Borrower who gave it. | Borrower Media  |

| User (abstract) |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Holds name, age and social security number common to all roles. |  |

| Borrower |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Borrows media items, lists them by type, previews details, rates borrowed items and uses media-specific actions. | Library Media Rating  |

| Employee |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Adds and removes media items in the collection. | Library Media  |

| Admin |  |
| :---: | ----- |
| **Responsibilities** | **Collaborators** |
| Everything an Employee can do. Additionally views, creates, updates and deletes Borrowers and Employees. | Library User  |

## 2.5 UML class diagram

```
classDiagram
    direction TB

    class IRatable {
        <<interface>>
        +Rate(Borrower borrower, int score) void
    }
    class IDownloadable {
        <<interface>>
        +Download() string
    }
    class IReadable {
        <<interface>>
        +Read() string
    }
    class IWatchable {
        <<interface>>
        +Watch() string
    }
    class IPlayable {
        <<interface>>
        +Play() string
    }
    class IExecutable {
        <<interface>>
        +Execute() string
    }
    class IDisplayable {
        <<interface>>
        +Display() string
    }
    class ICompletable {
        <<interface>>
        +Complete() string
    }

    class Media {
        <<abstract>>
        +int Id
        +string Title
        +Borrow(Borrower borrower) void
        +HasBorrowed(Borrower borrower) bool
        +GetAverageRating() double
        +GetDetails() string
    }
    class EBook {
        +string Author
        +string Language
        +int Pages
        +int Year
        +string Isbn
    }
    class Movie {
        +string Director
        +List~string~ Genres
        +int ReleaseYear
        +string Language
        +int Duration
    }
    class Song {
        +string Composer
        +string Singer
        +string Genre
        +string FileType
        +int Duration
        +string Language
    }
    class VideoGame {
        +string Genre
        +string Publisher
        +int ReleaseYear
        +List~string~ Platforms
    }
    class App {
        +string Version
        +string Publisher
        +List~string~ Platforms
        +double FileSize
    }
    class Podcast {
        +int ReleaseYear
        +List~string~ Hosts
        +List~string~ Guests
        +int EpisodeNumber
        +string Language
    }
    class Image {
        +string Resolution
        +string FileFormat
        +double FileSize
        +DateTime DateTaken
    }

    class Rating {
        +int Score
        +Borrower Author
    }

    class User {
        <<abstract>>
        +string Name
        +int Age
        +string SocialSecurityNumber
    }
    class Borrower
    class Employee
    class Admin

    class Library {
        +AddMedia(Media media) void
        +RemoveMedia(int id) void
        +GetMediaByType(Type type) List~Media~
        +AddUser(User user) void
        +UpdateUser(User user) void
        +RemoveUser(string ssn) void
        +GetUsers(Type role) List~User~
    }

    class ConsoleUI {
        +Run() void
        -AskForRole() User
        -ShowMenu(User user) void
    }
    class InputValidator {
        +ReadInt(string prompt, int min, int max) int
        +ReadText(string prompt) string
        +ReadMenuChoice(int max) int
    }

    Media <|-- EBook
    Media <|-- Movie
    Media <|-- Song
    Media <|-- VideoGame
    Media <|-- App
    Media <|-- Podcast
    Media <|-- Image

    User <|-- Borrower
    User <|-- Employee
    Employee <|-- Admin

    IRatable <|.. Media
    IDownloadable <|.. EBook
    IReadable <|.. EBook
    IDownloadable <|.. Movie
    IWatchable <|.. Movie
    IDownloadable <|.. Song
    IPlayable <|.. Song
    IDownloadable <|.. VideoGame
    IPlayable <|.. VideoGame
    ICompletable <|.. VideoGame
    IDownloadable <|.. App
    IExecutable <|.. App
    IDownloadable <|.. Podcast
    IPlayable <|.. Podcast
    ICompletable <|.. Podcast
    IDownloadable <|.. Image
    IDisplayable <|.. Image

    Media "1" *-- "0..*" Rating
    Rating --> Borrower
    Media "0..*" --> "0..*" Borrower : borrowed by
    Library "1" o-- "0..*" Media
    Library "1" o-- "0..*" User
    ConsoleUI --> Library
    ConsoleUI --> InputValidator
```

*AI may have been used in making of this document.*
