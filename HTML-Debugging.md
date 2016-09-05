# Running HTML

For every package you have in your 'core' project you need to create another 'example.gwt.xml' file with the following format:

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE module PUBLIC "-//Google Inc.//DTD Google Web Toolkit trunk//EN" "http://google-web-toolkit.googlecode.com/svn/trunk/distro-source/core/src/gwt-module.dtd">
<module>
	<source path="com/xaoilin/soloshape" />
</module>

Saving the document as the package name and editing the source path appropriately. You then need to go to your 'HTML' folder and edit the GdxDefinition.gwt.xml file to inherit the above package such as:

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE module PUBLIC "-//Google Inc.//DTD Google Web Toolkit trunk//EN" "http://google-web-toolkit.googlecode.com/svn/trunk/distro-source/core/src/gwt-module.dtd">
<module rename-to="html">
	<inherits name='com.badlogic.gdx.backends.gdx_backends_gwt' />

	<inherits name='SSGame' />
	<inherits name='aurelienribon.tweenengine'/>
	<inherits name='com.badlogic.gdx.pay'/>
	<inherits name='SSHelpers'/>
	<inherits name='Screens'/>
	<inherits name='TweenAccessors'/>
	<entry-point class='com.xaoilin.soloshape.client.HtmlLauncher' />
	
	<set-configuration-property name="gdx.assetpath" value="../android/assets" />
</module>

Then you run gradlew html:superDev to run your HTML project