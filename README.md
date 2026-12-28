# GameStore.Api
.NetCoreProject
A RESTful Web API built using ASP.NET Core for managing a game store. This API provides endpoints to manage games, including creating, retrieving, updating, and deleting game information.

🚀 Features
Create new games.
Retrieve all games.
Retrieve game details by ID.
Update existing game information.
Delete games.
RESTful API architecture.
JSON-based request and response handling.

🛠️ Technologies Used
Backend: ASP.NET Core Web API
Language: C#
Framework: .NET
API Testing: Swagger / OpenAPI
Version Control: Git

📁 Project Structure
GameStore/
│
├── Data/
│   └── Migrations/
│   └── DataExtensions.cs
│   └── GameStoreContext.cs
|
├── Dtos
│   └── CreateGameDto.cs
│   └── GameDto.cs
│   └── UpdateGameDto.cs
│
├── Endpoimts
│   └──GameEndpoints.cs
|
├── Models/
│   └── Game.cs
│   └── Genre.cs
│
├── Properties/
│
├── Program.cs
├── appsettings.json
├── GameStore.csproj
└── README.md

⚙️ Getting Started
Prerequisites
Make sure you have installed:

.NET SDK
Visual Studio or Visual Studio Code
Git

📡 API Endpoints

HTTP Method	Endpoint	Description
GET	/games	Get all games
GET	/games/{id}	Get a game by ID
POST	/games	Create a new game
PUT	/games/{id}	Update a game
DELETE	/games/{id}	Delete a game

🔮 Future Improvements
Database integration using Entity Framework Core.
User authentication and authorization.
Game categories and filtering.
Pagination and sorting.
Input validation and error handling.

👨‍💻 Author
S J Aadithyan

📄 License
This project is created for learning and development purposes.
