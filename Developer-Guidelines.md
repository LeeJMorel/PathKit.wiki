# How to obtain the source code. 

### Step 1: Clone or Fork the Repository
To begin, you need to clone or fork the repository that contains the code you want to work with. Here's how you can do it:

1. Open a web browser and navigate to the repository you want to clone or fork on a code hosting platform like GitHub, GitLab, or Bitbucket.
2. Click on the "Clone" or "Fork" button to create a local copy of the repository on your computer. Follow the instructions provided by the code hosting platform to clone or fork the repository using either HTTPS or SSH.

### Step 2: Navigate to the PathKit Folder
Once you have cloned or forked the repository, navigate to the PathKit folder where the PathKit code and dependencies are located. Here's how you can do it:

1. Open a command-line interface (CLI) or terminal window on your computer.
2. Change the current directory to the location where you have cloned or forked the repository. For example, if you cloned the repository to your desktop, you can use the cd command to navigate to the desktop folder: `cd Desktop/repository-name` (replace "repository-name" with the actual name of the cloned or forked repository).
3. Once you are inside the repository's directory, navigate to the PathKit folder using the cd command followed by the folder name: `cd PathKit`.

### Step 3: Run npm install
Now that you are inside the PathKit folder which contains package.json, you can run `npm install` to install the dependencies required for the PathKit code. Here's how you can do it:

1. In the CLI or terminal window, make sure you are in the PathKit folder of the cloned or forked repository.
2. Run the `npm install` command to install the dependencies listed in the `package.json` file of the PathKit code. This command will download and install the required dependencies from the npm registry. If this does not work, make sure you have installed the latest version of Node.js and added it to your PATH.
3. Wait for the installation to complete. You will see progress messages in the CLI or terminal window indicating the installation progress. If you do not have Node.js, you may need to install it to run npm: https://nodejs.org/en
4. Once the installation is finished, you should see a node_modules folder created in the PathKit folder, containing the installed dependencies.

### Step 4: Run npm build
With npm Installed we can now build our app, if you left the terminal open you can easily continue to this next step by simply running `npm run build`

1. In the CLI or terminal window, make sure you are in the PathKit folder of the cloned or forked repository.
2. Run the `npm run build` command to install the dist file of the PathKit code. This command will download and install the required dependencies from the npm registry. If this does not work, make sure you have installed the latest version of Node.js and added it to your PATH.
3. Wait for the installation to complete. You will see progress messages in the CLI or terminal window indicating the installation progress.
4. Once the installation is finished, you should see a dist folder created in the PathKit folder, containing the installed build distribution.

That's it! You have successfully cloned or forked a repository, run `npm install`, and run `npm run build` under the PathKit folder to get the dependencies and distribution. You can now continue with other steps or tasks related to the codebase, such as building, testing, or running the UI application (`npm run dev`). Remember to always refer to the documentation provided by the repository or project for specific instructions and requirements.

# The directory structure. 
What do the various directories (folders) contain, and where to find source files, tests, documentation, data files, etc.
The project follows the following directory structure:

### .github 
This directory contains files related to GitHub configuration, such as issue templates, pull request templates, and code owners.

### docs
This directory contains documentation-related files, including assets, organization markdown (ORG.md) file, and weekly reports of the development process.

### PathKit
This directory contains the entire Application code, including frontend components, assets, Tauri executable wrapper, backend database, and store hooks. To access the UI (view) code navigate to the src folder. From here you will see the main instance of our application, App.tsx. You will also see these folders:

* /assets: This directory contains assets specific to the UI, such as CSS files, images, etc.
* /components: This directory contains UI components that make up our application.
  * /sheets: This directory contains UI components that only exist in the center column, known as Sheets
  * /views: This directory contains UI components that make up each column view, to then fill with the appropriate components such as cards, sheets, or modules.
  * /cards: This directory contains UI components that only exist in the left-hand column, known as Cards
  * /menus: This directory contains UI components that only exist in the pop-up menu
  * /modules: This directory contains UI components that only exist in the right-hand column, known as Modules
  * /others... There are more component folders for everything from menus to buttons used to build the application. Each folder has its own scss style sheet, creating consistent style throughout the application.
* /hooks: This directory contains custom hooks used in the UI code.
* /styles: This directory contains colors and color themes used in the UI scss code.

To access the backend (model) navigate to the tauri-src folder. From here you will see the main instance of our database and rust container that makes our executable. You will also see these folders:

*/icons: This directory contains the executable application icons
*/src: This directory contains the main executable and database creation files.

To access the tests navigate to the test folder.

### README.md 
The main documentation file that provides information about the project, its purpose, usage instructions, and other relevant details.

# How to build the software. 
Tauri makes this easy for you! Before going forward to build the software you will need to get the dependencies for Tauri, which you can find here: https://tauri.app/v1/guides/getting-started/prerequisites. After that you can just navigate to you your command line under the main build folder and type 'npm run tauri build', you can also create a testing interface with 'npm run tauri dev'.

# How to test the software. 
There are two main ways in which testing takes place: the frontend and the backend

## Running frontend tests
To run frontend tests, navigate to the PathKit subdirectory and run `npm run test`, which enters testing watch mode by default. It will run tests on any files that are edited. To run one pass of tests, run `npm run test run`

## Running backend tests
To run backend tests, navigate to the PathKit/src-tauri subdirectory and run `cargo test`, which will run one pass of all unit tests.

# How to add new tests. 

## Adding a frontend test
To add a new test, first navigate to PathKit/tests/ and make a new file. Each test file should cover exactly one react component.
The naming convention is as follows: Component.tsx => Component.test.tsx
See PathKit/tests/Placeholder.test.tsx for a good template test file.
For help with writing certain test behaviors, see the documentation for [react-testing-library](https://www.eternaldev.com/blog/testing-a-react-application-with-vitest/) and [vitest](https://testing-library.com/docs/queries/about)

## Adding a backend test
Rust unit tests are done in the same file they are testing. Declare a module at the bottom of the file named “tests” and add the `#[cfg(test)]` macro above the module. Inside, a new test can be defined with a function that has the `#[test]` macro above it. See [the Rust book’s testing guide](https://doc.rust-lang.org/book/ch11-00-testing.html) for more information about syntax

# How to build a release of the software. 
Describe any tasks that are not automated. For example, should a developer update a version number (in code and documentation) prior to invoking the build system? Are there any sanity checks a developer should perform after building a release?