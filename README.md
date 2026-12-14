# Tic-Tac-Toe with User Accounts 

Second-year Object-Oriented Programming course project.
A console application where registered users play Tic-Tac-Toe
against each other, with game history and player statistics.

## Features
- Player registration, login and logout
- Ranked and training games
- Game history and player stats
- List of players online

## Architecture
The project follows a layered structure:

- **UI** - CommandHandler and command classes (Commands/)
- **Service** - PlayerService, GameService: business logic
- **Repository** - PlayerRepository, GameRepository: data access
- **Data** - DbContext: in-memory storage

Design patterns used:
- **Command** - each console command is a separate class implementing ICommand
- **Factory** - GameFactory creates ranked or training games
- **Dependency injection** via constructors and interfaces

## Known limitations
Looking back at this project, I would change several things:

- **Layer boundaries are not strict.** Some services and commands access
  DbContext directly instead of going through repositories, and services
  write to the console, which belongs to the UI layer.
- **Passwords are stored in plain text.** They should be hashed.
- **Input validation is incomplete.** For example, int.Parse on user input
  crashes on non-numeric values.
- **No automated tests.**
