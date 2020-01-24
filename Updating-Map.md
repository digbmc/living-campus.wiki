_For Digital Scholarship staff_

# Prepare data

1. Check over the new data for issues
    * ensure that lat/long is not blank (input 0 if no data is provided)
    * ensure each line of data has a unique donation_id
    * ensure that img_src matches donation_id
    * ensure there are values in the icon and state_champ fields

1. Download spreadsheet as CSV

1. Use an online csv to geojson converter, ensuring that 0's in lat/long are retained

# Back up data in Github

1. Check out a branch of the digbmc/livingcampus repository
1. Add any photos (once appropriately processed) to the image folder

1. Replace appropriate lines of the lc-data.csv and lc-data.geojson files

1. Create a pull request to submit your changes

1. From the digbmc/livingcampus repo, approve the pull request

1. Download copies of the updated images, csv, and geojson files

# Updating live map

1. Upload updated images, lc-data.csv, and lc-data.geojson files to digitalscholarship.brynmawr.edu/livingcampus via SFTP or SSH