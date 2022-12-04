## Welcome to the cuddly-funicular wiki!

This project was created to provide a simple example of creating a React application deployed to GitHub Pages.

What you will need:
* An IDE, such as [VS Code](https://code.visualstudio.com/download) 
* [GitHub account](https://github.com)

***

Table of contents:
* [Create the React application](#Create-the-React-application)
* [Create the GitHub repository](#Create-the-GitHub-repository)
* [Push theReact app to the GitHub repo](#Push-theReact-app-to-the-GitHub-repo)
* [Commit and push changes to the GitHub repo](#Commit-and-push-changes-to-the-GitHub-repo)
* [Deploy the React app](#Deploy-the-React-app)
* [Publish the app to GitHub Pages](#Publish-the-app-to-GitHub-Pages)

***

### Create the React application

1. In a terminal, create a React application using create-react-app:

    `npx create-react-app "games-cards-guessing"`

2. Navigate to the newly created React app project directory:

    `cd "games-cards-guessing"`

***

### Create the GitHub repository
1. Log in to GitHub.
2. Click the New Repository icon: 

    ![image](https://user-images.githubusercontent.com/26317600/205515766-3d4f3405-e304-4f12-acc6-efc752c5290a.png)

3. Provide a repository name. _Do not make any other changes!_ 

    ![image](https://user-images.githubusercontent.com/26317600/205515993-dfb4c1b2-8dcb-4640-95b3-f7a7f27cabbe.png)

4. Create the repository.

    ![image](https://user-images.githubusercontent.com/26317600/205515897-21dfeb42-3fbc-4187-b0c7-fc68a4f3ce19.png)

5. After the new repository is created, a page will display to provide commands to create the new repository in the local project. You can copy them to use in the next steps.

    ```
    echo "# jubilant-octo-spork" >> README.md
    git init
    git add README.md
    git commit -m "first commit"
    git branch -M main
    git remote add origin https://github.com/{github-username}/{repo-name}.git
    git push -u origin main
    ```

### Push theReact app to the GitHub repo

1. In the terminal, initialize Git with the following command:

    git init

2. Next, we'll commit our code and push it to our branch on GitHub using the commands we copied earlier. Note: we are not including the commands to create the README file:

    ```
    git commit -m "first commit"
    git branch -M main
    git remote add origin https://github.com/{github-username}/{repo-name}.git
    git push -u origin main
    ```

3. Add the GitHub Pages dependency package:

    `npm install gh-pages --save-dev`

4. It's probably a good time to start using our IDE. If you are using VS Code, enter the following command:

    `vscode .`

5. Next, we need to configure the `package.json` file. Open the file and add a `homepage` property like:

    `"homepage": "http://{github-username}.github.io/{repo-name}"`

6. Add `predeploy` and `deploy` properties within the `scripts` property:

    ```
    "predeploy" : "npm run build",
    "deploy" : "gh-pages -d build",
    ```

7. Here's a visual reference for package.json:
    
    ![image](https://user-images.githubusercontent.com/26317600/205517187-247cf90c-b174-4716-ab5e-47e07a4c9454.png)

### Commit and push changes to the GitHub repo

1. Now, we need to commit our changes and push the code to our remote repository like:

    ```
    git add .
    git commit -m "setup gh-pages"
    git push
    ```

### Deploy the React app

1. To deploy our React app, run:

    `npm run deploy`

This will create a bundled version of our React app and push it to a `gh-pages` branch in our remote GitHub repository. 

### Publish the app to GitHub Pages

1. In GitHub, navigate to the repository settings.

    ![image](https://user-images.githubusercontent.com/26317600/205517436-73cc48e1-7031-4403-a006-2d564c44bb4e.png)

2. Select the Pages item.

    ![image](https://user-images.githubusercontent.com/26317600/205517467-e0c41fa1-40ca-4325-8a2a-88a4ef0dd5e1.png)

3. Select `gh-pages` from the Branch menu:

    ![image](https://user-images.githubusercontent.com/26317600/205517512-97808d56-48b5-4a18-8305-8b97b098f60d.png)

4. When the page is ready to view, a link to the site is provided. It may take several minutes for the site to be ready.

    ![image](https://user-images.githubusercontent.com/26317600/205517544-efe99ddd-f4ec-4914-b259-3cfb7b2f1e38.png)

5. Congratulations! Your site is now live on GitHub Pages!