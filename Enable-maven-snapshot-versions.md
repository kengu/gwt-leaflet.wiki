If you want use snapshot versions, refer to the [snapshot repository](https://oss.sonatype.org/content/repositories/snapshots/org/discotools/gwt/leaflet/) with this configuration in `settings.xml` (recommended) og `pom.xml` (not recommended):
```xml
    <repositories>
        <repository>
            <id>sonatype-nexus-snapshots</id>
            <name>Sonatype OSS Snapshot Repository</name>
            <url>http://oss.sonatype.org/content/repositories/snapshots</url>
            <releases>
              <enabled>false</enabled>
            </releases>
            <snapshots>
              <enabled>true</enabled>
            </snapshots>
        </repository> 
    </repositories>
```

### Reference
[Repository Configuration in settings.xml](http://www.sonatype.com/books/mvnref-book/reference/appendix-settings-sect-details.html#appendix-settings-sect-settings-repository)