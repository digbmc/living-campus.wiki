# Hiding Items with 0,0 Lat/Long

To hide trees and objects without known coordinates and remove them from the search index, uncomment code in index.html for each layer (objects, trees, champs). For the objects and trees layers, uncomment code block that begins with "Makes items without coordinates unsearchable" and "Only display marker if the lat, long doesn't include 0." Then comment out the original index declaration and:

`layer.bindPopup(popup),`  
`layer.setIcon(treeIcon)`

For the champs layer, there is no index (since champs are included in the trees index), so you only need to uncomment/comment out the section that binds the popup and sets the icon. 