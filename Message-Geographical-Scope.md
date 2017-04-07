The **Message Geographical Scope (MGS)** determines the coverage area of a TMC service. It is implemented as a set of flags, of which one or more can be set:

* **International (I)**: little relevance in practice, as technical constraints limit TMC messages to locations from one [[Location Table]], which is in turn bound to a [[Country Code]] and has only limited capacity for locations outside that country.
* **National (N)**: entire road network of a country
* **Regional (R)**: region within a country
* **Urban (U)**