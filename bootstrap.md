### Install/Setup Software

**git** - _Mac:_ There's already a git executable in /usr/bin. You'll need to run git once to initialize git and all the developer tools you'll need. _Linux:_ ???

**[JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)** - This is pretty much required for all Java development.

On a Mac, if you use Oracle Java, you need to install [Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html).

You need to install these JARs to $JAVA_HOME/jre/lib/security/ If that doesn't work for you, you can search for the existing files at the root of your file system:

    find . -name local_policy.jar

You're replacing `local_policy.jar` and `US_export_policy.jar` in these folders.

**IDE of your choice** - I like [IntelliJ](https://www.jetbrains.com/idea/). Another popular choice is Eclipse.

**Maven** - This is the build system we use. Simplest way to install it is to install [MacPorts](http://www.macports.org/), and then run "sudo port install maven" to install.

**Redis** - Used by Bridge Server as a cache. _Mac:_ "sudo port install redis". Type "redis-server" to start.

**[MySQL Server](https://dev.mysql.com/downloads/mysql/)** - For local testing of SQL stuff. The alternative is to spin up an Amazon RDS instance.
* Note the username and password on install.
* To launch on OS X, go to System Preferences, MySQL, click Start MySQL Server. (Optionally, check/uncheck Automatically Start MySQL Server on Startup.)
* MySQL CLI comes with MySQL Server. To use, add /usr/local/mysql/bin to path. To connect, run "mysql -u (username) -p".
* On your first connect, you'll need to reset your password with "SET PASSWORD FOR '(username)'@'localhost' = PASSWORD('(new password)');"
* Optionally install [MySQL Workbench](https://dev.mysql.com/downloads/workbench/), a GUI for MySQL.

### Initial Setup

Checkout the BridgeServer2 project from GitHub, either using "git clone" or by going through your IDE.

Before Bridge will run, you will need a local `~/BridgeServer2.conf` file with the passwords to the services the application uses (AWS, Stormpath, etc.). This is not in version control. If you work for Sage, contact a team member to get the contents of this file. If you are developing externally, you will need to create accounts and API keys with these external services in order for Bridge to work. See the `src/main/resources/BridgeServer2.conf` file for all the properties that are going to need to be created and set.

You'll also need to add the following 3 config lines:

    hibernate.connection.password = your password here
    hibernate.connection.url = jdbc:mysql://localhost:3306/your-db-name-here
    hibernate.connection.username = your username here

### Bootstrap SQL Database

Run the following queries:

    CREATE TABLE `SharedModuleMetadata` (
      `id` VARCHAR(60) NOT NULL,
      `licenseRestricted` TINYINT NOT NULL DEFAULT 0,
      `name` VARCHAR(255) NULL,
      `notes` TEXT NULL,
      `os` VARCHAR(60) NULL,
      `published` TINYINT NOT NULL DEFAULT 0,
      `schemaId` VARCHAR(60) NULL,
      `schemaRevision` INT UNSIGNED NULL,
      `surveyCreatedOn` BIGINT UNSIGNED NULL,
      `surveyGuid` VARCHAR(36) NULL,
      `version` INT UNSIGNED NOT NULL,
      `deleted` BOOLEAN NOT NULL DEFAULT FALSE,
      PRIMARY KEY (`id`, `version`));

    CREATE TABLE `SharedModuleTags` (
      `id` VARCHAR(60) NOT NULL,
      `tag` VARCHAR(255) NOT NULL,
      `version` INT UNSIGNED NOT NULL,
      INDEX `MetadataKey_idx` (`id` ASC, `version` ASC),
      CONSTRAINT `MetadataKey`
        FOREIGN KEY (`id` , `version`)
        REFERENCES `SharedModuleMetadata` (`id` , `version`)
        ON DELETE CASCADE
        ON UPDATE CASCADE);

### MySQL Auth

To use MySQL auth locally, you'll need to create the following tables in your DB:

    CREATE TABLE `Accounts` (
      `id` VARCHAR(255) NOT NULL,
      `studyId` VARCHAR(255) NOT NULL,
      `email` VARCHAR(255) NULL,
      `phone` VARCHAR(20) NULL,
      `phoneRegion` VARCHAR(2) NULL,
      `phoneVerified` BOOLEAN NULL,
      `emailVerified` BOOLEAN NULL,
      `createdOn` BIGINT NOT NULL,
      `healthCode` VARCHAR(255) NULL,
      `healthId` VARCHAR(255) NULL,
      `modifiedOn` BIGINT NOT NULL,
      `firstName` VARCHAR(255) NULL,
      `lastName` VARCHAR(255) NULL,
      `passwordAlgorithm` ENUM('STORMPATH_HMAC_SHA_256', 'BCRYPT', 'PBKDF2_HMAC_SHA_256', 'STORMPATH_PBKDF2_DOUBLE_HASH') NULL,
      `passwordHash` VARCHAR(255) NULL,
      `passwordModifiedOn` BIGINT NOT NULL,
      `status` ENUM('DISABLED', 'ENABLED', 'UNVERIFIED') NOT NULL DEFAULT 'UNVERIFIED',
      `version` INT UNSIGNED NOT NULL DEFAULT 0,
      `clientData` MEDIUMTEXT NULL,
      `reauthTokenAlgorithm` ENUM('STORMPATH_HMAC_SHA_256', 'BCRYPT', 'PBKDF2_HMAC_SHA_256') NULL,
      `reauthTokenHash` VARCHAR(255) NULL,
      `reauthTokenModifiedOn` BIGINT NULL,
      `timeZone` varchar(6) NULL,
      `sharingScope` ENUM('NO_SHARING', 'SPONSORS_AND_PARTNERS', 'ALL_QUALIFIED_RESEARCHERS') NULL,
      `notifyByEmail` BOOLEAN NULL DEFAULT 1,
      `externalId` VARCHAR(255) NULL,
      `migrationVersion` INT UNSIGNED NOT NULL DEFAULT 0,
      PRIMARY KEY (`id`),
      UNIQUE INDEX `Accounts-StudyId-Email-Index` (`studyId` ASC, `email` ASC),
      UNIQUE INDEX `Accounts-StudyId-Phone-Index` (`studyId` ASC, `phone` ASC),
      UNIQUE INDEX `Accounts-StudyId-HealthCode-Index` (`studyId` ASC, `healthCode` ASC),
      UNIQUE INDEX `Accounts-StudyId-ExternalId-Index` ON Accounts (`studyId` ASC, `externalId` ASC),
      INDEX `Accounts-StudyId-Index` (`studyId` ASC),
      INDEX `Accounts-HealthCode-Index` (`healthCode` ASC))
      CHARACTER SET utf8 COLLATE utf8_unicode_ci;

    CREATE TABLE `AccountAttributes` (
      `accountId` VARCHAR(255) NOT NULL,
      `attributeKey` VARCHAR(255) NOT NULL,
      `attributeValue` VARCHAR(255) NOT NULL,
      PRIMARY KEY (`accountId`, `attributeKey`),
      INDEX `AccountAttributes-AccountId-Index` (`accountId` ASC),
      CONSTRAINT `AccountAttributes-Id-Constraint`
        FOREIGN KEY (`accountId`)
        REFERENCES `Accounts` (`id`)
        ON DELETE CASCADE
    ) CHARACTER SET utf8 COLLATE utf8_unicode_ci;

    CREATE TABLE `AccountConsents` (
      `accountId` VARCHAR(255) NOT NULL,
      `subpopulationGuid` VARCHAR(255) NOT NULL,
      `signedOn` BIGINT NOT NULL,
      `birthdate` VARCHAR(255) NULL,
      `consentCreatedOn` BIGINT NOT NULL,
      `name` VARCHAR(255) NOT NULL,
      `signatureImageData` MEDIUMTEXT NULL,
      `signatureImageMimeType` VARCHAR(255) NULL,
      `withdrewOn` BIGINT NULL,
      PRIMARY KEY (`accountId`, `subpopulationGuid`, `signedOn`),
      INDEX `AccountConsents-AccountId-SubpopGuid-Index` (`accountId` ASC, `subpopulationGuid` ASC),
      INDEX `AccountConsents-AccountId-Index` (`accountId` ASC),
      CONSTRAINT `AccountConsents-Id-Constrant`
        FOREIGN KEY (`accountId`)
        REFERENCES `Accounts` (`id`)
        ON DELETE CASCADE
    ) CHARACTER SET utf8 COLLATE utf8_unicode_ci;

    CREATE TABLE `AccountRoles` (
      `accountId` VARCHAR(255) NOT NULL,
      `role` ENUM('DEVELOPER', 'RESEARCHER', 'ADMIN', 'TEST_USERS', 'WORKER') NOT NULL,
      PRIMARY KEY (`accountId`, `role`),
      INDEX `AccountRoles-AccountId-Index` (`accountId` ASC),
      CONSTRAINT `AccountRoles-Id-Constraint`
        FOREIGN KEY (`accountId`)
        REFERENCES `Accounts` (`id`)
        ON DELETE CASCADE
    ) CHARACTER SET utf8 COLLATE utf8_unicode_ci;

    CREATE TABLE `AccountDataGroups` (
      `accountId` VARCHAR(255) NOT NULL,
      `dataGroup` VARCHAR(255) NOT NULL,
      PRIMARY KEY (`accountId`, `dataGroup`),
      INDEX `AccountDataGroups-AccountId-Index` (`accountId` ASC),
      CONSTRAINT `AccountDataGroups-Id-Constraint`
        FOREIGN KEY (`accountId`)
        REFERENCES `Accounts` (`id`)
        ON DELETE CASCADE
    ) CHARACTER SET utf8 COLLATE utf8_unicode_ci;
    
    CREATE TABLE `AccountLanguages` (
      `accountId` VARCHAR(255) NOT NULL,
      `language` VARCHAR(255) NOT NULL,
      PRIMARY KEY (`accountId`, `language`),
      INDEX `AccountLanguages-AccountId-Index` (`accountId` ASC),
      CONSTRAINT `AccountLanguages-Id-Constraint`
        FOREIGN KEY (`accountId`)
        REFERENCES `Accounts` (`id`)
        ON DELETE CASCADE
    ) CHARACTER SET utf8 COLLATE utf8_unicode_ci;  

    CREATE TABLE `Substudies` (
      `id` VARCHAR(60) NOT NULL,
      `studyId` VARCHAR(60) NOT NULL,
      `name` VARCHAR(255) NULL,
      `version` int(10) unsigned NOT NULL DEFAULT '0',
      `deleted` tinyint(1) DEFAULT 0,
      `createdOn` bigint(20) NOT NULL,
      `modifiedOn` bigint(20) NOT NULL,
      PRIMARY KEY (`id`, `studyId`)
    ) CHARACTER SET utf8 COLLATE utf8_unicode_ci;

    CREATE TABLE `AccountsSubstudies` (
      `studyId` varchar(60) NOT NULL,
      `substudyId` varchar(60) NOT NULL,
      `accountId` varchar(255) NOT NULL,
      `externalId` varchar(255) DEFAULT NULL,
      PRIMARY KEY (`studyId`,`substudyId`,`accountId`),
      KEY `fk_substudy` (`substudyId`,`studyId`),
      KEY `fk_account` (`accountId`),
      CONSTRAINT `fk_substudy` FOREIGN KEY (`substudyId`, `studyId`) REFERENCES `Substudies` (`id`, `studyId`),
      CONSTRAINT `fk_account` FOREIGN KEY (`accountId`) REFERENCES `Accounts` (`id`)
    ) DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

    CREATE TABLE `AccountSecrets` (
      `accountId` VARCHAR(255) NOT NULL,
      `hash` VARCHAR(255) NOT NULL,
      `type` ENUM('REAUTH') DEFAULT 'REAUTH',
      `algorithm` ENUM('STORMPATH_HMAC_SHA_256', 'BCRYPT', 'PBKDF2_HMAC_SHA_256') NOT NULL,
      `createdOn` BIGINT NOT NULL,
      PRIMARY KEY (`accountId`,`hash`),
      CONSTRAINT `fk_account_secrets` FOREIGN KEY (`accountId`) REFERENCES `Accounts` (`id`) ON DELETE CASCADE,  
      INDEX `secrets_idx` (`accountId`, `type`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

    CREATE TABLE `Templates` (
      `guid` varchar(60) NOT NULL,
      `studyId` varchar(255) NOT NULL,
      `templateType` enum('EMAIL_ACCOUNT_EXISTS','EMAIL_APP_INSTALL_LINK','EMAIL_RESET_PASSWORD','EMAIL_SIGN_IN',    'EMAIL_SIGNED_CONSENT','EMAIL_VERIFY_EMAIL','SMS_ACCOUNT_EXISTS','SMS_APP_INSTALL_LINK','SMS_PHONE_SIGN_IN',    'SMS_RESET_PASSWORD','SMS_SIGNED_CONSENT','SMS_VERIFY_PHONE') NOT NULL,
      `name` varchar(255) DEFAULT NULL,
      `description` text,
      `createdOn` bigint(20) unsigned DEFAULT NULL,
      `modifiedOn` bigint(20) unsigned DEFAULT NULL,
      `publishedCreatedOn` bigint(20) unsigned DEFAULT NULL,
      `deleted` tinyint(1) NOT NULL DEFAULT '0',
      `version` int(10) unsigned NOT NULL,
      PRIMARY KEY (`guid`),
      KEY `type_set_idx` (`studyId`,`templateType`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

### Running Bridge

Before running Bridge Server, make sure redis is running (see section above). Then, run "mvn spring-boot:run". This will take about a minute to launch the server and to bootstrap DynamoDB tables.

_NOTE:_ The DDB bootstrapper will by default create your DynamoDB tables (and all other AWS resources) in US West (N Virginia).

### Debugging

Run `mvn spring-boot:run -Drun.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5005"`

This will start the Bridge server running on port 9000 with remote debugging on port 5005 (the default debugging port in most IDEs). For examples of requests to send, see our [API docs](https://developer.sagebridge.org/articles/rest.html). To send raw HTTP requests, use curl, wget, or a tool like [Postman](https://www.getpostman.com/).