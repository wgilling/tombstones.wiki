Welcome to the tombstones wiki!

this project is to get the initial version of this module that was written 2 years ago to work in the latest drupal version. There are several deprecated service functions - one related to paths and possibly others.

I think implementing this in Islandora would first require answering these questions:
1. Does the Tombstone content type need any more fields, or are any of the current fields irrelevant?
2. Should it be “activated” by the deletion of Islandora 2 “Repository Item” nodes, or is there a better way to trigger it?
3. What would be a better way to handle all of the pre-node-deletion post-tombstone-creation metadata handoff? The tempstore works, but feels hacky.
4. Specifically within the context of the Islandora ecosystem, how should this fit into Islandora 2 “core” if it ever gets to that stage of readiness?

Though I would add that this does not need to necessarily have any islandora-specific code in it. Doing so would ensure it could be used by the wider community, but we do need to be sure that the features do handle our use-case.