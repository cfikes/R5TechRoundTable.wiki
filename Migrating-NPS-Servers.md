# NPS Migration Steps

1. Logon to your source NPS server
2. Open the NPS admin console
3. Cleanup the existing NPS server. Remove unused rules.
4. Right click the NPS server and select "export configuration"
    1. Tick "I am aware that i am exporting all shared secrets"
    2. Enter a filename to export (Example NPSExport.xml)
5. Logon to the destination NPS server
6. Copy the NPSExport.xml file you created in step 4.ii to the local server
    1. Right click the NPS server and select "import configuration"
    2. Select the exported file - e.g. NPSExport.xml
7. Right click the NPS server and select "Register Server in Active Directory" 
8. This does not migrate SQL logging settings. If you are using SQL for NPS logging, at this stage, you should manually copy over the settings from your 
source to destination server
9. When you are ready to migrate
    1. If you are migrating to a completely new NPS server with a different IP address
            1. Update one client device to use the new name or IP
            2. Test
            3. Once the first one is successful, migrate the remaining.
            4. Once complete and verified working, stop and disable the NPS service on the "old" server
    2. If you are reusing the IP Address
            1. Update one client device to use the new name (Ignore if they only use IP)
            2. Test
            3. Once the first one is successful, migrate the remaining.
            4. Once complete and verified working, stop and disable the NPS service on the "old" server
