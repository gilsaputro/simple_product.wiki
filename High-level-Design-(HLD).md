# Project Architecture Design

This project follows a clean and well-organized architecture design. The directory structure and key components of the architecture include:

## Directory Structure

### cmd
- **server:** This directory contains the main application serving as the entry point for the project.

### internal
- **controller:** Houses controllers responsible for receiving and handling HTTP requests or user input.

- **usecase:** Contains use cases or interactors implementing the business logic of the application.

- **repository:** Provides implementations for accessing and manipulating data, separating database logic from use cases.

### pkg
- **postgres:** Component for interacting with the PostgreSQL database, ensuring clear separation between business code and infrastructure.

- **vault:** Component for interacting with Vault, providing secure storage for sensitive information.

- **redis:** Component for interacting with Redis, a data structure store used as a caching layer.

## Design Rationale

1. **Responsibility Separation:**
   - The structure is designed to clearly separate the responsibilities of each component, such as use case, controller, and repository, for ease of maintenance and development.

2. **Independence:**
   - Layer separation allows each layer to function independently. For example, changes in the database do not have to affect business logic inside the use case.

3. **Scalability:**
   - This design allows the project to grow more easily. When business rules change, you can modify the use case without affecting the controller or infrastructure.

4. **Easier Testing:**
   - Good separation facilitates unit and integration testing. You can test each component separately to ensure its functionality.

5. **Infrastructure Flexibility:**
   - By separating pkg/postgres, you can easily swap or upgrade the database without disturbing other layers of the application.


# High level Design (HLD)

<p align="center">
  <img src="https://github.com/gilsaputro/simple_product/assets/124489863/74da8136-a4d8-4cbb-a82d-4206f76cc88a" alt="HLD drawio">
</p>

### Architecture Overview
The system will have the following components:
- **Vault** : Will store the secrets for the passwords and usernames for the dependencies.
- **API Endpoints** : Will handle the CRUD operations for the product.
- **Redis** : A data store that will store the product information for each List and ByID endpoint.
- **PostgreSQL** : Will store the data for the product.

### Data Model
The system will store the following data:
- Product: information about each product(`Id` `Name`, `Price`, `Quantity`, `Description`, `Created Time`)

### API Endpoints:

#### /product
- Method: POST (create a new product, a decline will occur if a duplicate name exists)
- Method: GET (retrieve a list of all product using sort method)

#### /product/{id}
- Method: GET (retrieve a product by id)

## Contribution

We welcome contributions and suggestions to enhance the project's architecture design. Please create an issue or pull request to provide feedback or get involved in the development of this project.
