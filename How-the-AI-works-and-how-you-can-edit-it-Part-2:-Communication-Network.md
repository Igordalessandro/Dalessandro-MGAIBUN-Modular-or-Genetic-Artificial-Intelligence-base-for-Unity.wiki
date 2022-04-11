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





