# How to obtain the source code. 
If your system uses multiple repositories or submodules, provide clear instructions for how to obtain all relevant sources.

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
Now that you are inside the PathKit folder, you can run `npm install` to install the dependencies required for the PathKit code. Here's how you can do it:

1. In the CLI or terminal window, make sure you are in the PathKit folder of the cloned or forked repository.
2. Run the `npm install` command to install the dependencies listed in the `package.json` file of the PathKit code. This command will download and install the required dependencies from the npm registry. If this does not work, make sure you have installed the latest version of Node.js and added it to your PATH.
3. Wait for the installation to complete. You will see progress messages in the CLI or terminal window indicating the installation progress.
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
This directory contains files related to GitHub configuration, such as issue templates and code owners.

### docs
This directory contains documentation-related files, including assets, organization markdown (ORG.md) file, and pull request template (pull_request_template.md).

### reports 
This directory contains weekly reports or other types of reports related to the project, if applicable.

### PathKit
This directory contains the entire Application code, including frontend components, assets, Tauri executable wrapper, backend database, and store hooks. The UI (view) code is organized into subdirectories as follows:

* /public: This directory contains public assets, such as images, icons, etc.
* /src: This directory contains the source code for the UI components, hooks, and other related files.
* /assets: This directory contains assets specific to the UI, such as CSS files, images, etc.
* /components: This directory contains UI components, such as React components, Vue components, etc.
* /components/center: This directory contains UI components that only exist in the center column, known as Sheets
* /components/header: This directory contains UI components that only exist in the column headers
* /components/left: This directory contains UI components that only exist in the left-hand column, known as Cards
* /components/menu: This directory contains UI components that only exist in the pop-up menu
* /components/right: This directory contains UI components that only exist in the right-hand column, known as Modules
* /hooks: This directory contains custom hooks used in the UI code.

### README.md 
The main documentation file that provides information about the project, its purpose, usage instructions, and other relevant details.

# How to build the software. 
Provide clear instructions for how to use your project’s build system to build all system components.

# How to test the software. 
Provide clear instructions for how to run the system’s test cases. In some cases, the instructions may need to include information such as how to access data sources or how to interact with external systems. You may reference the user documentation (e.g., prerequisites) to avoid duplication.

# How to add new tests. 
Are there any naming conventions/patterns to follow when naming test files? Is there a particular test harness to use?

# How to build a release of the software. 
Describe any tasks that are not automated. For example, should a developer update a version number (in code and documentation) prior to invoking the build system? Are there any sanity checks a developer should perform after building a release?