Table of Contents
=================

  * [Introduction](#introduction)
  * [Configuration](#configuration)

#Introduction

Smartmet engine geonames (geoengine) provides location services for other services. It resolves the location information for coordinates and vice versa.

The architecture of the Smartmet Server is given in the figure below.


![](images/smartmet_server_schematic_dia.png)

Geoengine provides shared access to the location database in the
Smartmet server. The location database is a PostGIS database and it is
based on <a href="http://www.geonames.org">the Geonames</a>, a
geographical database that covers all countries and contains over
eleven million placenames that are available for download free of
charge. The location database has to be synced with the 
the Geonames database from  time to time.

#Configuration

The configuration file consists of the configuration of
several parameters that are needed for specifying the location
services. These parameter include the following:

* Station names

This configuration states whether  the station names should be splittable into words or not. For example,
<pre><code>
remove_underscores = true;
</code></pre>

* Locale

Locale defines the user's  region and the format for the specification of language.  <a href="https://gcc.gnu.org/onlinedocs/libstdc++/manual/localization.html">This link</a> gives the GNU document on locale for C and C++. In the configuration file, we can specify for example the locale for  Finnish language and Finland region  as 
<pre><code>
locale = "fi_FI.UTF-8";
</code></pre>
Using  en_US would mean the characters Ä and A would be considered equivalent. The language used affects the autocomplete feature.

* maxdemresolution for the data

<pre><code>
maxdemresolution = 0;
</code></pre> 
The setting of 0 meters allow highest possible resolution.  Do not use too high resolution data to avoid page faults

* LandCover data directory
<pre><code>
landcoverdir = "directory_name";
</code></pre> 

* Database settings
 
Do NOT use the full name, use the alias only
because different networks use different full host names but the same alias.

<pre><code>
database:
{
        host     = "localhost";
        user     = "username";
        database = "databasename";
        pass     = "password";

};

</code></pre>

* Cache Maximum size
<pre><code>
cache:
{
       max_size        = cache size in bytes;
};

</code></pre>

* Priorities


Priorities specify the priorities of countries, priorities of areas within a country, priorities of features and priorities of country specific features.


