Scholar 4.0 Release Tasks

Pre Deploy
- 	Verify Checksums in Scholar/Fedora with fixity rake tasks in hyrax. (Production Scholar)
- 	List of collections that have added avatars
- 	Manifest Works, Users, Collections, …..
- 	Consider strategy for making production unavailable to public during upgrade.
- 	Update bamboo deploy scripts
- 	Security and Accessibility Scans
- 	Communications to users
- 	Change Management
	
Post Deploy

-      Server : ruby upgrade,  fits upgrade,   
-      Install database migrations : rails Hyrax:install migrations rails db:????
-  Collection Type task that creates a default collection type.
-      Collection Type task to add collection type and permissions to collections. 
-      Flip Private Files to Hidden.
-      Set Featured content (Collection, Researcher, Work)