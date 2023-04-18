# PathKit

PathKit is an all-in-one virtual GM Screen for the TTRPG Pathfinder 2e. Our project aims to eliminate the need for multiple notebooks and applications by offering a one-stop-shop solution for all game data, including NPC backstories, encounters, and shop information.

## Major Features
- Physics based dice roller
- GM customization options to all input
- Create Exploration or Encounter modes
- Add players/NPCS/Beasts/Shops
- Integrated search engine
- Notes Feature

## Stretch Goals
- Apply damage to parties based on rolls with a button (shown in prototype demo)
- Take links from PathBuilder to easily add Player builds
- Tablet view (user can swipe between each portion of the screen, left/middle/right)

## Non-functional Requirements

- Locally Hosted: PathKit should not require a server login at this time, and should be hosted locally.

- Performance: Information needs to be available instantly to the user.

- Usability: UI Design should be intuitive and provide concise feedback for a better user experience.

- Input Validation: PathKit should prevent invalid user input in its many customization features.

- Technology: PathKit is instantiated using Tauri, a Rust based wrapper that builds an Executable from a React Vite Instance.

- Documentation: Extensive documentation should cover how Users will set up their instance of PathKit, including instructions for running a local storage instance.

- Minimum Viable Product (MVP): Create an MVP before looking at stretch goals that may improve functionality of the product. We have a tight timeline for production and need to stay on task.

## Software Toolset

- MVC architecture system with a React, Node.js, MariaDB Stack
- React instance front-end: We chose React for its familiarity and flexibility to be used across different devices, such as laptops and tablets, simultaneously.
- MariaDB: MariaDB is an excellent open source option with faster caching than standard MySQL, and it has become a built-in industry standard. It is also compatible with Dockerized instances and Tauri deployment.
- Tauri: We may package everything in a Tauri instance for easy installation, or explore a wrapper for a packaged install depending on further research.
- Node.js: Node.js is the standard way to communicate with servers when using React.
- Unity: Unity is the all-in-one game engine that will allow for easy implementation and maintenance of the physics-based dice roller.