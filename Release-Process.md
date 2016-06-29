This page will guide the development team with setting up their environment to perform a release.

## Prerequisites 

### Get authorization to Sonatype

To release artifacts you need a Sonatype account with rights. 

- Notify your intentions in the dev-list in advance
- Go to SonaType's Jira https://issues.sonatype.org/
- Get a new account if you do not have one
- Then open an issue asking for access like this one https://issues.sonatype.org/browse/OSSRH-8453

### Configure your GPG keys

The artifacts that are deployed to the central maven repositories need to be signed.  To do this you will need to have a public and private keypair. There is a very good [http://www.sonatype.com/people/2010/01/how-to-generate-pgp-signatures-with-maven/ guide] that will walk you though this.

 - Download and install GPG. GPG2 works as well - just change your maven settings as shown below.  Verify that gpg is working executing gpg --version
 - Execute gpg --list-sigs "your name" && gpg --armor --export "your name" and register your public key at http://pgp.mit.edu/.
 - Add or update your key at https://github.com/mybatis/committers-stuff/blob/master/KEYS

### Configure Maven

Deployments, tags and site are handled by Maven.

- Download and install Maven 3 or higher.
- Set your Sonatype user & password in Maven's settings.xml file. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings>
    <servers>
        <server>
            <id>ossrh</id>
            <username>[your user]</username>
            <password>[your password]</password>
        </server>
    </servers>
</settings>
```

If you are using gpg2, then add this profile to your Maven settings.xml file:

```xml
<profile>
  <id>gpg</id>
  <activation>
    <activeByDefault>true</activeByDefault>
  </activation>
  <properties>
    <gpg.executable>gpg2</gpg.executable>
  </properties>
</profile>
```

### Configure Github

- Generate SHH keys for Github and add them to Github following this [Guide] (https://help.github.com/articles/generating-ssh-keys)

- Add the following server to your Maven settings.xml file.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings>
    <servers>
        <server>
             <id>gh-pages</id>
             <username>[your github id]</username>
        </server>
    </servers>
</settings>
```

### Configure the MyBatis parent pom
If you're stared a new subproject, please use the already configured _parent pom_ to avoid replicate the same meta inf in every project:
```
<parent>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis-parent</artifactId>
    <version>[Latest parent version]</version>
</parent>
```

Even if follows below a guide that illustrates how to simplify the development, please take a look at the source code to see what has been already declared and don't invest time on something already done.

The parent pom defines:

 * the inception year;
 * the organization;
 * the license
 * the issue management;
 * the mailing lists;
 * the developers list;
 * commons useful reporting plugins (not published, but useful during development)
 * commons useful build plugins (everybody agrees the compiler settings is always the same)

Users that intend use the parent pom have to configure the properties below:

 * `findbugs.onlyAnalyze` the package name (usually followed by .`*`) under findbug analysis
 * `clirr.comparisonVersion` the version to compare the current code against, default value is: `${project.version}`

When creating a new subproject, make sure following resources are present at same level of `src` dir:

 * `LICENSE`
 * `NOTICE`

## Release

### Call a Vote

Notify your intention to release a module by sending a mail to the dev list. Let other devs at least three days to check the code and reply. You can go on with the release if nobody has been negative to it.

### Staging the Release

The release plugin for maven is already configured in the MyBatis parent pom file so all you need to do is execute the following two steps to complete the release.  The first step will create the release tag and update the pom with the correct release and snapshot versions.  The second step will sign and deploy the artifacts to the Sonatype open source repository.  This repository is synced every hour to the central Maven repositories.  If you don't supply the optional gpg.passphrase then you will be prompted for it.

 * Change pom versions and tag
``` 
mvn release:prepare
```
 * Upload the artifacts
``` 
mvn release:perform
```

and type the gpg passphrase when prompted. You can also pass your gpg password by adding -Dgpg.passphrase=thephrase.

Now you can checkout the new release or just use the one left over from the release in target/checkout) to make sure that everything is right.

### Promote the relase

- Log into https://oss.sonatype.org/
- Go to Stating repositories and type mybatis in the search textbox. You should see your staging repo.
- Check the artifacts are OK.
- Close the repo.
- Release the repo.

### Upload the zip bundle to Github Releases

- Go to Github releases. You will find there the tag of the new release.
- Edit the tag and attach to it the zip bundle generated by the deploment process.

### Announce the release

- Go www.blogger.com
- Enter a new blog entry annoucing the new version. 
- Add your release notes and at least a link to the Github corresponding milestone.