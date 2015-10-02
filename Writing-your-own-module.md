There is two ways to make contribution to the server side. Either writing your own bundle according to OSGi spec or you 
can also add enhancements to existing code. 
Writing module is the best way to contribute new functionality.
Let's get started with "hello world" module, it could help you understand
the idea and the process more precisely.

## Creating bundle
Create skeleton of the bundle first. You can either copy structure from existing bundle or generate your own.

Filter out from the list the Felix archetype:

`
mvn archetype:generate -Dfilter=osgi-archetype
`
assign the groups and package names. Now you have blank OSGi bundle.

According to OSGi spec the bundle has to provide manifest file. 
You can define content of the manifest at pom.xml as following:

```xml
<build>
	<plugins>
			<plugin>
				<groupId>org.apache.felix</groupId>
				<artifactId>maven-bundle-plugin</artifactId>
				<extensions>true</extensions>
				<version>2.5.0</version>

				<configuration>

					<instructions>

						<Export-Package>fi.uef.caao</Export-Package>
						<Private-Package>!${bundle.namespace}</Private-Package>
						<Import-Package>org.osgi.framework, org.xml.sax, org.xml.sax.helpers,
							org.w3c.dom, javax.xml.namespace, javax.xml.parsers</Import-Package>


						<DynamicImport-Package>
							com.mysql.jdbc.Driver,
							com.mysql.jdbc,
							com.mysql.jdbc.exceptions,
							com.mysql.jdbc.exceptions.jdbc4
						</DynamicImport-Package>

						<Bundle-Name>${project.name}</Bundle-Name>
						<Bundle-SymbolicName>${project.artifactId}</Bundle-SymbolicName>
						<Bundle-Activator>fi.uef.caao.Activator</Bundle-Activator>
						<Bundle-Version>${project.version}</Bundle-Version>

						<Bundle-Vendor>Your name goes here</Bundle-Vendor>
						<Bundle-ContactAddress>zafarella@gmail.com</Bundle-ContactAddress>

						<Bundle-ManifestVersion>2</Bundle-ManifestVersion>
						<Bundle-UpdateLocation></Bundle-UpdateLocation>
						<Bundle-Copyright>Your copyright</Bundle-Copyright>

						<Bundle-Description>${project.description}</Bundle-Description>

						<Bundle-DocURL>${project.organization.url}</Bundle-DocURL>

					</instructions>

				</configuration>
			</plugin>
		</plugins>
	</build>
```

More details on manifest headers and maven plugin can be found at [Bundle Plugin for Maven](http://felix.apache.org/site/apache-felix-maven-bundle-plugin-bnd.html#ApacheFelixMavenBundlePlugin%2528BND%2529-defaultbehavior)

For testing the bundle to run on different containers, we will use [pax runner](https://ops4j1.jira.com/wiki/display/paxrunner/Pax+Runner). This is a maven plug-in allowing you to run the bundle in the containers. It also provides many other functionality. Read the documentation the team provided.
 
Now, when you have the skeleton project let's continue on the parts you will need to know to implement your feature 
within the server.

## Writing code
With generated artifact you will have an `Activator` class which will extend `BundleActivator`.
The functionality 
## Testing
:TODO
