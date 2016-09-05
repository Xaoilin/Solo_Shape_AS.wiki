Welcome to the Solo_Shape_AS wiki!

# Setting up LibGDX
Import the project into Eclipse as a Gradle project

# Gradle
To change version: Go to Gradle > Wrapper > Gradle-Wrapper.properties and change the distribution URL to a different version.

To add dependencies in build.gradle: go to the dependencies for your project in build.gradle and add a compile line such as the one below:

// https://mvnrepository.com/artifact/com.badlogicgames.gdxpay/gdx-pay
compile group: 'com.badlogicgames.gdxpay', name: 'gdx-pay', version: '0.10.2'

For HTML Projects Add the inheritance to GdxDefinition.gwt.xml and GdxDefinitionSuperdev.gwt.xml:

<inherits name='aurelienribon.tweenengine'/>

Then go to Eclipse and right click your gradle project and go to Gradle > Refresh Gradle Project to see the dependencies have been added.