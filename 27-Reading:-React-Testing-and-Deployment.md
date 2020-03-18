[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 27 Reading: React Testing and Deployment

## React Testing
- Snapshots - Make assertions on the exact rendered markup (with content) at any state of the application.
- Render Testing - Similar to snapshots, but allows for jQuery-like inspection of the virtual DOM tree
- Shallow Testing - Executes and renders the called/container component, but does not compose children.
- Mounting - Executes the full component and children. Allows for inspection of rendered Virtual DOM as well as the current state

## Deploying to GitHub Pages
1. Enable GitHub Pages on your domain, using the gh-pages branch
2. Create a Personal Access Token in your GitHub account
3. Add this token as a “Secret” called PERSONAL_TOKEN in the repository housing your react app
4. Add the react workflow .yml file to your repository (in .github/workflows)
    - This will initiate a GitHub Action whenever you push (or merge) code into your repository. This action will run the build command for you, create a new branch called gh-pages and deploy your React static files to that branch, which you can then view at the Github Pages link provided to you

## Deploying to AWS (s3)
1. Create a new Bucket
    - Storage containers for static assets
    - Essentially, these are “folders”
2. Objects
    - These are the things in the buckets (your files)
    - Upload the contents of your React application build folder to your bucket
3. Set up to serve websites
    - Properties Tab “Static Web Hosting” option

## Deploying to AWS Amplify
1. Create a new Amplify Workflow
2. Point the workflow at your GitHub repository (master branch)
3. Merge your code to master on GitHub
4. Amplify will monitor your repository for changes, pull, build, and deploy your React app automatically
5. Eventually, there’s a usage charge for the service, depending on your traffic level

## Deploying to an old school host, such as godaddy.com
1. Create your account
2. Open an FTP connection to your hosting company with a tool like Transmit or FileZilla
3. Navigate to the web root folder
4. Upload the contents of your react application’s build folder