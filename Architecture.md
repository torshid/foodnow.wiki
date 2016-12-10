## This wiki is about the architecture of the project.

### Entities
Entities are distinct parts of the project, an entity depends on other entities minimally.
* They must be in the folder _/entities/_ of the project.
* They are automatically loaded to the server.
* Each entity should have a main variable called **page** of type _Blueprint_.
* An entity can have a method called **reset**. All the reset methods are called when the website should be reset. A reset can be anything, but in general, it drops and recreates the tables the entity works on.