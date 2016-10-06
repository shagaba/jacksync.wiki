# Jacksync

## Creating and applying sync patches

Jacksync provides a library for synchronization by producing and applying a JSON patches to Java objects. 
Inspired by [RFC 6902 (JSON Patch)](http://tools.ietf.org/html/rfc6902) and [RFC 7386 (JSON Merge Patch)](http://tools.ietf.org/html/rfc7386) written in Java, which uses Jackson at its core.

### Features overview
* enables an efficient data synchronization between clients and servers (or any set of nodes that share a resource).
* allows you to update a JSON document by sending the changes rather than the whole document.
* enables simple commit and audit all JSON Patch changes in your data, and later on browse the detailed change history.

### Jacksync Data Structure
* version - client received version.
* masterVersion- master version after committing all patch operations.
* targetChecksum - target object after applying all patch operations.
* operations - all patch operations.

```json
{
	"version" : 5,
	"masterVersion" : 6,
	"targetChecksum" : "Checksum",
	"operations" : [
		{ "op" : "replace", "path" : "/title", "value" : "How To Use Sync Jacksync Data" },
		{ "op" : "add", "path" : "/author", "value" : "shagaba" },
		{ "op" : "add", "path" : "/tags/3", "value" : "sync" },
		{ "op" : "replace", "path" : "/version", "value" : 6 },
		{ "op" : "test", "path" : "/version", "value" : 6 }
	]
}
```