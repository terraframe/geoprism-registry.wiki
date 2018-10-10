# Requirements
*  postgres 9.5+ with PostGIS 2.2+
*  Eclipse
*  Node js and node package manager (npm). Make sure the executable is on the PATH of your eclipse (if you have issues on Linux don't run Eclipse from the quickstart launcher)

# Instructions
1. Pull the geoprism-geo-registry project as well as the Geoprism projects. Make sure they're siblings on the filesystem. Make sure you are using the geoprism [runway-v2] branch and the geoprism-geo-registry [master] branch.
2. Add your IP to the firewall to access Terraframe's Nexus server **(TODO: shouldn't be required)**
3. Maven eclipse plugins?
4. Put your postgres root credentials into georegistry-server/pom.xml
5. Make sure database.port is correct in georegistry-server/src/main/resources/runwaysdk/server.properties
6. Run the patch clean launch in geoprism-geo-registry/launches
7. Run the cargo-run-debug launch
8. You should have a server available at https://localhost:8443/georegistry