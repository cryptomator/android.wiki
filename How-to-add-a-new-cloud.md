### ⚠️ WIP

# General

We're moving step by step our code base from Java to Kotlin. Because of this please write all new code in Kotlin and migrate old code you have to change anyway to Kotlin as well.

Dropbox cloud is currently the best template for implementing a new cloud.

If there is the option, use OkHttp for web requests.

# Cloud access

Implement [CloudNode](https://github.com/cryptomator/android/blob/develop/domain/src/main/java/org/cryptomator/domain/CloudNode.java), [CloudFolder](https://github.com/cryptomator/android/blob/develop/domain/src/main/java/org/cryptomator/domain/CloudFolder.java) and [CloudFile](https://github.com/cryptomator/android/blob/develop/domain/src/main/java/org/cryptomator/domain/CloudFile.java) in a new created package in [data/src/main/java/org/cryptomator/data/cloud/](https://github.com/cryptomator/android/tree/develop/data/src/main/java/org/cryptomator/data/cloud).

Implement [InterceptingCloudContentRepository](https://github.com/cryptomator/android/blob/develop/data/src/main/java/org/cryptomator/data/cloud/InterceptingCloudContentRepository.java) in the new created package which handles the requests against the cloud:
```java
...
boolean exists(NodeType node);
List<? extends CloudNode> list(DirType folder);
DirType create(DirType folder);
DirType move(DirType source, DirType target);
...
```

Implement [CloudContentRepositoryFactory](https://github.com/cryptomator/android/blob/develop/data/src/main/java/org/cryptomator/data/repository/CloudContentRepositoryFactory.java) in the new created package which instantiates the implemented `InterceptingCloudContentRepository`.

Add the implemented `CloudContentRepositoryFactory` to the injected factories in [CloudContentRepositoryFactories](https://github.com/cryptomator/android/blob/develop/data/src/notFoss/java/org/cryptomator/data/cloud/CloudContentRepositoryFactories.java).

Extended the [CloudType](https://github.com/cryptomator/android/blob/develop/domain/src/main/java/org/cryptomator/domain/CloudType.java) enum.

If API keys are required to access the cloud create a new entry in [build.gradle](https://github.com/cryptomator/android/blob/24651e90953f0966f2d4c3cbf134955bda0313bb/data/build.gradle#L34-L42) and access it using `BuildConfig.VARIABLE_NAME`.

# Database

Increase the database version in [build.gradle](https://github.com/cryptomator/android/blob/24651e90953f0966f2d4c3cbf134955bda0313bb/data/build.gradle#L77)

Write the update script in [data/src/main/java/org/cryptomator/data/db/](https://github.com/cryptomator/android/tree/develop/data/src/main/java/org/cryptomator/data/db) which should contains something like this:

```kotlin
Sql.insertInto("CLOUD_ENTITY") //
      .integer("_id", 4) // (increase this number)
      .text("TYPE", CloudType.LOCAL.name) //
      .text("ACCESS_TOKEN", null) //
      .text("WEBDAV_URL", null) //
      .text("USERNAME", null) //
      .text("WEBDAV_CERTIFICATE", null) //
      .executeOn(db)
```

Add this update script to the [DatabaseUpgrades](https://github.com/cryptomator/android/blob/develop/data/src/main/java/org/cryptomator/data/db/DatabaseUpgrades.java) singleton.

# Authentication

Implement [AuthStrategy](https://github.com/cryptomator/android/blob/24651e90953f0966f2d4c3cbf134955bda0313bb/presentation/src/foss/java/org/cryptomator/presentation/presenter/AuthenticateCloudPresenter.kt#L326-L329) for the cloud in the `AuthenticateCloudPresenter` and add it to the list of [auth strategies](https://github.com/cryptomator/android/blob/24651e90953f0966f2d4c3cbf134955bda0313bb/presentation/src/foss/java/org/cryptomator/presentation/presenter/AuthenticateCloudPresenter.kt#L44).

Please make sure to encrypt the password or better the oauth token before storing it in the database using `encrypt(authToken)`.

# UI

Create icons of the cloud in the scheme `cloud_type_yourcloud.png` and `cloud_type_yourcloud_large.png` in [presentation/src/main/res/drawable-*](https://github.com/cryptomator/android/tree/develop/presentation/src/main/res).

Add the name of the cloud to the default [strings.xml](https://github.com/cryptomator/android/blob/24651e90953f0966f2d4c3cbf134955bda0313bb/presentation/src/main/res/values/strings.xml#L37-L43).

Extend the enum [CloudTypeModel](https://github.com/cryptomator/android/blob/develop/presentation/src/main/java/org/cryptomator/presentation/model/CloudTypeModel.kt) with the new Cloud together with the created icons and string.