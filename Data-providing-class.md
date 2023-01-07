DataProvider
-------------------------------
This is the preferred class we use in the App when talking about requesting data or authentication operations. This class is composed by an **_ClientDatabase_** and a **_AppApiClient_** instance and acts as a wrapper for both of them in order to provide a unified class to do it all.



## _ClientDatabase Class_

ClientDatabase class manages and builds an SQLite database this is built using this library <a href="https://pub.dev/packages/sqflite_common_ffi">sqflite_common_ffi</a>, which supports SQLite database construction for Linux and Windows, we currently lack support for Android and iOS which can be achieved by extending with <a href="https://pub.dev/packages/sqflite">sqflite</a>.    

ClientDatabase does the CRUD operations on the SQLite database, this class relies on DBStatements which is a class that condenses all the SQLite statements to perform the read, write, and create operations on the database, to do this DBStatements uses the defined fields at the MeasurementFields and VariableFields classes _(this both only define the column name of the measurements and variables tables respectively)_.    

Variable and Measurement classes are used to save readings from the database into an object we can interact more comfortably in the front-end.


<img title="ClientDatabase UML Diagram" alt="UML diagram of ClientDatabase" src="./.files/ClientDatabase.png" width=75% height=auto style="margin-left: auto;margin-right: auto;">

## _AppApiClient Class_

This class is composed by a Queries object which holds the strings of the queries which should be made to the GraphQL server. In general the AppApiClient is used at log in to authenticate the user and get some initial data of the measured ambient variables, after log in it's only used to make periodic calls to get new measurements. To implement the GraphQL client we used the library <a href="https://pub.dev/packages/graphql_flutter">GraphQL Flutter</a>.

<img title="AppApiClient UML Diagram" alt="UML diagram of AppApiClient" src="./.files/AppApiClientUML.png" width=75% height=auto style="margin-left: auto;margin-right: auto;">
