# Bugs
## Android Bugs
### (libGDX android in eclipse) unable to instantiate activity ComponentInfo

Right click on the android project and click properties -> Java Build Path -> Order and Export, and tick all the boxes.

Clean the project and rebuild.

The error comes when switching from different android API's in eclipse.

Also usually this happens on a new libGDX project when you don't have the default Android SDK (mine was 19 which I don't have), which is fixed by Project -> properties -> Android, and select the build target.

Always clean the project after making these changes.

The above two issues are ones I am always coming across with libGDX and Eclipse, either when importing a project, just setting a new one up or when I'm reinstalling Android SDK's.

### Failed to run at Purchase Observer in core

Add gdx-pay-android jars to your android folder

### Failed to Export, Proguard returend with error code 1

In this case there were Warnings such as "Warning: com.google.common can't find referenced class javax.annotation.Nullable"
Since this is a relatively harmless warning but is still preventing the export from completing, you only need to add this line to proguard to ignore it:
-dontwarn javax.annotation.Nullable

### No ClassDefFound

Export all jar files by:Right click on the android project and click properties -> Java Build Path -> Order and Export, and tick all the boxes.

### Unable to start activity ComponentInfo: java.lang.NullPointerException

There is a problem with the OnCreate method in Android

### Multiple dex files - conversion to dalvik format failed

That happens when you define the same class (with same path) twice. In this case the class is:

Multiple dex files define Lcom/badlogic/gdx/Application$ApplicationType;
Which is in the Libgdx core jar.

So 2 possible escenarios:

You created your project manually and added the jar in your build path twice.
You created your project using Gradle and you mistakenly added the jar as a dependency twice:

	project(":core") {
	    apply plugin: "java"

	    dependencies {
	        compile "com.badlogicgames.gdx:gdx:$gdxVersion"
	        compile "com.badlogicgames.gdx:gdx:$gdxVersion" <--
	        compile "com.badlogicgames.gdx:gdx-freetype:$gdxVersion"
	    }
	}
So, just delete the cloned dependency, or fix your build path to not add the jar twice. (You can always remake the project and copy your old code though).