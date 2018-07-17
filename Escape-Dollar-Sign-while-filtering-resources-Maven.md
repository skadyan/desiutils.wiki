```xml
<properties>
	<dollarSign>\$</dollarSign>
	<maven.resources.escapeString>\</maven.resources.escapeString>
</properties>
<build>
	<resources>
		<resource>
			<directory>src/main/resources</directory>
			<filtering>true</filtering>
		</resource>
	</resources>
</build>
```

---

F.g. You have defined a variable `@env.key@` in your resource file, say - `applicationContext.xml` with defined value `'${user.name}'` under profile tag in your `pom.xml`. 

```xml
<profiles>
	<profile>
		<id>test</id>
		<activation>
			<activeByDefault>true</activeByDefault>
		</activation>
		<properties>
			<env.key>${dollarSign}{user.name}</env.key>
		</properties>
	</profile>
</profiles>
```
