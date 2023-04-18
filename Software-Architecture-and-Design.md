# Software Architecture

## Major Software Components and Functionality:
- **Model**: This component is responsible for managing the data and business logic of the application. It includes data models, state management, and any algorithms or calculations required for processing data within the application.
- **View**: This component is responsible for rendering the user interface of the PathKit application. It includes UI components built using React, which display data to the user and handle user interactions.
- **Controller**: This component acts as an intermediary between the Model and View components, facilitating communication and coordination between them. It handles user input, updates the Model based on user actions, and updates the View to reflect the changes in the data.

## Interfaces between Components:
- The View component communicates with the Controller component through events or actions, triggering updates in the Model component.
- The Controller component interfaces with the Model component to update and retrieve data, and with the View component to update the user interface based on the changes in the Model.

## Data Storage and Organization:
- The Model component manages the data of the application, which may include user profiles, project data, metadata, and other relevant information. The data may be stored in a database or other storage system, depending on the specific requirements of PathKit.
- If a database is used, the high-level database schema would depend on the data model and requirements of PathKit. It may include tables or collections to store different types of data, with appropriate relationships and constraints to ensure data integrity and consistency.

## Assumptions Underpinning Chosen Architecture:
- The assumption is that the MVC architecture is suitable for the requirements and constraints of PathKit, providing a clear separation of concerns and allowing for maintainability, scalability, and flexibility in the application design.
- The assumption is that Vite, React, and TypeScript are suitable technologies for building the front-end of the PathKit application based on the requirements and constraints of the project.

## Alternative Decision 1:
**Alternative**: Using a different software architecture pattern such as Flux or Redux instead of MVC.
- Pros: Flux and Redux are popular state management patterns that provide their own set of features and capabilities, such as centralized state management, unidirectional data flow, and time-traveling debugging. They may be preferred by some developers based on their familiarity or specific requirements.
- Cons: Switching to a different state management pattern would require re-designing and re-implementing the state management logic, and may result in a steeper learning curve for the development team. It may also introduce additional dependencies and complexity in the application architecture.

## Alternative Decision 2:
**Alternative**: Using a serverless architecture with serverless functions and APIs instead of building a custom back-end server and database.
- Pros: A serverless architecture can simplify the backend development and maintenance, as it offloads server management and scaling responsibilities to the cloud provider. It can also reduce the need for custom backend code and infrastructure setup, and enable cost-effective scaling based on actual usage.
- Cons: Cloud integration comes with additional features such as log in, as well as potential cost barriers. Since our goal is that this product is open source and accessible to PathFinder 2e players who may not have much budget, we prioritized finding ways to keep it free and low maintenance.

# Software Design
## Packages/Modules:

**React (View):** React is a popular JavaScript library for building user interfaces, and it provides various packages and modules for creating UI components, handling user interactions, and managing the state of the application.

**Vite (View):** Vite is a build tool and development server that is used for building and serving the front-end code of the PathKit application. It provides packages and modules for building and bundling React components, handling assets, and optimizing the build process.

**TypeScript (View):** TypeScript is a superset of JavaScript that adds optional static typing to the language. It provides packages and modules for writing typed code, creating interfaces, and defining types for data models and other components in the application.

**Tauri (Container):** Tauri is a toolkit and framework for building native desktop applications using web technologies such as HTML, CSS, and JavaScript. It provides packages and modules for creating cross-platform desktop applications with a native look and feel, integrating with system features such as file access, notifications, and menus. Tauri allows developers to package their web application as a standalone executable for Windows, macOS, and Linux, providing a seamless user experience across different operating systems.

## Responsibilities of Each Part of a Component:

**Model Classes:** The responsibilities of Model classes include managing the data and business logic of the application, such as retrieving data from APIs or databases, processing data, and enforcing business rules.

**View Components:** The responsibilities of View components include rendering the user interface using React components, handling user input, managing component state, and updating the UI based on user interactions.

**Controller Components:** The responsibilities of Controller components include handling user input, updating the Model based on user actions, and triggering updates in the View to reflect changes in the data. They act as the glue between the Model and View components, facilitating communication and coordination.

**Container Components:** It provides a bridge between the web-based UI components built with React, Vite, and TypeScript, and the native desktop environment, enabling a smooth and seamless user experience.

# Coding Guidelines

For coding guidelines we decided to use ESlint with the Airbnb style guide. We will enforce this with prettier. Our reasons for using this style guide are that these tools are highly maintained due to their popularity as well as the financial backing that companies like Airbnb have access to. The other reason was ease of access, since these style guides are built into the repo itself we can easily ensure that everything meets our standards.

- [ESLint - Pluggable JavaScript Linter](https://eslint.org/)
- [Prettier · Opinionated Code Formatter](https://prettier.io/)
- [Airbnb style guide for React](https://github.com/airbnb/javascript/tree/master/react)

We also have an ER Diagram to show how we chose to organize the Database for complex data management.