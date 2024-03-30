# Flow for creating and publishing a new resource

Once you have received an email with a new resource submission, follow these steps to add it to the project.

### Prerequisites

- A [Github](http://github.com/) account
- A clone (if you are a member of the organization on Github) or a fork (if not) of the [sangha repository](https://github.com/the-rainbow-bridge/dc-sangha) on your local machine
- Preferably a code editor, [VSCode](https://code.visualstudio.com/) recommended, although you can create and edit markdown files with any type of text editor

## Create the resource

1. Verify the resource and information provided.
2. If the resource is rejected, and the user provided an email with the submission, email the user from `admin@rainbowsangha.org` to notify them that their resource has been rejected. Provide a reason so that if it is fixable or requires more information, the user has a chance to adjust and reply with further context.
3. If you are using a terminal application, `cd` into the project directory and open the code editor. Otherwise, open the project in the code editor.
4. In the sidebar you should see all of the files and folders associated with the project. Navigate to `src/resources` where you will see folders for each type of resource. Choose the type, open that folder, and create a new `.md` file in that folder.
5. Give the file an appropriate name, based on the title, and that will make it easy to find if need be.
6. In each of the resource files, you will see a top section with information separated from the rest of the page with `---` and another `---`. This top section is called `Frontmatter`. This information is crucial because this is what the application will use to display details about this resource. The lower section, is where you will write [markdown](https://www.markdownguide.org/basic-syntax/), and this is what the page will display.
    
    <img width="921" alt="Screenshot 2024-03-30 at 4 30 41 PM" src="https://github.com/the-rainbow-bridge/dc-sangha/assets/76261375/0410d625-464d-4196-9b69-0e840932830e">

    **Note:** when creating files in the videos folder, please use `.mdx` file format to allow for the video embed. The easiest way is to copy/paste from another videos file the imported `VideoEmbed` component, and update the `videoID`.
    
    <img width="684" alt="Screenshot 2024-03-30 at 4 35 10 PM" src="https://github.com/the-rainbow-bridge/dc-sangha/assets/76261375/3b293af8-402a-4ca9-adda-2193ea3c246e">

    ### **More information about Frontmatter**

    `type` must be lowercase and be one of the existing types, the type mirrors the folder name.

    `date` must be in `yyyy-mm-dd` format and should be whatever the day is that you are creating this resource on.

    all `tags` will be added to the filter section, and are also how resources can be searched for. In order to keep the tags section orderly, please be mindful when adding new tags that they will all be available for display.

    ### **Writing with markdown**

    [Basic Syntax | Markdown Guide](https://www.markdownguide.org/basic-syntax/)

    Right click on the file in the sidebar and select `Open Preview` and split the screen to the right so that you can see the code and preview side by side. This will allow you to see what the actual content will look like:

    <img width="1000" alt="Screenshot 2024-03-30 at 4 42 53 PM" src="https://github.com/the-rainbow-bridge/dc-sangha/assets/76261375/731f670f-bb6e-4a64-9a4d-cbe0347c5566">

    **You may need to gather more information if you would like the resource page to include more information than was submitted.**

7. Once you are satisfied with the resource, save, and move on to the publish step.

## Publish the resource

> 💡 Please note that using the main branch is NOT best practice, however for simplicity sake we will use it. Just be aware that any commits to main are commits to production. Otherwise you can create a new branch for the changes before following these steps, and then you will need to create a pull request on Github, and ask for a review before it is merged and pushed to production.

1. If you are not using an external terminal application, in the application toolbar open a new terminal `Terminal > New Terminal` 
2. Add the file to be committed to the repository by running  `git add ./src/content/resources/<type of resource>/<filename>.md` in your terminal
3. Run `git commit -m "add resource: <resource-name>"` to commit the new resource
4. Run `git push` to push the resource to the remote repository
5. That’s it! The repository is set up to automatically rebuild the website with any new commits.
6. If the resource was submitted by a user other than the site admins, and an email was included with the submission, send an email from `admin@rainbowsangha.org` to the user to inform them that they resource was approved.