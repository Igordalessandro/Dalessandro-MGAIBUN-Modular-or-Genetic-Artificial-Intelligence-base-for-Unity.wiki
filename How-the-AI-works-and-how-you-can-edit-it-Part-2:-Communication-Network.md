# Communication Network Concept

this Communication Network is a bare minimum concept. You can also make your own Communication Network, but it's important to undestand what is going on if you want to use this system or make a new one. This is supossed to work like a mind that has no memory.

## Map of the network:
![image](https://user-images.githubusercontent.com/43395153/162711024-cd393e55-caf6-4100-9eab-5a1ee8214e7f.png)  
*note that the lists that are sent create a dynamic link (pointer) between the modules, they are not necessarily read only.*


# Connecting the modules

First of all: All the lists are owned by the mind (ActorController object). The lists shoudl be passed on to the modules as they are summoned and connected to the mind.

We will take a look on how this works (the connection part, the summoning stuff will be explained latter)  
Sending the link:
```
        private void UpdateNeedsDatabase() {
            foreach (INeeds needsComponent in NeedList) {
                if (needsComponent.DatabaseIsOnline() == false) {
                    //Sensorial information
                    needsComponent.SetIndexesByDistance(indexesByDistance);
                    needsComponent.SetControlListOfIndexesAndPackedObjects(controlListOfIndexesAndPackedObjects);
                    needsComponent.SetAmountOfSensorsPickingUpEachObject(amountOfSensorsPickingUpEachObject);
                    needsComponent.SetMissingIndexesControlList(missingIndexesControlList);
                    //IActionable information cos not all IActionable are needs but all needs are IActionable!
                    needsComponent.SetControlListOfIndexesAndIActionable(controlListOfIndexesAndIActionable);
                    needsComponent.SetRewardByIActionableIndex(rewardByIActionableIndex);
                }
            }
        }
```
The mind keeps track of each thing it has summoned by having an interface list of each object type (NeedList in this example, but there is also a sensor list).
once all scriptable objects are created (the summon stuff) the ActorController starts the linking part. The needs require sensorial information so the mind passes it along using the 4 lists: SetIndexesByDistance, SetControlListOfIndexesAndPackedObjects, SetAmountOfSensorsPickingUpEachObject and SetMissingIndexesControlList. After that is done is time to pass along the lists that changes AI behaviour (IActionable) so the need can impact the decision making of the AI; so the ActorController gives the need both SetControlListOfIndexesAndIActionable and SetRewardByIActionableIndex.

How the needs Recives the information networks and links it to itself:


```

//new communication ruleset.
        
        //IActionAble DataSet:
        private SortedList<int, float> rewardByIActionableIndex = new(); // this list must be accessed descending
        private SortedList<int, IActionAble> controlListOfIndexesAndIActionable = new();
        
        //INeeds DataSet:
        //private SortedList<float, int> _rewardByIActionableIndex = new SortedList<float, int>(); // this list must be accessed descending
        //private SortedList<int, IActionAble> _controlListOfIndexesAndIActionable = new SortedList<int, IActionAble>();
        
        //Variables to link this object with the main list (START)
        //shared stuff:
        private SortedList<int, int> amountOfSensorsPickingUpEachObject = new(); //no use right now
        private SortedList<float, int> indexesByDistance = new();
        private SortedList<int, DetectedObject> controlListOfIndexesAndPackedObjects = new();
        private List<int> missingIndexesControlList = new(); //no use right now
        //local stuff:
        private bool databaseIsOnline;
        private bool databaseIsOnline1;
        private bool databaseIsOnline2;
        private bool databaseIsOnline3;
        private bool databaseIsOnline4;
        private bool databaseIsOnline5;
        private bool databaseIsOnline6;
        //Variables to link this object with the main list (FINISH)

        //linking (start)!
        public bool DatabaseIsOnline() {
            return databaseIsOnline;
        }
        private void CheckIfDataSetIsComplete()
        {
            if (!databaseIsOnline1 || !databaseIsOnline2 || !databaseIsOnline3 || !databaseIsOnline4 || !databaseIsOnline5 || !databaseIsOnline6) return;
            //_once = true;
            databaseIsOnline = true;
            DatasetRegister();
            //Debug.Log("Hunger Online");
        }
        public void SetControlListOfIndexesAndPackedObjects(SortedList<int, DetectedObject> controlListOfIndexesAndPackedObjectsInput) {
            controlListOfIndexesAndPackedObjects = controlListOfIndexesAndPackedObjectsInput;
            databaseIsOnline1 = true;
            CheckIfDataSetIsComplete();
        }
        public void SetMissingIndexesControlList(List<int> missingIndexesControlListInput) {
            missingIndexesControlList = missingIndexesControlListInput;
            databaseIsOnline4 = true;
            CheckIfDataSetIsComplete();
        }

        public void SetRewardByIActionableIndex(SortedList<int, float> rewardByIActionableIndexInput) {
            rewardByIActionableIndex = rewardByIActionableIndexInput;
            databaseIsOnline5 = true;
            CheckIfDataSetIsComplete();
        }
        public void SetControlListOfIndexesAndIActionable(SortedList<int, IActionAble> controlListOfIndexesAndIActionableInput) {
            controlListOfIndexesAndIActionable = controlListOfIndexesAndIActionableInput;
            databaseIsOnline6 = true;
            CheckIfDataSetIsComplete();
        }

        public void SetAmountOfSensorsPickingUpEachObject(SortedList<int, int> amountOfSensorsPickingUpEachObjectInput) {
            amountOfSensorsPickingUpEachObject = amountOfSensorsPickingUpEachObjectInput;
            databaseIsOnline2 = true;
            CheckIfDataSetIsComplete();
        }
        public void SetIndexesByDistance(SortedList<float, int> indexesByDistanceInput) {
            indexesByDistance = indexesByDistanceInput;
            databaseIsOnline3 = true;
            CheckIfDataSetIsComplete();
        }
        //Done linking! (FINISH)

```
This is not complex at all. The need creates it own variables and makes it equals (Memory Reference) to the recived ActorController owned stuff.
once all is recived it's time to make a way to send stuff. This is the DatasetRegister(); part. And will be explained in the GameObjects Pooling Filtering section. Once it's all done the update function will be allowed to work since all it's requirements are met.  

```
     private void Update()
        {
            if (DatabaseIsOnline())
            {
```

The EyeVision works with the same concept. but it a real complex nightmare and a horrible example for learning the system. For that reason it will be skiped for now.


# GameObjects Pooling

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

the **amountOfSensorsPickingUpEachObject** is a list that tracks the number of sensors picking up each object. This is important to avoid creating duplicates inside the **__controlListOfIndexesAndPackedObjects__** list. It's also used to decide who is responsabile for the deletion of each object from the pool.

the **missingIndexesControlList** is a extremely simple list that keeps track of indexes with objects that were deleted. The only purpose of this list is to keep awareness of what objects are gone so the rest of the list can adapt to it without causing any problems.  

the missingIndexesControlList can also be used to sort new objects in the AI's Mind whitout having look for changes with each object.

# GameObjects Pooling Filtering (making sense of things)

The list of things being picked up by the AI is only usefull if the AI can do something about it. So all that is need to be done now is filtering the usefull stuff out of the entities. There are a lot of ways of doing this, the base comes with 2 integrated ways:  

 1 - rewardByIActionableIndex  
 2 - controlListOfIndexesAndIActionable  

```
        private SortedList<int, float> rewardByIActionableIndex = new(); // this list must be accessed descending
        private SortedList<int, IActionAble> controlListOfIndexesAndIActionable = new();
```
this is method that create 2 pools.
the rewardByIActionableIndex pool marks each ID (int) of the controlListOfIndexesAndIActionable sorted by its pleasantness return value.  
the controlListOfIndexesAndIActionable keep track of a local ID of each IActionAble the AI has. These IActionAbles are things that modify the AI behaviour. 

Here is how hunger does it:  
1 - Hunger Initialize itself into the Actionable list:  
```
private void DatasetRegister()
        {
            //this check exists only to make index match.
            if (controlListOfIndexesAndIActionable.Count == 0)
            {
                idOfThisStance = 0;
                controlListOfIndexesAndIActionable.Add(idOfThisStance,this);
                rewardByIActionableIndex.Add(idOfThisStance,0);

            }
            else
            {
                idOfThisStance = controlListOfIndexesAndIActionable.Count + 1;
                controlListOfIndexesAndIActionable.Add(idOfThisStance,this);
                rewardByIActionableIndex.Add(idOfThisStance,0);
            }
        }
```
2 - Hunger updates itself to inform the ActorController that it needs tending (or not).  
At this point if its the first thing being initilized it will recive the ID 0 and the expected reward value of 0.  
Now to update the expected reward value (as it gets hungry):
```
private void UpdateInstantHungerPleasantness(){
            pleasantness = 0;
            needToSatiate = 0;
            if(actualNeedState < 10){
                pleasantness = fullState; //fully satiated
                needState = fullStateDescription;
            } else { if(actualNeedState > 10 && actualNeedState < 35)
                {
                    needToSatiate = 0;
                    pleasantness = 0;
                    needState = noNeedDescription; // no need (just fine)
                } else { if(actualNeedState >= 35 && actualNeedState <= 50){
                        pleasantness = normalState; // kind of in need.
                        needToSatiate = Mathf.Abs(normalState);
                        needState = normalStateDescription;
                    } else {if(actualNeedState > 50 && actualNeedState <= 75){
                            pleasantness = lowState; // in need
                            needToSatiate = Mathf.Abs(lowState);
                            needState = lowStateDescription; //very much in need
                        } else {if(actualNeedState > 75){
                                pleasantness = almostEmptyState; // extremely in need.
                                needToSatiate = Mathf.Abs(almostEmptyState);
                                needState = almostEmptyStateDescription;
                            }    
                        }
                    }
                }
            }
            rewardByIActionableIndex[idOfThisStance] = needToSatiate;
        }
```
this script has a set of variables that decide the reward value and communicates back to the ActorController. Here are the variables:
```
        private int fullState = 20;
        private string fullStateDescription = "Stuffed";
        private string noNeedDescription = "not hungry";
        private int normalState = -10;
        private string normalStateDescription = "Peckish";
        private int lowState = -50;
        private string lowStateDescription = "Hungry";
        private int almostEmptyState = -80;
        private string almostEmptyStateDescription = "Starving";
        private string TypeOfConsumable = "normalFood";
```
The numbers are the Pleasantness of each state.
the strings are the description of each state.
The state is set by the "actualNeedState" var. This var that is a percentage of how hungry the AI is (daily kcal need = 100%, in relation of what i has eaten.)

# Creating new AI modules.

In order to create new modules it will be necessary to link it to the ActorController. I hope this page will be enough to help maping out wich module will require wich list and so on.