#Introduction

Smartmet engine geonames (geoengine) provides location services for other services. It resolves the location information for coordinates and vice versa.

The architecture of the Smartmet Server is given in the figure below.


![](images/smartmet_server_schematic_dia.png)

Geoengine provides shared access to the location database in the
Smartmet server. The location database is a PostGIS database and it is
based on <a href="http://www.geonames.org/"> the Geonames /a>, a
geographical database that covers all countries and contains over
eleven million placenames that are available for download free of
charge. The location database in the Smartmet server is synced from
the Geonames database once per day.

#Configuration
The configuration file consists of the configuarion of many parameters such as
*  specifying the station names
   whether the station names should be splittable into words or not, language to be considered in specifying the name, for example, using  en_US would mean
Ä and A would be considered equivalent. The language used affects the autocomplete feature.
*  max resolution for the data
   0 meters = allow highest possible resolution.  Do not use too high resolution data to avoid page faults

* LandCover data
landcoverdir = "/smartmet/share/gis/rasters/globcover";

* Database settings. 
Do NOT use the full name, use the alias only
because different networks use different full host names but the same alias.

<pre><code>
database:
{
        host     = "localhost";
        user     = "fminames_user";
        database = "fminames";
        pass     = "#6xXwCGTac";

        // For quick memory leak tests with valgrind:
        where:
        {
        //       geonames = "keyword='synop_fi'";
        }

};

</code></pre>

* Cache Maximum size
<pre><code>
cache:

{
       max_size        = 10000000;
};

</code></pre>

*  Priorities
<pre><code>

priorities:
{
   // Divide population to get score

   populations:
   {
      FI = 2000;        // Finland
      AX = 2000;        // Aland
      EE = 10000;       // Estonia
      SE = 20000;       // Sweden
      NO = 20000;       // Norway
      DK = 20000;       // Denmark
      default = 100000;
      US = 100000;      // USA. 300000 would be too large!
      MX = 108000;      // Mexico
      JP = 128000;      // Japan
      RU = 142000;      // Russia
      NG = 155000;      // Nigeria
      BD = 162000;      // Bangladesh
      PK = 167000;      // Pakistan
      BR = 200000;      // Brazil
      ID = 230000;      // Indonesia
      IN = 1200000;     // India
      CN = 1300000;     // China
   };
</code></pre>

 *  Feature priorities
<pre><code>

 {
        default = "default_features";
        FI      = "FI_features";
   };

   default_features:
   {
        PPLC    = 35;
        SKI     = 28;
        PPLA    = 25;
        PPLG    = 25;
        PPLA2   = 25;
        PPLA3   = 25;
        PPL     = 20;
        ADM2    = 20;   # we do not know which ones are municipalities around the world
        ADM3    = 20;
        PPLX    = 19;
        ADMD    = 14;
        ISL     = 12;
        POST    = 10;
        default = 0;
   };
</code></pre>

* Country specific features
<pre><code>
FI_features:

   {
        PPLC    = 35;
        SKI     = 28;
        PPLA    = 25;
        PPLG    = 25;
        PPL     = 20;
        PPLA2   = 20;
        PPLA3   = 20;
        PPLX    = 19;
        ISL     = 12;
        POST    = 10;
       ADM1    = 0;    # Åland municipalities
        ADM2    = 0;    # Obsolete category in Finland (only Åland is ADM2)
        ADM3    = 2;    # Finland municipalities
        ADMD    = 1;
        default = 0;
   };
</code></pre>


  *  Areas
<pre><code>

   areas:
   {
        Helsinki = 2;
        Espoo    = 1;
        Vantaa   = 1;
        Turku    = 1;
        Tampere  = 1;
        Oulu     = 1;
        default  = 0;
   };
</code></pre>

  * Countries
<pre><code>

   countries:
   {
        FI = 15;
        AX = 15;
        SE = 12;
        NO = 10;
        DK = 10;
        EE = 9;
        default = 0;
   };

</code></pre>
