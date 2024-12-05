Chris Jacobs-Crisioni primarily undertook this task, with our team providing support in specific areas. The approach outlined in Dijkstra and Jacobs-Crisioni (2023) defined the subnational units. We contributed by assisting in developing a functional global road network utilizing OpenStreetMap data.

## Network Model World
To develop a globally navigable road network, we initially obtained the complete OpenStreetMap dataset in .pbf format from www.geofabrik.de for each continent. We imported these datasets into GeoDMS and converted the necessary attributes into the GeoDMS File System Storage (.fss) format. We then sifted through the 'other_tags' field to identify key details such as one-way roads, ferry routes, vehicle accessibility, and maximum speed limits. Using this enhanced dataset, we isolated the network applicable to automobiles. Our subsequent task was to refine this network by eliminating subnetworks, ensuring that all potential origins and destinations could be efficiently connected. To improve processing speed, we iteratively refined the network with a custom algorithm that removed unnecessary junctions, dead ends, duplicate elements, and other non-essential links and nodes.

Additionally, during this project phase, we resolved several other technical challenges, including issues related to coordinate conversion.

## Implement models to project subnational built-up land, population and/or built-up area per capita change.

Marcello Schiavina calculated the projected subnational built-up land and population into the functional areas developed in Task 2.1. He provided these projections in an Excel sheet, which was then imported into the 2BURP model as claims (Figure 2). 

These claim tables were then attached to geographical data of the functional areas to be used in the model and cast into relevant metric units (Figure 3). 
