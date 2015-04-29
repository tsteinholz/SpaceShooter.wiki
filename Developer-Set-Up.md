##What are we using?		
* [LibGDX](http://libgdx.badlogicgames.com/) - Java Game Framework for Engines written in as a port from native C / C++
* [Overlap 2D](http://overlap2d.com/) - Overlap2D allows you to separate coding from visuals.	
* [Spine 2D](http://esotericsoftware.com/) - Spine is dedicated to 2D animation, providing an efficient workflow both for creating amazing animation and for integrating it into your games.
* [Gradle](https://gradle.org/) - Project Automation Tool.		
* [Git](http://git-scm.com/) - Version Control and Distribution.		
* [Jenkins](https://jenkins-ci.org/) - An extensible open source continuous integration server.		
* [The GNU License for open source software](https://www.gnu.org/)

##Set-up
Must have [Gradle](https://gradle.org/) & [Git](http://git-scm.com/) installed.

### For IntelliJ Idea
1. Fork this Repo.
2. Open up Terminal/Git Bash.
3. Use the command `git clone https://github.com/GITHUB_USER/SpaceShooter`
4. Close any open projects (File/Close Project)
5. Click "Import Project" and choose `gradle.build`
6. Let Gradle do it's thing and you're good to go!
7. Set-up Build Configuration (Run/Edit Configuration)
8. Do what the Debug Header says and call the Configuration what you would like.

### For Eclipse
1. Fork this Repo.
2. Open up Terminal/Git Bash.
3. Use the command `git clone https://github.com/GITHUB_USER/SpaceShooter`
4. Import the project into eclipse
5. Install the gradle plugin for eclipse if you haven't already: `https://marketplace.eclipse.org/content/gradle-integration-eclipse-44`
5. WIP (Work in Progress)

### For NetBeans
1. Fork this Repo.
2. Open up Terminal/Git Bash.
3. Use the command `git clone https://github.com/GITHUB_USER/SpaceShooter`
4. WIP (Work in Progress)

### To Debug
Change your IDE Build and Run path to ./core/assets so that all of the assets can load in the way libGDX would like them to.
### Commit Code
Once your Fork is ready to be merged with the master, send a pull request to `tsteinholz/SpaceShooter`. Make sure you keep your fork up-to-date to avoid merges with non-necessary merges or conflicts with the master branch.

##Coding Conventions
We follow the [Google Java Style] (https://google-styleguide.googlecode.com/svn/trunk/javaguide.html), All of our code is commented as completely as possible as well as Java Documented if possible or appropriate.

