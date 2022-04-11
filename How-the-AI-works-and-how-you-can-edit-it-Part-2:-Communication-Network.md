# Communication Network Concept

The AI is made so it is (ActorControler) The owner of the object pools. here is the Sctructure:  

```
private SortedList<int, int> amountOfSensorsPickingUpEachObject = new();
        private SortedList<float, int> indexesByDistance = new();
        private SortedList<int, DetectedObject> controlListOfIndexesAndPackedObjects = new();
        private List<int> missingIndexesControlList = new();
```

Here is what each Sortedlist does:  

The **__controlListOfIndexesAndPackedObjects__** is AI pool (works like a mind that has no memory) that has each object (from the entities layer) that is being picked up by the AI sensors. Once it's picked up the Object will recive a unique ID (int) and the encapsulated object. Here is what is stored inside the DetectedObject:

```
public class DetectedObject
    {
        public GameObject actualGameObject;
        public float Distance;
        public int Quantity;
        public int Index;
        (...)
```
the DetectedObject is the most important piece of informationt since it contains the actual object.  
the other lists provide control and support to the **__controlListOfIndexesAndPackedObjects__**.

The **indexesByDistance** keeps the indexes sorted by the distance (nearest to farthest) with the pair <float, int>. It's usefull if for modules looking for objects with Properties that are interactable with themselves.

the **amountOfSensorsPickingUpEachObject ** is a list that tracks the number of sensors picking up each object. This is important to avoid creating duplicates inside the **__controlListOfIndexesAndPackedObjects__** list. It's also used to decide who is responsabile for the deletion of each object from the pool.

