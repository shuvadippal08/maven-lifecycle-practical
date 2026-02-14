# Maven Clean & Site Lifecycle Practical

## Clean Lifecycle
The Clean Lifecycle is responsible for cleaning the project.

Command:
mvn clean

It deletes the target directory and removes compiled files.

## Default Lifecycle
The Default Lifecycle handles project deployment.

Main Phases:
- validate
- compile
- test
- package
- install
- deploy

Example:
mvn compile
mvn package

## Difference

| Clean Lifecycle | Default Lifecycle |
|----------------|------------------|
| Deletes build artifacts | Builds and packages project |
| Runs before build | Handles compilation and packaging |
| Command: mvn clean | Command: mvn compile/package |

## Site Lifecycle
The Site Lifecycle generates project documentation.

Command:
mvn site

Documentation is generated inside target/site folder.
