##

[maven doc](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html) gives your the  details on dependency management. I was interested know how exactly the conflict resolution is done in maven project. Simple:

* If your app depends on, let's say A, maven will first try to find in your local repo, if not found, will try to find from the repositories listed in your pom.xml and settings.xml if not found, will try to find from central repository listed in super pom. Finally error out if not found.

* 