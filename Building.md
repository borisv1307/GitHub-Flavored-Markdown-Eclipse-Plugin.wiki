# Building and Installation

## Building for deployment (WIP)

This requires eclipse's PDE build.

1. Assuming a new workspace in Eclipse, click on File > Import > Git > Projects from Git and on the next screen, Clone URI. Paste in the git URI to the repo which may be found on the repository's page.
[[images/building-install/1.png]]
2. After the application fetches the repository's information, select the target directory for the project and select `buildable-jar` as the working branch. Check the option to clone submodules. Click on next > Finish.
[[images/building-install/2.png]]
3. Right click on the project in the package explorer and click on Maven > Update project. Check `Force update of snapshots/releases` and click on OK.
[[images/building-install/3.png]]
[[images/building-install/3.5.png]]
4. Repeat steps 1 and 2 for the feature-project branch
[[images/building-install/4.png]]
5. Create an update site
     - Create a new update site project. Go to File > New > Project > Update Site Project and create a name.
     - Check the option `Generate a web page listing all available features within the site`
     - Click on Finish.
6. Double click on site.xml within the update site project. Add a new category and name it appropriately. Then click on `Add Feature` and select `gfmreclipse.feature`.
[[images/building-install/5.png]]
7. Click on the feature which is now listed in the window and click on `Synchronize` and then `Build`. The update site project is now populated with a feature and plugin jar.
8. Convert the update site project to a maven project (If there is a better way to export this, let me know).
     - Right click on the project and click on Configure > Convert to Maven project
     - Use the default settings and click on Finish.
9. Export the project
     - Right click on the update site project
     - Click on Export > Java > Jar File
     - Fill out the checkboxes like in the screenshots and click on Finish
[[images/building-install/6.png]]
[[images/building-install/7.png]]
[[images/building-install/8.png]]


## Installation

1. Click on Help > Install new software
2. Click on Add > Archive and browse to the directory of the .jar which was just compiled
3. Check the feature which corresponds to what the plugin feature was named during the build. In this case, `GFM_Eclipse` and click Next.
[[images/building-install/9.png]]
[[images/building-install/10.png]]
5. Confirm, accept EULA, and click on Finish.
6. If a warning shows up about installing software with unsigned content, that is fine unless you explicitly signed it in the first place. Click on `install anyway` and restart Eclipse when prompted.

Now, open up a .md file (right click > open with > Markdown Editor) and verify the plugin works.
[[images/building-install/11.png]]
