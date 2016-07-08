For end users
=============

If you've been sent here by a manual on how to install some other mod, this section is your one.

In order to install the GuiLib library (probably as a dependency for another mod), first downloading the actual GuiLib mod from the [official download page](https://quartercode.com/dl/projects/details?projectId=Unrated%20GuiLib). Make sure that you download the `main` JAR and **not** the `dev` one! Then, just drop the downloaded JAR into your `mods/` folder, restart Minecraft, and you're ready to go!

For developers
==============

If you want to use GuiLib as a dependency in your mod, this section is for you. Effectively, you just have to add the GuiLib `dev` JAR to your classpath during compile time. Below are some explanations for different build systems.

Gradle
------

If you build with Gradle — and you probably do that, at least if you know what `build.gradle` means — you just have to add a dependency to that very `build.gradle` file. First, add the Maven repository which houses the GuiLib JARs:

        repositories {
            ...
            maven {
                name = 'quartercode'
                url = 'http://repo.quartercode.com/content/groups/public/'
            }
        }

If you don't already have such a top-level `repositories` block in your build file, simply add it anywhere you think it fits. Note, however, that you should not confuse this block with the `repositories` block inside the `buildscript` section!

As a second step, add the actual GuiLib dependency to your `build.gradle` file:

        dependencies {
            ...
            compile 'de.unratedfilms:guilib:VERSION:dev'
        }

Once again, if you don't already have such a top-level `dependencies` block, simply add it anywhere you think it fits. And again, make sure to not confuse this block with the `dependencies` block inside the `buildscript` section!

Now, just refresh your Gradle project, and you're ready to go!

Maven
-----

If you decided to use Maven instead of Gradle, you're probably a bit more advanced. Therefore, this description will be short and to the point.

First, add the Maven repository which houses the GuiLib JARs to the `pom.xml` of your Maven project:

        <repositories>
            ...
            <repository>
                <id>quartercode-repository</id>
                <name>QuarterCode Repository</name>
                <url>http://repo.quartercode.com/content/groups/public/</url>
            </repository>
        </repositories>

As a second step, add the actual GuiLib dependency to your `pom.xml` file:

        <dependencies>
            ...
            <dependency>
                <groupId>de.unratedfilms</groupId>
                <artifactId>guilib</artifactId>
                <version>VERSION</version>
                <classifier>dev</classifier>
                <scope>provided</scope>
            </dependency>
        </dependencies>

Now, just refresh your Maven project, and you're ready to go!

Manual
------

If you don't use any build system at all — and you should use one, but that's another story —, just download the GuiLib `dev` JAR file from the [official download page](https://quartercode.com/dl/projects/details?projectId=Unrated%20GuiLib) and manually add it to your classpath.