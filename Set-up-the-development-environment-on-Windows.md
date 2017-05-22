We strongly recommend to use a UNIX system for ontohub development and we don't give any Windows-support except for this installation tutorial:

# Install git
A `git` executable is needed in the `PATH` in order to get `yarn` to work.
* Download and run the installer from https://git-scm.com/download/win
* During installation, select "Use Git from the Windows Command Prompt" or "Use Git and optional Unix tools from the Windows Command Prompt" (your choice).
  This is necessary to get `git` into the `PATH`.
* Apart from this, the defaults of the installer are fine.

# Install node.js and npm
`npm` is the node package manager and is used to download and install JavaScript libraries.
This is a dependency of yarn (see the next step).
* Download and run the installer from https://nodejs.org/en/download/

# Install the **yarn** package manager
`yarn` is the package management system we use to install *specific versions* of our JavaScript dependencies.
* Download and run the `.msi` installer from https://yarnpkg.com/en/docs/install

# Clone the **ontohub-frontend** repository
Use a git interface of your choice (e.g. [Github Desktop](https://desktop.github.com/)) to clone the ontohub-frontend repository:
```
https://github.com/ontohub/ontohub-frontend.git
```

# Install the JavaScript libraries
* Open the Windows PowerShell in your clone of the ontohub-frontend repository and type:
  ```
  yarn --pure-lockfile
  yarn run bower install
  ```
  The first command can take a few minutes.

# Configure the frontend to run without a backend (using mocking data)
* Set `ENV['ember-cli-mirage']['enabled'] = true` in the [config/environment.js](https://github.com/ontohub/ontohub-frontend/blob/b4c91324391dc6cefc631bb0dc18777c3fb0eb27/config/environment.js#L25) for the development environment (simply replace `false` by `true` in the highlighted line).

# Run the ontohub-frontend
After the dependencies have been installed, you can start the Ember app.
* Open the Windows PowerShell in your clone of the ontohub-frontend repository and type:
  ```
  yarn run ember serve
  ```
  The first time you run this, it may take some minutes to compile the app and boot.
  From the second time on, it will startup more quickly.
