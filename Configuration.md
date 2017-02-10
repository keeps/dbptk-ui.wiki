## DBVTK Home directory

This is the directory where all the configuration files related to DBVTK are stored. It can be set via the java property `dbvtk.home` or the environment variable `DBVTK_HOME`.

By default this is `<user home directory>/.dbvtk`.

When using a non-default home directory, this is the only java property/environment variable that needs to be set, since DBVTK will fetch the remaining settings from the configuration files in this directory.

For the "easy-setup" solution, `DBVTK_HOME` is set to the `dbvtk-data` directory (which is included in the downloaded ZIP package).

## Files and folders in DBVTK Home

The configuration files need to be added to the folder `<DBVTK home>/config` in order to be picked up by the application. The default configuration can be found at `<DBVTK home>/example-config`. The example configuration files can be copied to `<DBVTK home>/config` and changed in order to override the default options.

The configuration files are:

* `config/dbvtk-viewer.properties`
  * Main DBVTK configuration file
* `config/logback.xml`
  * Logging configuration file
* `config/i18n/ServerMessages<language>.properties`
  * Translations for server side messages

Details on how to change each file is present in the following sections.

Other files present in that directory:

* `log/dbvtk.log`
  * Log for the Database Visualization Toolkit web application
* `lobs/**`
  * Large Object files from the original database. These need to be here in order for LOB downloading to work

## `config/logback.xml`

Please refer to the [logback configuration documentation](https://logback.qos.ch/manual/configuration.html) to configure logging.

## `config/i18n/ServerMessages<language>.properties`

Please read the [translating](Translating) page.

## `config/dbvtk-viewer.properties`

These properties are used to set up authentication and authorization.

The user and permission management is done in **RODA**, therefore the following instructions assume that RODA is set up and accessible. If you want to integrate the DBVTK and RODA (to support DIP creation for SIARD2 databases) you need to use the [roda-dbptk-plugin](https://github.com/keeps/roda-dbptk-plugin).

#### Authentication

*This information will be available in the future*