## DBVTK Home directory

This is the directory where all the configuration files related to DBVTK are stored. It can be set via the java property `dbvtk.home` or the environment variable `DBVTK_HOME`.

By default this is `<user home directory>/.dbvtk`.

When using a non-default home directory, this is the only java property/environment variable that needs to be set, since DBVTK will fetch the remaining settings from the configuration files in this directory.

## Files and folders in DBVTK Home

The configuration files should be added to the folder `<DBVTK home>/config`. The default configuration can be found at `<DBVTK home>/example-config`. The example configuration files can be copied to `<DBVTK home>/config` and changed in order to override the default options.

* `config/dbvtk-viewer.properties` &mdash; Main DBVTK configuration file
* `config/logback.xml` &mdash; Logging configuration file
* `config/i18n/ServerMessages<language>.properties` &mdash; Translations for server side messages

## dbvtk-viewer.properties

WIP

## logback.xml

Please refer to the [logback configuration documentation](https://logback.qos.ch/manual/configuration.html) to configure logging.

## ServerMessages<language>.properties

Please read the [translating](../Translating) page.