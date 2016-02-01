# Changelog #

### TBD ###
  * Enhancement - [Issue 140](/jakepaulus/collate-network/issues/140) - Paginate subnets list
  * Enhancement - [Issue 142](/jakepaulus/collate-network/issues/142) - Don't calculate utilization on /30 subnets
  * Bug Fix - [Issue 141](/jakepaulus/collate-network/issues/141) - Bad documentation link on bulk upload page
  * Bug Fix - [Issue 143](/jakepaulus/collate-network/issues/143) - Cannot delete user
  * Bug Fix - [Issue 145](/jakepaulus/collate-network/issues/145) - Stale Hosts and Discovered Hosts links in Control Panel are incorrect
  * Bug Fix - [Issue 146](/jakepaulus/collate-network/issues/146) - Subnet search in Allocate Subnet is broken
  * Bug Fix - [Issue 147](/jakepaulus/collate-network/issues/147) - Static IP Search yields no results when broadcast address is used as search input with a mask
  * Bug Fix - [Issue 149](/jakepaulus/collate-network/issues/149) - cron jobs fail to start when pwd isn't the script directory

### 2.4 ###
  * Enhancement - [Issue 115](/jakepaulus/collate-network/issues/115) - Tidied up HTML and implemented HTML5 client-side input validation
  * Enhancement - [Issue 129](/jakepaulus/collate-network/issues/129) - Enhancements to install.php
  * Enhancement - [Issue 132](/jakepaulus/collate-network/issues/132) - Move to PDO_MySQL to replace ext/mysql
  * Enhancement - [Issue 138](/jakepaulus/collate-network/issues/138) - Need better error for acl validation
  * Enhancement - [Issue 139](/jakepaulus/collate-network/issues/139) - Stop logging "Static IP Reservation form accessed"
  * Bug Fix - [Issue 130](/jakepaulus/collate-network/issues/130) - Advanced searches with date selection are broken
  * Bug Fix - [Issue 133](/jakepaulus/collate-network/issues/133) - PHP Warning: calling date() without setting the default time zone
  * Bug Fix - [Issue 135](/jakepaulus/collate-network/issues/135) - Bulk import should handle empty rows
  * Bug Fix - [Issue 136](/jakepaulus/collate-network/issues/136) - Bulk import fails on block with no ip range
  * Bug Fix - [Issue 137](/jakepaulus/collate-network/issues/137) - Subnet search with full mask fails

### 2.3 ###
  * Enhancement - [Issue 123](/jakepaulus/collate-network/issues/123) - static search with no results should return subnet search result
  * Bug Fix - [Issue 118](/jakepaulus/collate-network/issues/118): stale scan toggle button should not show a plain-text error when not authorized
  * Bug Fix - [Issue 120](/jakepaulus/collate-network/issues/120): Add acl broken in firefox
  * Bug Fix - [Issue 122](/jakepaulus/collate-network/issues/122): Block name update should be case-sensitive
  * Bug Fix - [Issue 124](/jakepaulus/collate-network/issues/124): Logs don't truncate
  * Bug Fix - [Issue 126](/jakepaulus/collate-network/issues/126): Update documentation link

### 2.2.1 ###
  * Bug Fix - [Issue 116](/jakepaulus/collate-network/issues/116): block search sorting is broken
  * Bug Fix - [Issue 117](/jakepaulus/collate-network/issues/117): User edit button is broken

### 2.2 ###
  * Enhancement - [Issue 97](/jakepaulus/collate-network/issues/97): Support redundant LDAP servers
  * Enhancement - [Issue 102](/jakepaulus/collate-network/issues/102): You can now disable stale scan for a whole subnet
  * Enhancement - [Issue 109](/jakepaulus/collate-network/issues/109): Subnet searches for a single IP address will show the parent subnet as a result
  * Enhancement - [Issue 111](/jakepaulus/collate-network/issues/111): Make blocks nestable
  * Enhancement - [Issue 112](/jakepaulus/collate-network/issues/112): Settings changes now have more discreet feedback on success or failure
  * Bug Fix - [Issue 100](/jakepaulus/collate-network/issues/100): IP Guidance should be editable after ping
  * Bug Fix - [Issue 113](/jakepaulus/collate-network/issues/113): Page selection is broken on search
  * Bug Fix - [Issue 114](/jakepaulus/collate-network/issues/114): Can't always see notices

### 2.1 (unreleased) ###
  * Enhancement - [Issue 35](/jakepaulus/collate-network/issues/35): Add multi-language support
  * Enhancement - [Issue 77](/jakepaulus/collate-network/issues/77): Support bulk import from CSV
  * Enhancement - [Issue 78](/jakepaulus/collate-network/issues/78): Find free subnets outside block boundaries
  * Enhancement - [Issue 89](/jakepaulus/collate-network/issues/89): Improve Log messages
  * Enhancement - [Issue 91](/jakepaulus/collate-network/issues/91): Discovery addon dns re-check
  * Enhancement - [Issue 95](/jakepaulus/collate-network/issues/95): Simplify change password form
  * Enhancement - [Issue 98](/jakepaulus/collate-network/issues/98): Remove form submission process from settings.php
  * ~~Enhancement - [Issue 99](/jakepaulus/collate-network/issues/99): Remove form submission process from user edit page in users.php~~
  * Enhancement - [Issue 105](/jakepaulus/collate-network/issues/105): Order blocks alphabetically in subnet move form
  * Bug Fix - [Issue 93](/jakepaulus/collate-network/issues/93): User action button visibility
  * Bug Fix - [Issue 96](/jakepaulus/collate-network/issues/96): subnet search results don't link to subnet change form
  * Bug Fix - [Issue 106](/jakepaulus/collate-network/issues/106): "Onclick" events (AJAX links) shouldn't bring you to the top of the current page when clicked
  * Bug Fix - [Issue 107](/jakepaulus/collate-network/issues/107): IP utilization math for subnets is incorrect
  * Bug Fix - [Issue 110](/jakepaulus/collate-network/issues/110): Mask validation doesn't work on 64-bit systems

### 2.0 ###
  * Enhancement - [Issue 76](/jakepaulus/collate-network/issues/76): Allow longer subnet names and allow subnet name duplicates
  * Enhancement - [Issue 79](/jakepaulus/collate-network/issues/79): Allow subnets to be re-sized/merged
  * Enhancement - [Issue 85](/jakepaulus/collate-network/issues/85): Add last login date/time to user list
  * Enhancement - [Issue 86](/jakepaulus/collate-network/issues/86): Change new user form requirement to simply require one method of contact rather than specifically a phone number
  * Bug Fix - [Issue 70](/jakepaulus/collate-network/issues/70): Search results exported file truncated to 1KB
  * Bug Fix - [Issue 84](/jakepaulus/collate-network/issues/84): Discovery doesn't work for IP addresses above 127.255.255.255 and ignores ACLs under certain conditions
  * Bug Fix - [Issue 88](/jakepaulus/collate-network/issues/88): Usernames could be truncated in certain modified\_by fields

### 1.7.2 ###
  * Enhancement - Subnets can be moved from one block to another
  * Enhancement - Added title text to many icons to describe the button's functionality
  * Enhancement - Subnets listed in search results now have a field to display what block they're currently in
  * Bug Fix -  [Issue 48](/jakepaulus/collate-network/issues/48): When a subnet outside of the range of a block was added to a block, the available IP space list on the subnet allocation form would not contain valid ranges of available IP space.

### 1.7.1 ###
  * Enhancement - [Issue 73](/jakepaulus/collate-network/issues/73): Full 32-bit/64-bit portability
  * Bug Fix - logging issue where all messages were attributed to user "system" (unreported)
  * Bug Fix - possible overflow value in block\_id field of subnets table that could result in subnets not appearing as members of their parent block (unreported)
  * Bug Fix - cosmetic issue in search results page where alignment of the stale scan on/off button was off by a column

### 1.7 ###
  * Enhancement - Added failed\_scans controls to statics list
  * Enhancement - Added "path" information to statics list in search results so you can see the block/subnet membership of each IP
  * Enhancement - Converted all primary keys and related foreign key values to unsigned integers as they should have been
  * Enhancement - Replaced the use of the function "egreg" with "preg\_match" as egreg is deprecated in PHP.
  * Enhancement - Removed check from block reservation so subnets outside of block's IP range can be reserved inside a block. E.g. a block with range 192.168.0.0/16 can have a subnet 10.0.0.0/24 in it if you need it.
  * Bug Fix - [Issue 62](/jakepaulus/collate-network/issues/62) regarding many problems working with IP space above 127.255.255.255.
  * Bug Fix - [Issue 71](/jakepaulus/collate-network/issues/71) regarding access control logic (Thanks Justin)

### 1.6 ###
  * Enhancement - full support for auto-discovery script now exists
  * Enhancement - full support for stale-scan script now exists
  * Enhancement - lists can be sorted by useful fields
  * Enhancement - show some help for username format on login and password change pages
  * Bug Fix - username field in schema is too small
  * Bug Fix - static IP addresses aren't deleted  when a block is deleted
  * Bug Fix - too-large value stored in result count session variable

### 1.5 ###
  * Enhancement - multi-domain LDAP authentication support
  * Enhancement - user-interface enhancements for smaller monitors
  * Enhancement - contact person defaults to logged-in user when reserving a static IP
  * Enhancement - a success page detailing IP, mask, Gateway, and DNS servers (and supporting settings information) has been created
  * Enhancement - in-place editing for subnet-specific IP Guidance information
  * Enhancement - added ability to lock/unlock an account directly
  * Enhancement - added preliminary support for StaleScan
  * Enhancement - made log messages more descriptive (should almost have been a bug fix :-P)
  * Bug Fix - Fix to Access Control for users that disable all authentication
  * Bug Fix - [Issue 53](/jakepaulus/collate-network/issues/53): - Single or double quotes in in-place editor will cause edit to fail without error