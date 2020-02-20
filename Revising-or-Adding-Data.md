_For Staff and Students Contributing Data_

To request access to the shared Google spreadsheet "lc-data," email digitalscholarship@bmc.

# Update data

The following is a guide to the Living Campus data fields with examples:
* **donation_id** (required) a unique, sequential number for each tree or object (e.g. 157)
* **img_src** (optional) a unique name for the object or tree that matches the donation_id  (e.g. LC_157.png) Please see [Processing Images](https://github.com/digbmc/living-campus/wiki/Processing-Images) for more information about how to prepare images for use on the site. 
* **item** (required) a name or description of the object or tree 
    * if object, a brief description of the object (e.g. “Moveable Bench”)
    * if tree, include the common name followed by the scientific name in parenthesis (e.g. Japanese Maple (Acer palmatum))
* **donor_id** (optional) if known, the person or group who donated the object or tree (e.g. Class of 1931)
* **dedi_id** (optional) if present, the dedication of the object or tree (e.g. Alice Turner '60)
* **inscription** (optional) if present, the inscription on the object or tree placard (e.g. In Memory of Katharine Gribbel Carter, Class of 1934). If the inscription is multiple lines, include the HTML element `<br>` where you wish the line to break. (e.g. McBride Gateway `<br>` In Memory of Katharine Elizabeth McBride `<br>` President of Bryn Mawr College 1942-1970 )
* **lat** (required) the latitude of the object to the sixth decimal point if possible. Enter 0 if unknown. (e.g. 40.024854)
* **lon** (required) the longitude of the object to the sixth decimal point if possible. Enter 0 if unknown. (e.g. -75.314915)
* **icon** (required) what icon should be used as a marker on the map - options are “object” or “tree” (e.g. tree)
* **state_champ** (required) whether this tree is listed as a state champion. Enter “no” if it is not a state champion, if it is unknown, or if it is an object. 
* **arbor_note** (optional) used by the Associate Director for Grounds to associate the data entry with a private database. Only the Associate Director for Grounds should update this number. 

# Notify Digital Scholarship Staff of Updates

When data is updated and ready to be loaded into the map, the staff member or student who entered the data should notify digitalscholarship@bmc. If any photos have been added, those photos should also be emailed at this time, clearly labeled to coincide with their unique donation_id.
