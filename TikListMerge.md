# Support for merging expected state with state on mikrotik router
* Easy to use
* Support for re-ordering collections
* Usefull for large configurations - minimum DML actions (changes in router configuration) performed

##Main idea
* Prepare expected configuration in memory list
* Load configuration from mikrotik router
* Use TikListMerge class to handle all modifications

##Trivial Example
* There is list in /ip/firewall/address-list named 'MY-LIST'
* It contains large number of items
* We have list of IPs, that should be in address-list named 'MY-LIST' (with comments)
* Configuration of mikrotik should be changed with minimum DML operations
* Trivial solution is delete-all / insert-all, but with TikListMerge class we have better solution.
