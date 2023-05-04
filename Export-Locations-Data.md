# Overview
We are going to add the capability for Business Aps user to export their Locations data and later on directly import them into their instances of our locations plugin.

## Guidlines
1- We should try to export as much possible of info out of their DB to be later on imported into Locations
2- The exported data should be compatible with the import options available within the location plugin

### Implementation

For Locations, data will be fetched from `pois` table along with `app_tabs` only

Here is a table showing the Mapping between their Data tables and the Locations data
| Locations           | BA             | Comments                   |
| :---                |     :---              |          :---              |
| description         | info                  |   make sure to unescape the text. we should store only the `body` since they are returning a complete `HTML document` |
|    title      |       name	|           |
| address  |      address1 + ' ' + address2 | |                           
| formattedAddress | formatted_address | if empty return the following: `address1 address2, city, state zip, country`
|lat		| lattitude |        |
|lng	        | longitude |        |
|subtitle       | website|        |
|listImage | app_tabs.tab_icon_new | |
|categories | app_tabs.tab_label | |



