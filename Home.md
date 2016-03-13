TODO:
  - Have aliases for game entities
    - If multiple objects have the same alias, dispatch first to the one in the current room or inventory.
      - Once this is done, remove TODO in the code for murd.BANK_PALM_TREE.
  - Add property for objects: SkipRoomDescription: function(world) { return true or false; }
    - Equivalent to explicitly removing objects from the description (through DescribeObjects in the room), but easier.
  - Discuss concepts: auto-drop (limited rooms?), disambiguation (aliases)
  - Improve grammar
  - Document engine? :-P
  - Add tests?
  - Add idea of "open/close" to containers, so that objects can't be reached if closed.
  - Rework containers into Entities, since every one has a container.
  - Do structured dispatching of object descriptions.
    - > look
    - There's a nightstand.
    - > look nightstand
    - There's a wallet on it.
  - Add transitional messages to "Exits"
  
  - ~~Rework hidden logic to use containers.~~
  - ~~Add a way to set a function for "look $object" (other than just dispatch [$object] to the room). This will let us provide more details about the object, without requiring that they are taken (useful for objects that can't be taken)~~.
  - ~~Change Look dispatch logic for objects: Overview (if in room) vs. Detail (if looked directly)~~.
  - ~~Add "Containers"~~.
  - ~~Rework inventory to use containers~~. 
  - ~~Add per-room action dispatching~~
  - ~~Add "use" verb for objects~~
  - ~~Refactor engine: move actions into World class.~~
  - ~~Refactor engine: create common Entity superclass to remove repetitions.~~

