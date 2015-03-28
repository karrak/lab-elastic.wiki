Create a Linux VM from any open source distributions. I am using Oracle Linux 6.

## Create User
Create a user called elastic with group elastic
`useradd --user-group elastic`

Check the user 
`id elastic`

Set password
`passwd elastic`

Add user to shudders list
`visudo`
Find the row `root    ALL=(ALL)       ALL` and add the following line
`elastic ALL=(ALL)       ALL`