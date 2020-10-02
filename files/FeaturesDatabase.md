---
title: FeaturesDatabase
permalink: /FeaturesDatabase/
---

### Features database

*A feature is a measurement of a molecular structure that is represented geometrically. Examples include the properties measured by components of Rosetta's ScoreFunctions such as torsion angles, hydrogen bond distances and angles. More complicated examples include the volume of voids or radial density distributions.* [1](https://wiki.rosettacommons.org/index.php/FeaturesScientificBenchmark)

Rosetta can be built with database functionality which allows output of features information to a database. The advantage to using this functionality is that the structural information is captured in a canonical (per SVN revision) format which can both enable you to more easily share the data and work with it in a structured format. Rosetta uses the CppDB database interface. As of revision 47732, the supported database formats are MySQL and sqlite3. PostgreSQL and ODBC Bridge support may follow.

SQLite versus MySQL
-------------------

sqlite3 support should work in a typical Rosetta build so you do not need a separate build step to get started. SQLite stores a database in one cross-platform file. This differs from the client/server mechanism of other database management systems such as MySQL. This may be more or less beneficial depending on your use case. SQLite is also quick to set up and test for rapid prototyping or a single-user environment. However, it does not scale well and lacks user permissions so is not particularly applicable for a multi-user environment. SQLite is ACID-compliant but lacks some properties of other DMBSs such as domain integrity (type checking/enforcement). You can read more [here](http://en.wikipedia.org/wiki/SQLite).

One argument for using MySQL instead of SQLite is the client/server architecture which allows you to serve data across a network with password-protected access control. The MySQLdb Python library is poorly documented but there are plenty of examples of the web and working examples in our lab's code repository. It scales better than SQLite for large projects. If need be, multiple MySQL databases can be dumped into a single file and reloaded on another machine. One issue with MySQL and Rosetta is that at present it is not straightforward to build static Rosetta binaries with MySQL support (see below).

Building Rosetta for database connectivity
------------------------------------------

sqlite3 support should work in a typical Rosetta build so you do not need a separate build step to get started.

To build dynamically linking binaries with MySQL support, use the mysql extras flag:

`./scons.py bin mode=release extras=mysql`

Note that you cannot easily create static binaries with MySQL *i.e.* the following will be problematic:

` ./scons.py bin mode=release extras=mysql,static`

Create a database on the target machine:

` mysql -u `<username>` -p`
` > CREATE DATABASE rosetta_features;`
` > GRANT ALL ON rosetta_features.* TO 'username'@'localhost';`

or e.g.

` > GRANT ALL ON rosetta_features.* TO 'username'@'127.0.0.1';`

./format_converter.mysql.linuxgccrelease -database ~/rosetta/rosetta_database/ -in:<file:s> 130L.pdb -inout:database_mode mysql -mysql:host localhost -mysql:user kortemmelab -mysql:password “r2(\#J}(K” -mysql:port 3306 -out:use_database -inout:database_filename rosetta_features -ignore_unrecognized_res